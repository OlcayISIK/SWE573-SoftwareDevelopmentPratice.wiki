# Architecture

A React single-page application talks to a Django REST API, which stores its data in PostgreSQL. This page describes the software design of both parts as released in v0.9: their layers, modules, main flows, and the rules that keep them apart.

The data model and the class diagram are on [[Design]]. Every model, endpoint, and route is on [[Backend Design]] and [[Frontend Design]].

## Contents

1. [System overview](#1-system-overview)
2. [Technology](#2-technology)
3. [Backend software design](#3-backend-software-design)
4. [Frontend software design](#4-frontend-software-design)
5. [How the frontend and the backend work together](#5-how-the-frontend-and-the-backend-work-together)
6. [Main features](#6-main-features)

## 1. System overview

```mermaid
flowchart LR
    U(["Browser"]) --> FE["Frontend<br/>React app on a static site"]
    U -->|"JSON over HTTPS, JWT"| BE["Backend<br/>Django REST API in Docker"]
    U -->|"map tiles"| OSM["OpenStreetMap"]
    BE --> DB[("PostgreSQL 16")]
    BE -->|"address lookup"| N["Nominatim"]
    BE -->|"names in other languages"| W["Wikidata"]
    BE -.->|"request logs"| L["Better Stack"]
```

| Part | Job | Does not do |
|---|---|---|
| **Frontend** | Shows the map, the lists, the forms, and the admin screens; keeps the session; checks input early for quick feedback | Decide permissions, or call Nominatim and Wikidata |
| **Backend** | Enforces every rule and permission, stores the data, calls the outside services, sends notifications | Render pages |
| **Database** | Keeps all data, the shared cache, and the uploaded files on the live site | |

How the parts are hosted and deployed is on [[Deployment and Operations]] and [[CI-CD Pipeline]].

## 2. Technology

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, TanStack Query, React Router, React Hook Form with Zod, Tailwind CSS, Leaflet with marker clustering |
| Backend | Python 3.13, Django 5.2, Django REST framework, Simple JWT, drf-spectacular (OpenAPI), Gunicorn |
| Database | PostgreSQL 16 |
| Hosting | Render (static site, Docker web service, PostgreSQL), see [[Deployment and Operations]] |

## 3. Backend software design

The backend is a **modular monolith**: one Django project split into apps with clear boundaries. It is as simple to run as one application, and its modules could still be separated later.

### 3.1 Modules

Each app has one job. An arrow means "may import from". Every module may also use `core`.

```mermaid
flowchart TB
    notifications --> social
    notifications --> moderation
    social --> crafts
    moderation --> crafts
    crafts --> accounts
    accounts --> core
```

| Layer (top to bottom) | App | Responsibility |
|---|---|---|
| 1 | `notifications` | In-app notifications, created from signals |
| 2 | `social`, `moderation` | Favorites and follows; reports and admin review of crafts, list items, stories, and practice statuses |
| 3 | `crafts` | Crafts, places, parts, media, lists and their Wikidata names, stories, practice status, browsing, address lookup |
| 4 | `accounts` | Registration, login, profiles, privacy |
| 5 | `core` | Shared models, permissions, errors, request logging, health check, files kept in the database |

A higher app may use any app below it, never the other way around, and `social` and `moderation` do not use each other. An import-linter contract checks this in CI, so a wrong import fails the build.

### 3.2 Layers inside an app

```mermaid
flowchart TB
    R["HTTP request"] --> V["views.py<br/>HTTP and permissions"]
    V --> Z["serializers.py<br/>check input, shape output"]
    V -->|"writes"| S["services.py<br/>business rules, transactions"]
    V -->|"reads"| Q["selectors.py<br/>queries, visibility"]
    S --> M["models.py<br/>tables and constraints"]
    Q --> M
    M --> DB[("PostgreSQL")]
    S -->|"events"| G["signals.py"]
```

| Layer | Responsibility | Must not |
|---|---|---|
| **Views** | Read the request, apply permissions, call a service or a selector, return the response | Contain business rules or queries |
| **Serializers** | Check input and shape output | Write to the database |
| **Services** | Business rules, writes, transactions, calls to other modules | Know about HTTP |
| **Selectors** | Read-only queries, filters, who may see what | Change data |
| **Models** | Tables, constraints, simple derived values | Call other modules |

Services take plain values such as a user and checked data. The views, the Django admin, the management commands, and the tests can therefore all call them in the same way.

### 3.3 From a request to a response

Publishing a craft passes through every layer:

```mermaid
sequenceDiagram
    participant C as React app
    participant V as View
    participant S as Service
    participant N as Notifications
    participant DB as PostgreSQL
    C->>V: POST /api/v1/crafts/
    V->>V: Check token, rate limit, and input
    V->>S: publish_craft(author, data)
    S->>S: Check that the email is verified
    S->>DB: Save craft, places, parts, colors
    S->>N: Signal craft_published
    N->>DB: Add one notification per follower
    S-->>V: Craft
    V-->>C: 201 in the response envelope
```

- Middleware around the view gives each request an ID and writes one log line with the result.
- The serializer checks the input before the service is called.
- The service runs in one database transaction. The craft and its notifications are saved together or not at all.
- If a check fails, the service raises an error from `core.exceptions`. One handler turns it into the response envelope with the right HTTP status, so views hold no error-handling code.

### 3.4 Events between modules

A lower module cannot call a higher one. It sends a signal instead, and `notifications` listens:

| Event | Sent by | Who is notified |
|---|---|---|
| `craft_published` | `crafts` | The author's followers |
| `craft_updated` | `crafts` | Users who favorited the craft |
| `practice_status_changed` | `crafts` | Users who favorited the craft |
| `story_shared` | `crafts` | The craft's author |
| `report_resolved`, `story_report_resolved` | `moderation` | The reporter |
| `status_proposal_reviewed` | `moderation` | The user who reported the status |

### 3.5 Key parts of the code

| Part | Where | What it does |
|---|---|---|
| Visibility | `crafts/selectors.py` | `visible_crafts(viewer)` is the one place that decides which crafts a user may see; other modules reuse it |
| Search and filters | `crafts/selectors.py` | Matches words at their start, also in other languages, and counts the values of each filter |
| Colors | `crafts/colors.py` | Maps any color to one of 12 main colors for the filter |
| Address lookup | `crafts/geocoding.py` | Calls Nominatim at most once per second and caches the results for a day |
| Names in other languages | `crafts/wikidata.py` | Reads English and Turkish names and broader kinds from Wikidata and stores them with the item |
| Files | `core/storage.py` | Keeps uploads in the database on the live site, where the disk is not kept |
| Request log | `core/middleware.py`, `core/logs.py` | Writes one JSON line per request, with secrets masked |
| Response envelope | `core/renderers.py`, `core/exceptions.py` | Gives every success and error the same shape |

### 3.6 Security design

| Concern | Design |
|---|---|
| Passwords | Hashed with Argon2 |
| Sessions | Access tokens last 15 minutes. Refresh tokens last 7 days, work once, and are then blocked. A password reset ends all sessions. |
| Permissions | Checked by permission classes in the views, and again in services that can be called from elsewhere; the role is read from the database, not from the token |
| Abuse | Rate limits for everyone, with stricter ones on registration, login, reports, list additions, and lookups; the counters are shared by all workers |
| Uploads | Type and size are checked, and files get random names |
| Deleting | Crafts, media, and stories are marked as deleted and kept for audit |

## 4. Frontend software design

The frontend is a **single-page application grouped by feature**. Its feature folders mirror the backend apps, so the code of one feature is in one place on each side.

### 4.1 Structure

```mermaid
flowchart TB
    A["app/<br/>routes, layouts, providers"] --> F["features/<br/>auth, crafts, profiles, social, moderation, notifications"]
    F --> C["components/<br/>shared interface parts"]
    F --> L["lib/<br/>settings, errors, form helpers"]
    F --> P["api/<br/>HTTP client, session, types"]
```

| Folder | Contents |
|---|---|
| `features/auth` | Registration, login, email verification, password reset, route guards |
| `features/crafts` | Map, list, filters, craft page, stories, craft form |
| `features/profiles` | Public profile, own profile, privacy settings |
| `features/social` | Favorite and follow buttons, favorites and people panels |
| `features/moderation` | Report dialogs and the four admin review queues |
| `features/notifications` | Notification bell and list |

### 4.2 Layers inside a feature

```mermaid
flowchart LR
    PG["pages/"] --> CM["components/"]
    CM --> Q["queries.ts<br/>cache, loading, errors"]
    PG --> Q
    Q --> AP["api.ts<br/>calls of this feature"]
    AP --> CL["api/client.ts<br/>token, refresh, envelope"]
    CL --> BE["Backend API"]
```

| Layer | Responsibility | Must not |
|---|---|---|
| **Pages** | Read the address, put components together | Call the HTTP client |
| **Components** | Show the interface and react to the user | Call the HTTP client |
| **Queries** | Cache, loading and error states, refresh after a change | Show anything |
| **API** | The HTTP calls of one feature, with their types | Keep state |
| **API client** | Address, token, refresh, response envelope | Know about features |

A feature may use a component of another feature, such as the favorite button on a craft page, but never its `api.ts`.

### 4.3 Example: the map page

```mermaid
flowchart TB
    MP["MapPage"] --> FB["FilterBar"]
    MP --> MV["MapView<br/>Leaflet, loaded when needed"]
    MP --> PP["PinPreview"]
    MP --> PE["PeoplePanel and FavoritesPanel<br/>from social"]
    MP --> UF["useCraftFilters"]
    UF <--> URL["Page address"]
    MP --> UP["useMapPins"]
    UP --> AC["GET /crafts/map/"]
```

The filters live in the page address. Choosing one changes the address, the new filters load the new pins, and the map redraws. A filtered map can therefore be shared as a link, and the back button works.

### 4.4 Where state lives

| State | Where it lives | Example |
|---|---|---|
| Data from the server | TanStack Query cache | Crafts, profiles, notifications |
| Session | `AuthProvider` context | The signed-in user |
| Filters and page number | The page address | `/crafts?category=ceramics` |
| Forms | React Hook Form, with a draft in the browser for the craft form | A craft being written |
| Interface details | The component itself | An open dialog, the selected pin |

There is no global store, and server data is never copied out of the cache, so there is one source of truth. After a change, the affected queries load again. Favorite and follow buttons change at once and go back if the request fails.

### 4.5 Forms

1. The user fills in the form, and a Zod schema checks it in the browser.
2. The backend checks everything again.
3. Errors from the backend are placed next to the fields they belong to.

The craft form is split into parts (places, colors, dimensions, parts, media, practice status), each with its own component.

### 4.6 Routes and access

Each page is loaded only when it is opened, so guests never download the admin screens. Two guards protect the routes:

- `RequireAuth` sends guests to the login page and brings them back afterwards.
- `RequireAdmin` shows a "not authorized" page to everyone but admins.

Hiding a button is only for convenience; the backend enforces every permission.

### 4.7 Accessibility and errors

- Every map has a list view, all actions work with the keyboard, and tests run automated accessibility checks.
- If the free host is asleep, a notice says so, and the page fills in by itself when the server answers.
- Other server and network errors appear as short messages.

## 5. How the frontend and the backend work together

### 5.1 API conventions

- Every response uses one envelope: `success`, `data`, `message`, and `errors`. The frontend opens it in one place, so features get plain data.
- Lists are paginated: `items`, `total`, `page`, `pageSize`, `totalPages`.
- The OpenAPI schema is generated from the backend code, and the frontend's types are generated from that schema. A backend change that breaks the frontend shows up as a type error.
- Interactive documentation: https://indigenous-crafts-api.onrender.com/api/docs/

### 5.2 When the access token expires

The user notices nothing: the client gets a new token and repeats the request.

```mermaid
sequenceDiagram
    participant Q as Query
    participant C as API client
    participant B as Backend
    Q->>C: Load notifications
    C->>B: GET with the old access token
    B-->>C: 401 expired
    C->>B: POST /auth/token/refresh/
    alt refresh token is valid
        B-->>C: New access and refresh tokens
        C->>B: GET again with the new token
        B-->>C: 200 data
        C-->>Q: Data
    else refresh token is expired or used
        B-->>C: 401
        C-->>Q: Error, and the user must log in again
    end
```

A refresh token works only once. If several requests fail together, they share one refresh call.

## 6. Main features

| Area | Features |
|---|---|
| Exploring | Clustered map with category icons, list view, search (including patterns and names in other languages), filters by category, craft type, culture, country, main color, and practice status, search near a place |
| Crafts | Places with an optional origin, description, story, tools, materials, parts, dimensions, colors, dates with eras, photos, videos, documents, practice status with its source |
| Stories | Registered users share their own story about a craft; shown as an accordion with the writer's name |
| Social | Favorites, follows, notifications |
| Moderation | Reports on crafts, list items, stories, and practice statuses; admin review with history |
| Accounts | Registration with email verification, JWT login, password reset, profiles with privacy settings |
