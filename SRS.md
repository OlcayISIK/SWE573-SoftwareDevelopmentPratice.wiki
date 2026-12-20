# Software Requirements Specification (SRS)

**Project:** Indigenous Crafts, an interactive world map of handmade crafts and the cultures that make them
**Author:** Olcay Işık
**Version:** 2.0, the final requirements of the release v0.9

This page is the final SRS: 31 functional and 12 non-functional requirements, with the use cases and the diagrams. It describes only the system as it is now.

## Contents

1. [Introduction](#1-introduction)
2. [Definitions](#2-definitions)
3. [Overall description](#3-overall-description)
4. [Functional requirements](#4-functional-requirements)
5. [Non-functional requirements](#5-non-functional-requirements)
6. [External interfaces](#6-external-interfaces)
7. [Use cases](#7-use-cases)
8. [Class diagram](#8-class-diagram)
9. [Sequence diagrams](#9-sequence-diagrams)
10. [State diagrams](#10-state-diagrams)
11. [Traceability](#11-traceability)
12. [Open items](#12-open-items)

## 1. Introduction

### 1.1 Purpose

This document specifies what Indigenous Crafts does and how well it must do it. It is the reference for design, implementation, and testing.

### 1.2 Scope

Visitors explore crafts on a map and in a list, with search and filters, without registering. Registered users publish craft entries, share stories about crafts, add missing items to the shared lists, favorite crafts, follow other users, receive notifications, report problem content, and keep a public profile with privacy controls. Admins review the reports.

Not in this release: an AI assistance layer (FR-20) and related crafts (FR-31).

### 1.3 Stakeholders

Students and learners, educators and researchers, museum and heritage organizations, casual learners interested in world cultures, craft practitioners and cultural communities (indirect), the course instructor (evaluator), and the system administrator.

### 1.4 Version history

| Version | Date | Release |
|---|---|---|
| 0.1 | 4 October 2026 | Draft for the design and specification milestone |
| 1.0 | 23 November 2026 | MVP (0.2.0-beta) |
| 2.0 | 4 December 2026 | Final requirements (v0.9) |

Requirement IDs never change between versions. What changed and why is in the [SRS v2.0 PDF](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_SRS_v2.0.pdf); later edits of this page are in its wiki history.

### 1.5 Related pages

- [[Requirements Elicitation]]: where the requirements come from
- [[Design]]: how the system is built to meet them
- [[Requirement Status]]: the code, tests, and live feature of each requirement
- [[Testing]]: how the requirements are tested

## 2. Definitions

### 2.1 Terms

| Term | Meaning |
|---|---|
| **Guest** | A visitor who has not registered. Can browse all public content. |
| **Registered user** | A user who registered with an email address. After verifying it, can publish crafts, share stories, add list items, favorite, follow, report, and manage a profile. |
| **Admin** | A trusted moderator who reviews reports and edits, hides, removes, or merges content. |
| **Craft entry** | A record describing one craft: its category, craft type, culture, places, description, story, attributes, date, and media. |
| **Place** | A location where a craft is made: address, city, country, and map pin. A craft has 1 to 10 places, and one of them can be marked as the origin. |
| **List item** | An entry in a shared list: category, craft type, tool, material, or culture. Each has a description. Seeded items come with the system; users can add more. |
| **Story** | A registered user's own text about a craft: what it means to them, how it is made where they live, or its history. One per user per craft. |
| **Report** | A flag a registered user raises on a craft, a user-added list item, a story, or a practice status that they consider inaccurate, inappropriate, disrespectful, a duplicate, or wrong. |
| **Part** | A part of a craft made of its own materials, such as the blade and the handle of a knife, with its own tools, colors, and dimensions. |
| **Practice status** | Whether a craft is still practiced: unknown, living, endangered, or no longer practiced, with the source it is based on. |
| **Wikidata link** | A list item's link to an item in Wikidata, whose English and Turkish names and broader kinds are stored with it for searching. |

### 2.2 Acronyms

| Acronym | Meaning |
|---|---|
| API | Application programming interface |
| CI | Continuous integration: the automated checks that run on every change |
| FR, NFR | Functional requirement, non-functional requirement |
| JWT | JSON Web Token, used for signed-in sessions |
| MVP | Minimum viable product, the first release |
| SRS | Software Requirements Specification |
| TC | Test case |
| UC | Use case |
| WCAG | Web Content Accessibility Guidelines |

## 3. Overall description

### 3.1 Product context

Indigenous Crafts is a new, self-contained web application. It uses a few outside services:

```mermaid
flowchart LR
    G["👤 Guest"]
    U["👤 Registered user"]
    A["👤 Admin"]
    S(["Indigenous Crafts"])
    T["OpenStreetMap: map tiles"]
    N["Nominatim: address lookup"]
    W["Wikidata: names in other languages"]
    V["YouTube and Vimeo: video players"]
    E["Email service"]
    G --> S
    U --> S
    A --> S
    S --> T
    S --> N
    S --> W
    S --> V
    S -.->|"not set up on the live site yet"| E
```

### 3.2 Main features

- Explore crafts on a map and in a list, with search and filters
- Publish crafts with places, photos, materials, tools, and stories
- Show whether each craft is still practiced, with a source
- Favorite crafts, follow people, and get notifications
- Report content, and review reports as an admin

### 3.3 User classes

| User class | Capabilities |
|---|---|
| **Guest** | Browse the map, the list, craft entries, stories, and public profiles; search and filter. Cannot publish, favorite, follow, or report; is asked to sign in instead. |
| **Registered user** | Everything a guest can do, plus publish, edit, and delete own crafts; share, edit, and delete own stories; add list items; set the practice status of own crafts; favorite; follow; receive notifications; report; edit own profile and privacy settings. |
| **Admin** | Everything a registered user can do, plus review reports on crafts, list items, stories, and practice statuses, edit, hide, remove, or merge content, and link list items to Wikidata. |

### 3.4 Assumptions

- Users have internet access and a modern browser on a computer or phone.
- Users publish directly, without pre-approval. Accuracy is kept through reports and admin review (FR-10 to FR-12).
- Content is in the users' own words or sourced by them; the system does not verify facts before publication.

### 3.5 Dependencies

| The system depends on | For | If it is not available |
|---|---|---|
| OpenStreetMap tiles | The map background | The list view still shows the crafts |
| OpenStreetMap Nominatim | Address lookup | The pin is placed by hand (FR-27.3) |
| Wikidata | Names of new list items in other languages | The item is added without them; search keeps working (NFR-12.3) |
| Email service | Verification and password reset | See [Open items](#12-open-items) |
| Hosting (Render) and PostgreSQL | Running the system and storing its data | The system is not available |

### 3.6 Constraints

- Academic project scope and timeline, with the final deadline on 12 December 2026.
- Free hosting: services sleep after 15 idle minutes and take about a minute to wake up, and the disk is not kept, so uploaded files are stored in the database.
- No email service is configured on the deployment yet, so it verifies new accounts automatically (see [Open items](#12-open-items)).
- The address lookup uses OpenStreetMap Nominatim and must follow its usage policy (NFR-12).

## 4. Functional requirements

The priority of each requirement is in parentheses: Must, Should, Could, or Won't (this release). Requirements are grouped by topic, so the IDs are not in order within a group.

### 4.1 Browsing and access

**FR-01 Browsing without an account** (Must)
- FR-01.1 Guests shall be able to view the map, the craft list, craft entries, categories, stories, and public profiles without registering.

**FR-02 Accounts** (Must)
- FR-02.1 Users shall be able to register with an email address.
- FR-02.2 Users shall verify their email address through a link sent by email.
- FR-02.3 Users shall be able to log in with their email and password, and log out.
- FR-02.4 Users shall be able to reset a forgotten password by email.

**FR-03 Browsing all entries** (Must)
- FR-03.1 Registered users shall be able to browse craft entries added by all users, including other users' uploads.

### 4.2 Craft entries

**FR-04 Craft entry** (Must)
- FR-04.1 Each craft entry shall include a name, a category, a craft type from the chosen category, a culture, and a description.
- FR-04.2 Each craft entry shall have 1 to 10 places, each with an address and a map pin.
- FR-04.3 One place can be marked as the origin; otherwise all places are equal.
- FR-04.4 Tools and materials are optional, up to 20 of each.

**FR-05 Description and story** (Must)
- FR-05.1 The description shall say what the craft is and how it is made.
- FR-05.2 An optional story shall say how to understand the craft: its history, the meaning of its motifs, who makes it, and its role in the community.
- FR-05.3 The craft page shall show both.

**FR-06 Media** (Must for photos; Should for videos and documents)
- FR-06.1 An entry can include photos (JPEG, PNG, or WebP, up to 5 MB), each with alt text.
- FR-06.2 An entry can include video links, for example to YouTube, shown in an embedded player.
- FR-06.3 An entry can include PDF documents up to 10 MB.
- FR-06.4 Media can have captions.
- FR-06.5 An entry shall have at most 20 media items.

**FR-07 Craft attributes and parts** (Must)
- FR-07.1 An entry can have dimension rows: height, width, depth, length, diameter, circumference, thickness, weight, and volume, each with a unit suited to it.
- FR-07.2 An entry can have up to 10 colors, entered in any CSS notation and stored as hex with optional opacity.
- FR-07.3 An entry can have distinguishing features, for example the color and glaze of Kütahya çinisi.
- FR-07.4 A craft can list up to 10 parts, for example a blade and a handle, each with a name, at least one material, and its own tools, colors, and dimensions.

**FR-08 Origin of a craft** (Must)
- FR-08.1 Each entry shall show its culture, with the culture's homeland and description.
- FR-08.2 Each entry shall show its places with address, city, and country, each pinned on a map.

**FR-09 Categories** (Must)
- FR-09.1 Entries shall be organized into categories, for example ceramics, textiles, woodwork, and metalwork.
- FR-09.2 Each category shall have an icon, a description, and its own craft types.

### 4.3 Contribution and moderation

**FR-10 Publishing** (Must)
- FR-10.1 Registered users with a verified email address shall be able to publish craft entries directly, without prior admin approval.

**FR-11 Reporting** (Must)
- FR-11.1 Registered users shall be able to report a craft entry or a story as inaccurate, inappropriate, or disrespectful.
- FR-11.2 Registered users shall be able to report a list item added by another user as a duplicate, inaccurate, or inappropriate, also from the craft form.
- FR-11.3 Users shall be able to report a craft's practice status as wrong, with what it should be and a source or a note (FR-30).
- FR-11.4 A user shall have at most one open report per item.

**FR-12 Admin review** (Must)
- FR-12.1 Admins shall review reports in queues and act on them.
- FR-12.2 On a reported craft, admins can edit, hide, remove, or dismiss.
- FR-12.3 On a reported list item, admins can edit, hide, merge into another item, or dismiss.
- FR-12.4 On a reported story, admins can hide, remove, or dismiss.
- FR-12.5 On a reported practice status, admins can accept or reject, with a reason.
- FR-12.6 Each action shall be recorded with the admin and a reason, and a report is reviewed once.
- FR-12.7 Reporters of crafts and stories shall be notified of the outcome.
- FR-12.8 Hiding, removing, or merging content shall also close the other open reports on it.
- FR-12.9 Admins can link list items to Wikidata and add other names.

**FR-28 Editing and deleting crafts** (Must)
- FR-28.1 Authors shall be able to edit and delete their own craft entries.
- FR-28.2 Admins shall be able to edit and delete any entry.
- FR-28.3 Deleted entries shall be kept in the database for audit but no longer shown.

### 4.4 Social features

**FR-13 Favorites** (Should)
- FR-13.1 Registered users shall be able to favorite craft entries.

**FR-14 Following** (Should)
- FR-14.1 Registered users shall be able to follow other users.
- FR-14.2 Registered users shall see the crafts that people they follow added in the last three days.

**FR-15 Notifications** (Should)
- FR-15.1 Registered users shall receive an in-app notification when:
  - a followed user publishes a craft
  - a favorited craft is updated
  - a favorited craft's practice status changes
  - someone shares a story about their craft
  - their report is reviewed
  - their practice status report is reviewed
- FR-15.2 The header shall show the unread count.

**FR-26 Stories** (Should)
- FR-26.1 Registered users shall be able to share one story of their own about any craft, up to 5,000 characters.
- FR-26.2 Writers shall be able to edit or delete their story.
- FR-26.3 The craft page shall list stories with the writer's name.
- FR-26.4 The craft's author shall be notified of a new story.

### 4.5 Profiles and privacy

**FR-16 Profile** (Must)
- FR-16.1 Each registered user shall have a profile with a display name, a bio, a general location (city and country), and an optional avatar photo up to 2 MB.

**FR-17 Email privacy** (Must)
- FR-17.1 A user shall be able to hide their email address from other users.
- FR-17.2 Email shall never be shown to other users unless the user chooses to show it.

**FR-18 Location privacy** (Must)
- FR-18.1 Other users shall see only the general location of a profile (city and country, for example "İstanbul, Türkiye"), not a precise address.

**FR-19 Public profile** (Must)
- FR-19.1 Other users shall be able to view a registered user's public profile and the entries that user has added.

### 4.6 Lists and data entry

**FR-24 Date of a craft** (Could)
- FR-24.1 An entry can record when the craft, or the piece shown, was made: unknown, a year (BC or AD, optionally approximate), or an exact date.

**FR-25 Shared lists** (Should)
- FR-25.1 Categories, craft types, tools, materials, and cultures shall be shared lists, seeded with descriptions.
- FR-25.2 Verified users shall be able to add an item with an optional description, and an icon for a category.
- FR-25.3 Adding a name that already exists, ignoring case, shall return the existing item.
- FR-25.4 Hidden items cannot be chosen again.
- FR-25.5 When adding an item, the user can pick the Wikidata item they mean, so its other names are stored with it.

**FR-27 Placing a craft** (Should)
- FR-27.1 The user shall be able to look up an address to get its coordinates.
- FR-27.2 The user shall be able to place the pin on a map to fill in the address.
- FR-27.3 If the lookup fails, the pin can still be placed by hand.

**FR-29 Drafts** (Could)
- FR-29.1 The craft form shall keep a draft in the browser, so a reload does not lose the author's work.

### 4.7 Search and exploration

**FR-21 Search** (Must)
- FR-21.1 Users shall be able to search crafts by text.
- FR-21.2 The search shall look in the craft's name, description, story, category, craft type, culture, tools, materials, and distinguishing features; in its parts' names, materials, and tools; and in the address, city, and country of any of its places.
- FR-21.3 Every word must start a word in these texts, so "tile" finds tiles but not textiles.
- FR-21.4 The search shall also match the English and Turkish names of list items, with or without Turkish letters, and their narrower kinds, so a search for carpet finds kilims.
- FR-21.5 The results shall say what else was matched and offer an exact search.
- FR-21.6 The map and the list shall show the same results.

**FR-22 Filters** (Should)
- FR-22.1 Users shall be able to filter by category, craft type, culture, country, main color, and practice status.
- FR-22.2 Each filter shall list only values that the other filters' results have, with counts.
- FR-22.3 Filters and search shall be kept in the page address, so a filtered view can be shared and the back button works.

**FR-23 Search near a place** (Could)
- FR-23.1 Users shall be able to search near a place: the map moves to the place and shows the crafts with a place in that area.

### 4.8 Practice status

**FR-30 Is it still practiced?** (Should)
- FR-30.1 Each craft shall show whether it is still practiced: unknown (the default), living, endangered, or no longer practiced, with the source it is based on.
- FR-30.2 The author sets it in the craft form.
- FR-30.3 Other users can report a wrong status with what it should be and a source or a note.
- FR-30.4 Admins accept or reject these reports with a reason.
- FR-30.5 Every change shall be recorded with who made it, the old and new status, the source, and the reason.
- FR-30.6 Users who favorited the craft shall be notified when it changes.

### 4.9 Future scope

These two requirements are not part of this release.

**FR-20 AI assistance layer** (Could, future)
- FR-20.1 Suggest descriptions and categories for new entries, and flag possible issues in submissions. To be evaluated later ([#24](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/24)).

**FR-31 Related crafts** (Won't, this release)
- FR-31.1 The craft page shows related crafts: crafts that share a category, craft type, culture, tool, or material.

### 4.10 Business rules

These rules apply across the requirements above.

- **BR-01** Publishing a craft, sharing a story, adding a list item, and reporting a practice status need a verified email address.
- **BR-02** Users cannot report their own crafts, stories, or list items.
- **BR-03** Only list items added by users can be reported, not the ones that came with the system.
- **BR-04** The author of a craft tells its story in the craft entry and cannot also share a story about it.
- **BR-05** Users cannot follow themselves.
- **BR-06** A hidden craft is visible only to its author and admins.
- **BR-07** A list item can be merged only into another item of the same kind.

## 5. Non-functional requirements

**NFR-01 Usability**
- NFR-01.1 A first-time user shall find and open a craft entry within 30 seconds, without instructions.

**NFR-02 Performance**
- NFR-02.1 The map shall load within 3 seconds on a standard broadband connection once the service is awake. The first request after the free host wakes up is excluded.
- NFR-02.2 The map shall load lightweight pins and group nearby pins into clusters; full craft data loads only when a pin is opened.
- NFR-02.3 While the host wakes, the site shall show a notice with the waiting time and load the page by itself when the server answers.

**NFR-03 Responsiveness**
- NFR-03.1 The system shall be usable on both desktop and mobile screen sizes.

**NFR-04 Accuracy and cultural respect**
- NFR-04.1 Content is published directly by registered users; accuracy shall be kept through reporting and admin review of crafts, list items, and stories (FR-11, FR-12), with every outcome recorded.
- NFR-04.2 Entries should use respectful, non-stereotyping language.
- NFR-04.3 Photos shall credit their source and license.

**NFR-05 Accessibility**
- NFR-05.1 Every photo shall have alt text.
- NFR-05.2 Text and controls shall meet WCAG AA contrast.
- NFR-05.3 Every map view shall have a list alternative.
- NFR-05.4 All actions shall work with a keyboard, with a visible focus outline, and form fields shall be labelled.
- NFR-05.5 Motion shall stop when the system asks for reduced motion.
- NFR-05.6 Automated accessibility checks shall run in the test suite.

**NFR-06 Maintainability**
- NFR-06.1 The craft data structure can change without changing core map code.
- NFR-06.2 Backend modules shall depend on each other in one direction only, enforced in CI.
- NFR-06.3 Every data model change shall come with a tested migration that converts existing records.

**NFR-07 Scalability**
- NFR-07.1 New craft entries and pins can be added without a major redesign.

**NFR-08 Privacy**
- NFR-08.1 Personal data beyond general location shall be visible only to the user, unless the user chooses to share it.
- NFR-08.2 Email shall be hidden from other users by default (FR-17).

**NFR-09 Security**
- NFR-09.1 Passwords shall be hashed with Argon2.
- NFR-09.2 Sessions shall use short-lived access tokens (15 minutes) and refresh tokens (7 days) that are rotated and cannot be reused. A password reset ends all sessions.
- NFR-09.3 Request rates shall be limited, with stricter limits on registration, login, password reset, reports, list additions, and address lookups.
- NFR-09.4 Uploads shall be checked for type and size and stored under random names.
- NFR-09.5 The site shall send a Content Security Policy and never render user content as raw HTML.

**NFR-10 Deployment and reliability**
- NFR-10.1 The system shall run in Docker containers (database, backend, frontend) with one command.
- NFR-10.2 Every change shall run all automated tests, and only a change on main that passes them is deployed.
- NFR-10.3 A health endpoint shall report whether the backend is up.
- NFR-10.4 Uploaded files shall be kept in the database on the deployment, so they survive redeploys.

**NFR-11 Observability**
- NFR-11.1 Every API request shall be logged in a structured format, with passwords, tokens, and other sensitive values masked.

**NFR-12 Third-party usage**
- NFR-12.1 The address lookup shall follow the OpenStreetMap Nominatim usage policy: at most one request per second, an identifying client name, and cached results.
- NFR-12.2 Map tiles shall show the OpenStreetMap attribution.
- NFR-12.3 Wikidata names (CC0) shall be stored with each list item and refreshed in batches, so searches never call Wikidata.
- NFR-12.4 Sample photos shall be freely licensed and credited.

## 6. External interfaces

### 6.1 User interface

- The system is a website with these main pages: map, craft list, craft page, craft form, profile, favorites, notifications, sign-in pages, and admin review pages.
- It works in a current browser on a computer or phone (NFR-03) and meets the accessibility rules of NFR-05. The automated tests use Chromium only.
- The interface language is English. Search also understands Turkish names (FR-21.4).

### 6.2 Hardware interface

None. The system needs no special hardware, sensors, or location access.

### 6.3 Software interfaces

| Interface | Direction | Input and output |
|---|---|---|
| REST API under `/api/v1/` | Website to backend | JSON requests; every response has `success`, `data`, `message`, and, for failures, `errors`. Described with OpenAPI at [/api/docs/](https://indigenous-crafts-api.onrender.com/api/docs/). |
| PostgreSQL 16 | Backend to database | All data, and the uploaded files on the live site |
| OpenStreetMap Nominatim | Backend to service | Address in, coordinates out, and the reverse; cached for a day |
| Wikidata | Backend to service | Name in, matching items with English and Turkish names out |
| OpenStreetMap tiles | Browser to service | Map images |
| YouTube and Vimeo | Browser to service | Embedded video players |

### 6.4 Communication interfaces

- The live site uses HTTPS. Files are uploaded as multipart form data.
- Signed-in requests carry a JWT access token (NFR-09.2).
- Emails are sent through an email service set in the configuration.

### 6.5 Design and compliance limits

- Accessibility: WCAG AA contrast and keyboard use (NFR-05).
- OpenStreetMap: the Nominatim usage policy and the map attribution (NFR-12.1, NFR-12.2).
- Licenses: sample photos are freely licensed and credited; Wikidata data is CC0 (NFR-12.3, NFR-12.4).
- Uploads: photos up to 5 MB, PDF documents up to 10 MB, avatars up to 2 MB, at most 20 media items per craft (FR-06, FR-16).

## 7. Use cases

### 7.1 Use case diagram

A registered user can do everything a guest can, and an admin everything a registered user can.

```mermaid
flowchart LR
    G["👤 Guest"]
    U["👤 Registered user"]
    A["👤 Admin"]
    subgraph S["Indigenous Crafts"]
        UC01(["UC-01 Browse the map and the list"])
        UC02(["UC-02 Register with email"])
        UC03(["UC-03 Search and filter crafts"])
        UC05(["UC-05 View a craft"])
        UC11(["UC-11 View a public profile"])
        UC12(["UC-12 Log in or reset the password"])
        UC04(["UC-04 Add a craft"])
        UC13(["UC-13 Edit or delete own craft"])
        UC14(["UC-14 Share a story"])
        UC06(["UC-06 Report content"])
        UC15(["UC-15 Report the practice status"])
        UC08(["UC-08 Favorite a craft"])
        UC09(["UC-09 Follow a user"])
        UC10(["UC-10 Edit profile and privacy"])
        UC07(["UC-07 Review reports"])
        UC16(["UC-16 Add a list item"])
    end
    G --- UC01
    G --- UC02
    G --- UC03
    G --- UC05
    G --- UC11
    G --- UC12
    U --- UC04
    U --- UC16
    U --- UC13
    U --- UC14
    U --- UC06
    U --- UC15
    U --- UC08
    U --- UC09
    U --- UC10
    A --- UC07
    UC16 -.->|"«extend»"| UC04
    U -->|"is also a"| G
    A -->|"is also a"| U
```

### 7.2 Use case descriptions

**UC-01 Browse the map and the list** (FR-01, FR-03)
- **Actor:** Guest, registered user
- **Precondition:** None; no account is needed.
- **Main flow:** 1. The user opens the site. 2. The system shows the world map with craft pins. 3. The user zooms, pans, or switches to the list. 4. The user clicks a pin and opens the craft (UC-05).
- **Alternative:** A guest tries to add, favorite, follow, or report: the system asks them to sign in.
- **Result:** The user has seen public content.

**UC-02 Register with email** (FR-02)
- **Actor:** Guest
- **Precondition:** The guest has an email address.
- **Main flow:** 1. The guest enters an email and a password. 2. The system checks them, creates the account, and emails a verification link. 3. The user opens the link. 4. The system marks the email as verified.
- **Alternative:** The email is already registered or the password is weak: the system shows the error. The link is invalid: the user can ask for a new one.
- **Result:** A verified account exists and can publish.

**UC-03 Search and filter crafts** (FR-21, FR-22, FR-23)
- **Actor:** Guest, registered user
- **Precondition:** None.
- **Main flow:** 1. The user types words, picks filters, or enters a place. 2. The system finds the matching crafts. 3. The system shows them on the map and in the list, with the filter counts.
- **Alternative:** Nothing matches: the system says so and offers to clear the filters.
- **Result:** The user sees only matching crafts, at an address that can be shared.

**UC-04 Add a craft** (FR-04 to FR-10, FR-24, FR-27, FR-29)
- **Actor:** Registered user
- **Precondition:** The user is signed in and the email is verified.
- **Main flow:** 1. The user fills in the name, category, craft type, culture, and description. 2. The user adds one or more places by address or on the map. 3. The user adds optional details: story, tools, materials, parts, dimensions, colors, date, practice status, and media. 4. The user publishes. 5. The system checks and saves the craft, shows its page, and notifies the followers.
- **Alternative:** A list item is missing: the user adds it (UC-16). A field is missing or wrong: the system shows what to fix. The email is not verified: the system asks the user to verify it.
- **Result:** The craft is public at once, without admin approval.

**UC-05 View a craft** (FR-05 to FR-08, FR-26, FR-30)
- **Actor:** Guest, registered user
- **Precondition:** The craft is published.
- **Main flow:** 1. The user opens a craft. 2. The system shows its photos, description, story, facts, places, practice status, and the stories other people shared.
- **Alternative:** The craft is hidden or removed: the system shows the not found page. The author and admins can still open a hidden craft.
- **Result:** The user has read the craft page.

**UC-06 Report content** (FR-11)
- **Actor:** Registered user
- **Precondition:** The user is signed in, and the craft, story, or list item was added by another user.
- **Main flow:** 1. The user chooses Report. 2. The user picks a reason and can add a note. 3. The system saves the report and confirms it.
- **Alternative:** The user already has an open report on it: the system says it is under review.
- **Result:** The report waits in the admin queue (UC-07).

**UC-07 Review reports** (FR-12, FR-30)
- **Actor:** Admin
- **Precondition:** The admin is signed in and a report is open.
- **Main flow:** 1. The admin opens a queue: crafts, list items, stories, or practice statuses. 2. The admin opens a report. 3. The admin chooses an action and gives a reason. 4. The system applies the action, records it, and closes the report. 5. The system notifies the reporter (not for list items).
- **Alternative:** The report was already reviewed: the system refuses a second review.
- **Result:** The report is closed and its outcome is recorded.

**UC-08 Favorite a craft** (FR-13)
- **Actor:** Registered user
- **Precondition:** The user is signed in.
- **Main flow:** 1. The user presses the heart on a craft. 2. The system adds it to the user's favorites.
- **Alternative:** The user presses it again: the system removes the craft from the favorites.
- **Result:** The craft is in the user's favorites, and the user is notified when it changes.

**UC-09 Follow a user** (FR-14, FR-15)
- **Actor:** Registered user
- **Precondition:** The user is signed in and opens another user's profile.
- **Main flow:** 1. The user chooses Follow. 2. The system saves it. 3. When the followed user publishes a craft, the system notifies the user.
- **Alternative:** The user unfollows: the notifications stop.
- **Result:** The user hears about new crafts from this person.

**UC-10 Edit profile and privacy** (FR-16, FR-17, FR-18)
- **Actor:** Registered user
- **Precondition:** The user is signed in.
- **Main flow:** 1. The user edits the display name, bio, city, country, or avatar. 2. The user chooses whether others can see the email (hidden by default). 3. The system saves the changes.
- **Alternative:** A value is not valid: the system shows what to fix.
- **Result:** Other users see only what the user allows.

**UC-11 View a public profile** (FR-18, FR-19)
- **Actor:** Guest, registered user
- **Precondition:** The profile exists.
- **Main flow:** 1. The user opens a contributor's profile. 2. The system shows the name, bio, city, country, and the crafts this person added.
- **Alternative:** The contributor chose to show the email: the system shows it too.
- **Result:** The user has seen the public profile.

**UC-12 Log in or reset the password** (FR-02)
- **Actor:** Guest
- **Precondition:** The guest has an account.
- **Main flow:** 1. The guest enters the email and password. 2. The system checks them and starts a session.
- **Alternative:** The details are wrong: the system shows an error. The password is forgotten: the system emails a link that works once, the user sets a new password, and all older sessions end.
- **Result:** The user is signed in, or has a new password to sign in with.

**UC-13 Edit or delete own craft** (FR-28)
- **Actor:** Registered user (the author)
- **Precondition:** The user is signed in and added the craft. Admins can do this for any craft.
- **Main flow:** 1. The author opens the craft and chooses Edit. 2. The author changes it and saves. 3. The system checks and saves the changes, and notifies the users who favorited it.
- **Alternative:** The author chooses Delete and confirms: the craft is no longer shown.
- **Result:** The craft is changed or deleted.

**UC-14 Share a story** (FR-26)
- **Actor:** Registered user
- **Precondition:** The user is signed in, the email is verified, and another user added the craft.
- **Main flow:** 1. The user writes a story about the craft. 2. The system saves it, shows it on the craft page, and notifies the craft's author.
- **Alternative:** The user already shared a story on this craft: they can edit or delete it instead.
- **Result:** The story is public with the writer's name.

**UC-15 Report the practice status** (FR-30)
- **Actor:** Registered user
- **Precondition:** The user is signed in, the email is verified, and another user added the craft.
- **Main flow:** 1. The user chooses Report this status. 2. The user picks the right status and gives a source or a note. 3. The system saves the report for admin review (UC-07).
- **Alternative:** The user already has an open report on this status: the system says it is under review.
- **Result:** If an admin accepts it, the craft's status and source change.

**UC-16 Add a list item** (FR-25)
- **Actor:** Registered user
- **Precondition:** The user is signed in, the email is verified, and the category, craft type, tool, material, or culture is missing from the craft form.
- **Main flow:** 1. The user enters a name and an optional description. 2. The user can pick the matching Wikidata item. 3. The system adds the item for everyone and selects it in the form.
- **Alternative:** The name already exists: the system selects the existing item.
- **Result:** Everyone can use the new item.

## 8. Class diagram

The classes of the system with their main attributes and operations. The operations are the actions the requirements ask for; [[Design]] shows where they are in the code.

### 8.1 Crafts and their content

```mermaid
classDiagram
    direction TB
    class User {
        +String email
        +Role role
        +Boolean isEmailVerified
        +register()
        +verifyEmail()
        +resetPassword()
    }
    class Profile {
        +String displayName
        +String bio
        +String city
        +String country
        +Image avatar
        +Boolean showEmail
        +update()
    }
    class Craft {
        +String name
        +String description
        +String story
        +CraftDate date
        +Dimension[] dimensions
        +String distinguishingFeatures
        +Status status
        +PracticeStatus practiceStatus
        +String practiceStatusSource
        +publish()
        +update()
        +delete()
        +hide()
        +setPracticeStatus()
    }
    class Place {
        +String address
        +String city
        +String country
        +Decimal latitude
        +Decimal longitude
        +Boolean isOrigin
    }
    class Part {
        +String name
        +String[] colors
        +Dimension[] dimensions
    }
    class Color {
        +String value
        +String mainColor
    }
    class Media {
        +MediaType type
        +File file
        +String url
        +String caption
        +String altText
    }
    class Story {
        +String text
        +Status status
        +share()
        +edit()
        +delete()
        +hide()
    }
    class PracticeStatusChange {
        +PracticeStatus oldStatus
        +PracticeStatus newStatus
        +String source
        +String reason
    }
    User "1" *-- "1" Profile
    User "1" --> "0..*" Craft : publishes
    User "1" --> "0..*" Story : writes
    Craft "1" *-- "1..10" Place
    Craft "1" *-- "0..10" Part
    Craft "1" *-- "0..10" Color
    Craft "1" *-- "0..20" Media
    Craft "1" *-- "0..*" Story
    Craft "1" *-- "0..*" PracticeStatusChange
```

### 8.2 Shared lists

Categories, craft types, tools, materials, and cultures are all list items.

```mermaid
classDiagram
    direction TB
    class ListItem {
        <<abstract>>
        +String name
        +String description
        +Boolean isHidden
        +String wikidataId
        +String[] otherNames
        +add()
        +edit()
        +hide()
        +merge()
    }
    class Category {
        +String icon
    }
    class CraftType
    class Tool
    class Material
    class Culture {
        +String homeland
    }
    ListItem <|-- Category
    ListItem <|-- CraftType
    ListItem <|-- Tool
    ListItem <|-- Material
    ListItem <|-- Culture
```

How crafts and their parts use them. The numbers show how many each craft or part has; any list item can be used by many crafts.

```mermaid
classDiagram
    direction LR
    class Craft
    class Part
    class Category
    class CraftType
    class Culture
    class Tool
    class Material
    Craft --> "1" Category : is in
    Craft --> "1" CraftType : is a
    Craft --> "1" Culture : comes from
    Craft --> "0..20" Tool : is made with
    Craft --> "0..20" Material : is made of
    Category "1" --> "0..*" CraftType : contains
    Craft "1" *-- "0..10" Part
    Part --> "0..*" Tool : is made with
    Part --> "1..*" Material : is made of
```

### 8.3 Social features and moderation

```mermaid
classDiagram
    direction TB
    class User
    class Craft
    class Story
    class ListItem
    class Notification {
        +NotificationType type
        +Boolean isRead
        +markRead()
    }
    class Report {
        <<abstract>>
        +String note
        +ReportStatus status
        +review()
    }
    class ReviewAction {
        +Action action
        +String reason
        +User admin
    }
    class CraftReport {
        +Reason reason
    }
    class StoryReport {
        +Reason reason
    }
    class ItemReport {
        +ItemReason reason
    }
    class StatusReport {
        +PracticeStatus practiceStatus
        +String source
    }
    User "0..*" --> "0..*" User : follows
    User "0..*" --> "0..*" Craft : favorites
    User "1" --> "0..*" Notification : receives
    User "1" --> "0..*" Report : files
    Report "1" *-- "0..1" ReviewAction : is closed by
    Report <|-- CraftReport
    Report <|-- StoryReport
    Report <|-- ItemReport
    Report <|-- StatusReport
    CraftReport "0..*" --> "1" Craft : about
    StatusReport "0..*" --> "1" Craft : about
    StoryReport "0..*" --> "1" Story : about
    ItemReport "0..*" --> "1" ListItem : about
```

### 8.4 Values

| Type | Values |
|---|---|
| Role | user, admin |
| Status | published, hidden |
| PracticeStatus | unknown, living, endangered, no longer practiced |
| CraftDate | unknown, a year (BC or AD, can be approximate), or an exact date |
| MediaType | photo, video, document |
| Reason (crafts and stories) | inaccurate, inappropriate, disrespectful |
| ItemReason (list items) | duplicate, inaccurate, inappropriate |
| ReportStatus | open, then resolved or dismissed; for practice status reports, open, then approved or rejected |
| Action | crafts: edit, hide, remove, dismiss; stories: hide, remove, dismiss; list items: edit, hide, merge, dismiss; practice statuses: accept, reject |
| NotificationType | new craft from a followed user, favorited craft updated, report reviewed, new story, practice status changed, practice status report reviewed |

## 9. Sequence diagrams

These diagrams show what the actors and the system exchange. [[Design]] shows the main flows inside the system.

### 9.1 Register and verify the email (UC-02)

```mermaid
sequenceDiagram
    actor G as Guest
    participant S as System
    G->>S: Enter email and password
    alt email is free and password is strong
        S->>S: Create the account
        S-->>G: Email a verification link
        G->>S: Open the link
        S-->>G: Email verified
    else email is taken or password is weak
        S-->>G: Show the error
    end
```

### 9.2 Search and filter crafts (UC-03)

```mermaid
sequenceDiagram
    actor U as Guest or registered user
    participant S as System
    U->>S: Type words and choose filters
    S->>S: Match words, other names, and filters
    alt crafts found
        S-->>U: Show them on the map and in the list, with counts
        U->>S: Open a craft
        S-->>U: Show the craft page
    else nothing found
        S-->>U: Say so and offer to clear the filters
    end
```

### 9.3 Add a craft (UC-04)

```mermaid
sequenceDiagram
    actor U as Registered user
    participant S as System
    actor F as Followers
    U->>S: Open the craft form
    S-->>U: Show the form and the shared lists
    opt an item is missing
        U->>S: Add a list item
        S-->>U: Item added and selected
    end
    U->>S: Enter an address
    S-->>U: Place the pin on the map
    U->>S: Publish
    alt the entry is valid
        S->>S: Save the craft
        S-->>U: Show the craft page
        S-->>F: Notify: new craft
    else something is missing or wrong
        S-->>U: Show what to fix
    end
```

### 9.4 Report a craft and review the report (UC-06, UC-07)

```mermaid
sequenceDiagram
    actor U as Registered user
    participant S as System
    actor A as Admin
    U->>S: Report a craft with a reason
    S->>S: Save the report as open
    S-->>U: Report sent
    A->>S: Open the review queue
    S-->>A: Show the open reports
    A->>S: Choose an action and give a reason
    alt edit
        S->>S: Change the craft
    else hide or remove
        S->>S: Take the craft out of public view and close its other open reports
    else dismiss
        S->>S: Leave the craft as it is
    end
    S->>S: Record the action and close the report
    S-->>A: Report closed
    S-->>U: Notify: your report was reviewed
```

### 9.5 Report the practice status (UC-15, UC-07)

```mermaid
sequenceDiagram
    actor U as Registered user
    participant S as System
    actor A as Admin
    actor F as Users who favorited it
    U->>S: Report the status with a source or a note
    S-->>U: Report sent
    A->>S: Open the reported statuses
    S-->>A: Show the open reports
    alt the admin accepts
        A->>S: Accept with a reason
        S->>S: Set the status and source, and record the change
        S-->>F: Notify: practice status changed
    else the admin rejects
        A->>S: Reject with a reason
    end
    S-->>U: Notify: your report was reviewed
```

### 9.6 Share a story (UC-14)

```mermaid
sequenceDiagram
    actor U as Registered user
    participant S as System
    actor C as Author of the craft
    U->>S: Write and share a story about a craft
    alt first story of this user on this craft
        S->>S: Save the story
        S-->>U: Show it on the craft page
        S-->>C: Notify: new story about your craft
    else the user already has one
        S-->>U: Say that one story per craft is allowed
    end
```

## 10. State diagrams

### 10.1 Craft

```mermaid
stateDiagram-v2
    [*] --> Published : publish
    Published --> Published : edit
    Published --> Hidden : admin hides
    Published --> Deleted : author deletes or admin removes
    Hidden --> Deleted : author deletes or admin removes
    Deleted --> [*]
```

A hidden craft is visible only to its author and admins. A deleted craft is no longer shown but is kept for audit.

### 10.2 Report

```mermaid
stateDiagram-v2
    [*] --> Open : user reports
    Open --> Resolved : admin edits, hides, removes, or merges
    Open --> Dismissed : admin dismisses
    Resolved --> [*]
    Dismissed --> [*]
```

A practice status report works the same way, with Approved and Rejected in place of Resolved and Dismissed.

## 11. Traceability

### 11.1 From the elicitation findings to the requirements

The findings come from the interviews ([#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4)), the questionnaire ([#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5)), and the document analysis of the UNESCO and V&A records ([#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6)).

| Elicitation finding | Source | Requirements |
|---|---|---|
| Images first | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | FR-06, NFR-05 |
| Search and filter by material, region, and type | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | FR-21, FR-22, FR-25, FR-09 |
| Browse region by region, like an atlas | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4) | FR-08, FR-23, NFR-02 |
| Depth, history, and real cultural context | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | FR-05, FR-08, FR-26 |
| Use on a phone | [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | NFR-03 |
| Trust and sourcing | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6) | FR-06, FR-11, FR-12, NFR-04, NFR-12 |
| Not generic, templated descriptions | [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | FR-04, FR-05, FR-07, FR-26 |
| Short videos of artisans at work | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4) | FR-06 |
| Museum and heritage metadata (place of origin, date, materials and techniques) | [#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6) | FR-04, FR-07, FR-08, FR-24, FR-25 |
| Link the same technique or material across cultures | [#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6) | FR-22, FR-25 |
| Whether a craft is still practiced | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | FR-30 |
| Audio and side-by-side comparison (lower ranked) | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | Not adopted as requirements: few participants asked for them, and they are not needed for the core workflow |
| AI help (lower ranked) | [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | FR-20 (deferred) |

### 11.2 From the requirements to the use cases

| Requirements | Use cases |
|---|---|
| FR-01, FR-03 | UC-01 |
| FR-02 | UC-02, UC-12 |
| FR-04, FR-09, FR-10, FR-24, FR-27, FR-29 | UC-04 |
| FR-05 to FR-08 | UC-04, UC-05 |
| FR-11 | UC-06, UC-15 |
| FR-12 | UC-07 |
| FR-13 | UC-08 |
| FR-14 | UC-09 |
| FR-15 | UC-07, UC-08, UC-09, UC-14 |
| FR-16, FR-17 | UC-10 |
| FR-18 | UC-10, UC-11 |
| FR-19 | UC-11 |
| FR-21, FR-22, FR-23 | UC-03 |
| FR-25 | UC-16 |
| FR-26 | UC-05, UC-14 |
| FR-28 | UC-13 |
| FR-30 | UC-04, UC-05, UC-07, UC-15 |
| FR-20, FR-31 | None; not in this release |

### 11.3 From the functional requirements to the test cases

The use cases say what must happen; these test cases prove it. The steps and expected results are in the [Test Plan and Results](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v3.0.pdf), section 4. All of them passed for v0.9.

| Requirement | Test cases |
|---|---|
| FR-01 | TC-01 Guest browses the map and the list |
| FR-02 | TC-02 Register and verify an account; TC-03 Log in, refresh, and log out; TC-04 Reset a forgotten password |
| FR-03 | User test T1 (find and open a craft); `test_browsing` |
| FR-04 | TC-05 Publish a craft without approval; TC-11 A craft in several places |
| FR-05 | TC-12 Description and story |
| FR-06 | TC-16 Photos, videos, and documents |
| FR-07 | TC-13 Dimensions with units; TC-14 Colors in any notation; TC-41 Parts of a craft |
| FR-08 | TC-11 A craft in several places |
| FR-09 | TC-07 Pick from the lists and add to them; TC-09 A new category gets an icon |
| FR-10 | TC-05 Publish a craft without approval; TC-06 Unverified users cannot publish |
| FR-11 | TC-22 Report a craft; TC-24 Report and merge a list item; TC-32 Report and hide a story |
| FR-12 | TC-23 Admin reviews a report; TC-24 Report and merge a list item; TC-32 Report and hide a story |
| FR-13 | TC-25 Favorite and follow |
| FR-14 | TC-25 Favorite and follow |
| FR-15 | TC-23 Admin reviews a report; TC-26 Notifications; TC-31 Share a story about a craft; TC-37 A user reports the status and an admin accepts it |
| FR-16 | TC-27 Profiles and privacy |
| FR-17 | TC-27 Profiles and privacy |
| FR-18 | TC-27 Profiles and privacy |
| FR-19 | TC-27 Profiles and privacy |
| FR-20 | Not in this release |
| FR-21 | TC-19 Search by words and patterns; TC-39 Search in other languages |
| FR-22 | TC-18 Filter by category, type, culture, country; TC-20 Filter by main color; TC-38 Filter by practice status |
| FR-23 | TC-21 Search near a place |
| FR-24 | TC-15 Craft date with eras |
| FR-25 | TC-07 Pick from the lists and add to them; TC-08 Lists show descriptions; TC-40 Link a new item to Wikidata |
| FR-26 | TC-31 Share a story about a craft |
| FR-27 | TC-10 Pin a place by address or on the map |
| FR-28 | TC-17 Edit and delete own craft |
| FR-29 | `useDraft.test.ts` |
| FR-30 | TC-36 The author sets the practice status; TC-37 A user reports the status and an admin accepts it; TC-38 Filter by practice status |
| FR-31 | Not in this release |

### 11.4 How the non-functional requirements are checked

| Requirement | Check | Result for v0.9 |
|---|---|---|
| NFR-01 | User test T1: a first-time user finds and opens a craft without help within 30 seconds | Done without help by 3 of 3; time not measured |
| NFR-02 | Load times on the live site are under 3 seconds; TC-35, TC-43 | Met: map pins in 0.15 to 0.19 s |
| NFR-03 | TC-29 on a phone screen; the other end-to-end tests on a desktop | Met |
| NFR-04 | Tests that every sample photo is credited and that each report is reviewed once with its outcome; respectful language is checked by people, through reports | Met |
| NFR-05 | TC-28: axe finds no violations on the main pages | Met |
| NFR-06 | The import check passes in CI; migration tests convert old records | Met |
| NFR-07 | Adding a craft needs no code change; lists are paged, pins are grouped, and TC-35 shows that the number of database queries does not grow | Met |
| NFR-08 | Tests that public profiles and follow lists hide the email by default | Met |
| NFR-09 | TC-03, TC-30 | Met |
| NFR-10 | TC-42; the health check test; the end-to-end tests run on the Docker build | Met |
| NFR-11 | TC-34 | Met |
| NFR-12 | Tests of the one-per-second limit, the client name, and the cache; the photo credit test | Met |

The links from each requirement to its design, code, and tests are on [[Requirement Status]].

## 12. Open items

- **Email delivery (FR-02, FR-10).** The email flows are implemented and tested, but the live site has no email service yet. It verifies new accounts automatically and sends no verification or password reset emails.
- **Time to the first craft (NFR-01).** All three user test participants found and opened a craft without help, but the time was not measured, so the 30-second target is not verified yet.
- **Related crafts (FR-31).** Not in this release; the first item for future work.
- **Practice status sources (FR-30).** Link statuses to UNESCO's lists of intangible cultural heritage where a craft is on them.
- **AI assistance layer (FR-20).** Decide its scope in a later version ([#24](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/24)).
