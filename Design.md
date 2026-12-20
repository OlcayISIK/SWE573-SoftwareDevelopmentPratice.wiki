# Design

The design of Indigenous Crafts as released in v0.9. This page gives the overview: architecture, modules, data model, class diagram, main flows, and design decisions. The details are on two pages:

- **[[Backend Design]]**: layers, modules, every model, every endpoint, authentication, privacy, moderation, notifications, storage, errors, logging
- **[[Frontend Design]]**: structure, routes, state, API client, map, forms, visual design, accessibility, error handling

The requirements this design meets, with the use cases, are on [[SRS]]. How the live site is hosted is on [[Deployment and Operations]].

## Contents

1. [System architecture](#1-system-architecture)
2. [Backend modules](#2-backend-modules)
3. [Data model](#3-data-model)
4. [Class diagram](#4-class-diagram)
5. [Main flows](#5-main-flows)
6. [Design decisions](#6-design-decisions)
7. [How the design meets the non-functional requirements](#7-how-the-design-meets-the-non-functional-requirements)

## 1. System architecture

A React single-page application talks to a Django REST API, which stores its data in PostgreSQL. The browser never calls Nominatim or Wikidata itself; the backend does.

```mermaid
flowchart LR
    subgraph Browser
        SPA["React app<br/>pages, components, queries"]
    end
    subgraph Backend["Django REST API"]
        V["Views"] --> S["Services: writes"]
        V --> Q["Selectors: reads"]
        S --> M["Models"]
        Q --> M
    end
    SPA -->|"JSON over HTTPS, JWT"| V
    SPA -->|"map tiles"| OSM["OpenStreetMap"]
    M --> DB[("PostgreSQL")]
    Backend -->|"address lookup"| N["Nominatim"]
    Backend -->|"names in other languages"| WD["Wikidata"]
```

The software design of both parts, with their layers and the technologies, is on [[Architecture]].

## 2. Backend modules

The backend is a modular monolith: one Django project split into apps. A module may import only from the modules it points to, and CI fails on an import in the wrong direction. Every module may also use `core`.

```mermaid
flowchart TB
    notifications --> social
    notifications --> moderation
    notifications --> crafts
    notifications --> accounts
    social --> crafts
    social --> accounts
    moderation --> crafts
    moderation --> accounts
    crafts --> accounts
    accounts --> core
```

| Module | Responsibility | Requirements |
|---|---|---|
| `accounts` | Registration, login, profile, privacy settings | FR-02, FR-16 to FR-19 |
| `crafts` | Craft entries, places, parts, media, lists, stories, practice status, search, address lookup | FR-01, FR-03 to FR-10, FR-21 to FR-30 |
| `moderation` | Reports and admin review | FR-11, FR-12, FR-30 |
| `social` | Favorites and follows | FR-13, FR-14 |
| `notifications` | In-app notifications | FR-15 |
| `core` | Shared models, permissions, errors, logging, health check, file storage | NFR-06, NFR-09 to NFR-11 |

A lower module announces an event with a signal instead of calling upward: `crafts` sends `craft_published`, and `notifications` creates the rows in the same transaction.

## 3. Data model

The main entities and their relations. Every field, constraint, and index is in [Backend Design: Data Model](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/Backend-Design#data-model).

### Crafts

```mermaid
erDiagram
    USER ||--|| PROFILE : has
    USER ||--o{ CRAFT : publishes
    CATEGORY ||--o{ CRAFT_TYPE : contains
    CATEGORY ||--o{ CRAFT : classifies
    CRAFT_TYPE ||--o{ CRAFT : classifies
    CULTURE |o--o{ CRAFT : "comes from"
    CRAFT }o--o{ TOOL : uses
    CRAFT }o--o{ MATERIAL : uses
    CRAFT ||--|{ CRAFT_PLACE : "is made in"
    CRAFT ||--o{ CRAFT_PART : "is made of"
    CRAFT_PART }o--|{ MATERIAL : uses
    CRAFT_PART }o--o{ TOOL : uses
    CRAFT ||--o{ CRAFT_COLOR : has
    CRAFT ||--o{ CRAFT_MEDIA : has
    CRAFT ||--o{ CRAFT_STORY : has
    USER ||--o{ CRAFT_STORY : writes
    CRAFT ||--o{ PRACTICE_STATUS_CHANGE : records

    USER {
        string email UK
        string role
        bool is_email_verified
    }
    PROFILE {
        string display_name
        string city
        string country
        bool show_email
    }
    CRAFT {
        string name
        text description
        text story
        json attributes
        string date_kind
        int date_year
        string status
        string practice_status
        bool is_deleted
    }
    CRAFT_PLACE {
        string address
        string city
        string country
        decimal latitude
        decimal longitude
        bool is_origin
    }
    CRAFT_PART {
        string name
        json colors
        json dimensions
    }
    CRAFT_MEDIA {
        string media_type
        file file
        string url
        string alt_text
    }
    CRAFT_STORY {
        text text
        string status
    }
```

### Social, moderation, and notifications

```mermaid
erDiagram
    USER ||--o{ FAVORITE : saves
    CRAFT ||--o{ FAVORITE : "is saved in"
    USER ||--o{ FOLLOW : "follows and is followed"
    USER ||--o{ REPORT : files
    CRAFT ||--o{ REPORT : "is reported in"
    REPORT ||--o{ REVIEW_ACTION : "is closed by"
    USER ||--o{ ITEM_REPORT : files
    ITEM_REPORT ||--o{ ITEM_REVIEW_ACTION : "is closed by"
    USER ||--o{ STORY_REPORT : files
    CRAFT_STORY ||--o{ STORY_REPORT : "is reported in"
    STORY_REPORT ||--o{ STORY_REVIEW_ACTION : "is closed by"
    USER ||--o{ STATUS_PROPOSAL : files
    CRAFT ||--o{ STATUS_PROPOSAL : "has its status reported in"
    USER ||--o{ NOTIFICATION : receives
    CRAFT |o--o{ NOTIFICATION : "is about"
```

`ITEM_REPORT` points to a list item (category, craft type, tool, material, or culture) by its type and id, so it has no foreign key to one table.

## 4. Class diagram

The same pattern repeats in every module: views call services for writes and selectors for reads, and services change the models. The diagram shows it for publishing and moderating crafts, with the names used in the code. The classes of the whole domain are in [SRS: Class diagram](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/SRS#8-class-diagram), and the use cases in [SRS: Use cases](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/SRS#7-use-cases).

```mermaid
classDiagram
    direction TB
    class BaseModel {
        <<abstract>>
        +created_at
        +updated_at
    }
    class SoftDeleteModel {
        <<abstract>>
        +is_deleted
        +delete()
        +hard_delete()
    }
    class Craft {
        +name
        +status
        +practice_status
        +author
    }
    class CraftStory {
        +text
        +status
        +author
    }
    class Report {
        +reason
        +note
        +status
        +reporter
    }
    class ReviewAction {
        +action
        +reason
        +admin
    }
    class Notification {
        +type
        +data
        +is_read
        +recipient
    }
    class CraftServices {
        <<crafts.services>>
        +publish_craft(author, data)
        +update_craft(craft, actor, data)
        +delete_craft(craft, actor)
        +hide_craft(craft, actor)
        +remove_craft(craft, actor)
        +share_story(craft, author, text)
    }
    class ModerationServices {
        <<moderation.services>>
        +report_craft(reporter, craft_id, reason, note)
        +review_report(admin, report_id, action, reason, changes)
    }
    class NotificationReceivers {
        <<notifications.receivers>>
        +notify_followers_of_new_craft(craft)
        +notify_favoriters_of_update(craft, actor)
        +notify_author_of_story(story)
        +notify_reporter(report, admin, action)
    }
    BaseModel <|-- SoftDeleteModel
    SoftDeleteModel <|-- Craft
    SoftDeleteModel <|-- CraftStory
    BaseModel <|-- Report
    BaseModel <|-- ReviewAction
    BaseModel <|-- Notification
    Craft "1" <-- "0..*" CraftStory
    Craft "1" <-- "0..*" Report
    Report "1" <-- "0..*" ReviewAction
    CraftServices ..> Craft : changes
    CraftServices ..> CraftStory : changes
    ModerationServices ..> Report : creates and closes
    ModerationServices ..> ReviewAction : records
    ModerationServices ..> CraftServices : calls
    CraftServices ..> NotificationReceivers : signals
    ModerationServices ..> NotificationReceivers : signals
    NotificationReceivers ..> Notification : creates
```

## 5. Main flows

Sequence diagrams of three main use cases, from the user through the React app and the Django API to the database.

### Add a craft (UC-04; FR-04 to FR-10)

```mermaid
sequenceDiagram
    actor User as Registered user
    participant App as React app
    participant API as Django API
    participant DB as Database
    User->>App: Fill in the craft form and press Publish
    App->>API: POST /api/v1/crafts/
    alt form is valid
        API->>DB: Save the craft
        API-->>App: 201 Created
        App-->>User: Show the craft page and its pin on the map
    else form has errors
        API-->>App: 400 field errors
        App-->>User: Show what to fix
    end
```

### Search and filter crafts (UC-03; FR-21, FR-22)

```mermaid
sequenceDiagram
    actor User as Guest or user
    participant App as React app
    participant API as Django API
    participant DB as Database
    User->>App: Type "halı" and choose filters
    App->>API: GET /api/v1/crafts/?search=halı
    API->>DB: Find matching crafts
    DB-->>API: Crafts
    API-->>App: 200 list of crafts
    App-->>User: Show crafts on the map and in the list
```

### Report a craft and review the report (UC-06, UC-07; FR-11, FR-12)

```mermaid
sequenceDiagram
    actor User as Registered user
    actor Admin
    participant App as React app
    participant API as Django API
    participant DB as Database
    User->>App: Report a craft with a reason
    App->>API: POST /api/v1/crafts/{id}/report/
    API->>DB: Save the report
    API-->>App: 201 Created
    App-->>User: Report sent
    Admin->>App: Open the reports
    App->>API: GET /api/v1/moderation/reports/
    API-->>App: 200 open reports
    Admin->>App: Choose edit, hide, remove, or dismiss
    App->>API: POST /api/v1/moderation/reports/{id}/actions/
    API->>DB: Update the craft, close the report, notify the reporter
    API-->>App: 200 OK
```

## 6. Design decisions

| Decision | Reason |
|---|---|
| **Publish without approval, moderate afterwards** | Contributors see their craft at once; reports and admin review handle problems without blocking good content. |
| **Shared lists with descriptions** | Craft types, tools, materials, and cultures are reusable items, so filters work across crafts; users can add missing items, and admins can merge duplicates. |
| **Several places per craft, with an optional origin** | Many crafts are made in more than one place; one pin per place keeps the map honest. |
| **Stories from the community** | The author's text is one voice; other people's stories add the cultural context the interviews asked for. |
| **Services and selectors in the backend** | Business rules live in one layer and are tested through the API; an import contract keeps layers apart. |
| **One response envelope** | The frontend handles success, validation errors, and server errors in one way. |
| **Server-side address lookup with caching** | Respects the Nominatim usage policy and keeps the browser free of third-party calls. |
| **Practice status with a source, corrected by reports** | Interviews asked whether a craft is still practiced; a status is only as good as its source, so every status names one and any user can report it to an admin. |
| **Names in other languages stored from Wikidata** | Searches in Turkish or with other words find crafts without calling Wikidata at search time; its data is CC0. |
| **Uploads kept in the database on the free host** | The free host has no persistent disk; keeping files in PostgreSQL makes them survive redeploys without a paid service. |
| **Accessibility from the start** | A list view of the map, keyboard support, labeled controls, and automated axe checks in the tests. |

## 7. How the design meets the non-functional requirements

| Requirement | Design |
|---|---|
| NFR-02 Performance | Lightweight pins and clustering; full craft data loads when a pin is opened; indexes on the filter columns; a notice while the free host wakes up |
| NFR-03 Responsiveness | Mobile-first layouts; filters in a panel and pin previews as bottom sheets on phones |
| NFR-05 Accessibility | A list view of every map, keyboard support, labeled fields, WCAG AA contrast, axe checks in the tests |
| NFR-06 Maintainability | One-way module dependencies checked in CI; business rules in services; tested migrations |
| NFR-08 Privacy | Email hidden by default; only city and country are public |
| NFR-09 Security | Argon2, short-lived access tokens, rotated refresh tokens, rate limits, upload checks, Content Security Policy |
| NFR-10 Deployment and reliability | Docker containers; deployment only from a passing `main`; uploads kept in the database on the deployment |
| NFR-11 Observability | One structured log line per request, with secrets masked |
| NFR-12 Third-party usage | Nominatim and Wikidata are called only by the backend; lookups are cached and names are stored |
