# Architecture

A React single-page application talks to a Django REST API, which stores its data in PostgreSQL. The full design is on [[Design]], with the details on [[Backend Design]] and [[Frontend Design]].

```mermaid
flowchart TB
    subgraph Browser
        SPA[React 19 + TypeScript<br/>TanStack Query, React Router<br/>Leaflet map]
    end
    subgraph Backend[Django REST API]
        V[Views] --> S[Services: writes]
        V --> Q[Selectors: reads]
        S --> M[(Models)]
        Q --> M
    end
    SPA -->|JSON envelope over HTTPS| V
    M --> DB[(PostgreSQL 16)]
    S -->|signals| NT[Notifications]
```

## Technology

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, TanStack Query, React Router, React Hook Form with Zod, Tailwind CSS, Leaflet with marker clustering |
| Backend | Python, Django 5.2, Django REST framework, Simple JWT, drf-spectacular (OpenAPI) |
| Database | PostgreSQL 16 |
| Hosting | Render (static site, Docker web service, PostgreSQL), see [[Deployment and Operations]] |

## Backend apps

Each Django app has one job. An import-linter contract keeps the layers in order, so a lower app never imports a higher one.

| Layer (top to bottom) | App | Responsibility |
|---|---|---|
| 1 | `notifications` | In-app notifications, created from signals |
| 2 | `social`, `moderation` | Favorites and follows; reports and admin review of crafts, list items, stories, and practice statuses |
| 3 | `crafts` | Crafts, places, parts, media, lists and their Wikidata names, stories, practice status, browsing, address lookup |
| 4 | `accounts` | Registration, login, profiles, privacy |
| 5 | `core` | Shared models, permissions, errors, request logging, health check, files kept in the database |

Inside an app, **views** validate input and call **services** for writes and **selectors** for reads. Business rules live in services, so they are tested through the API.

## API conventions

- Every response uses one envelope: `success`, `data`, `message`, and `errors`.
- Lists are paginated: `items`, `total`, `page`, `pageSize`, `totalPages`.
- The OpenAPI schema is generated from the code; the frontend's API types are generated from it.
- Interactive documentation: https://indigenous-crafts-api.onrender.com/api/docs/

## Main features

| Area | Features |
|---|---|
| Exploring | Clustered map with category icons, list view, search (including patterns), filters by category, craft type, culture, country, and main color, search near a place |
| Crafts | Places with an optional origin, description, story, tools, materials, dimensions, colors, dates with eras, photos, videos, documents |
| Stories | Registered users share their own story about a craft; shown as an accordion with the writer's name |
| Social | Favorites, follows, notifications |
| Moderation | Reports on crafts, list items, and stories; admin review with history |
| Accounts | Registration with email verification, JWT login, password reset, profiles with privacy settings |
