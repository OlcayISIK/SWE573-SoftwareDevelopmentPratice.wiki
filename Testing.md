# Testing: Plan and Results

How Indigenous Crafts is tested, and what the tests found, for the release v0.9. Requirement IDs (FR, NFR) are those of the [[SRS]].

| | |
|---|---|
| **Build tested** | Commit [`adaffe6`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/adaffe6), 4 December 2026 |
| **Test run** | [GitHub Actions run 47341582206](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/actions/runs/47341582206) |
| **Outcome** | **870 of 870 automated tests passed. All 43 test cases passed. No open defects.** |
| **Not verified yet** | The 30-second target of NFR-01, because the user tests were not timed |

## Contents

1. [Summary of results](#1-summary-of-results)
2. [Test plan](#2-test-plan)
3. [Automated test results](#3-automated-test-results)
4. [Test cases](#4-test-cases)
5. [User tests](#5-user-tests)
6. [Defects](#6-defects)
7. [Running the tests and reading the output](#7-running-the-tests-and-reading-the-output)

## 1. Summary of results

| Suite | Tests | Passed | Failed | Skipped | Run time |
|---|---|---|---|---|---|
| Backend API and integration (pytest) | 562 | 562 | 0 | 0 | 65 s |
| Frontend component and page (Vitest) | 296 | 296 | 0 | 0 | 59 s |
| End-to-end (Playwright) | 12 | 12 | 0 | 0 | 1.3 min |
| **Total** | **870** | **870** | **0** | **0** |  |

| Measure | Result | Target | Status |
|---|---|---|---|
| Backend statements (excluding migrations and tests) | 96.3% (3,785 of 3,929) | 90% | Met |
| Frontend lines | 94.45% (9,615 of 10,179) | 85% | Met |
| Frontend branches | 88.05% (2,204 of 2,503) | None | Reported |
| Frontend functions | 92.15% (693 of 752) | None | Reported |
| Static analysis: ruff, import-linter, ESLint with jsx-a11y, TypeScript, Prettier | No errors | No errors | Met |
| Accessibility: axe on the main pages and dialogs | No violations | No violations | Met |
| Open defects blocking a core journey | None | None | Met |

In the [user tests](#5-user-tests), all three participants completed all four tasks without help.

## 2. Test plan

### 2.1 Goal and scope

The goal is to show that the system meets its requirements and that a change does not break what already works.

**Tested**

- Browsing and search without an account (FR-01, FR-03, FR-21 to FR-23)
- Accounts (FR-02), profiles, and privacy (FR-16 to FR-19)
- Craft entries, places, attributes, dates, media, and lists (FR-04 to FR-10, FR-24, FR-25, FR-27 to FR-29)
- Reports and admin review (FR-11, FR-12)
- Favorites, follows, notifications, and stories (FR-13 to FR-15, FR-26)
- Practice status (FR-30)
- The examples in the API documentation
- The quality requirements (NFR-01 to NFR-12)

**Not tested**

- The AI layer (FR-20) and related crafts (FR-31), which are not in this release
- Load at production scale; the number of database queries is tested instead
- Browsers other than Chromium
- Real email delivery
- The live Nominatim and Wikidata services; tests replace them with stand-ins

### 2.2 Approach

There are many fast API and component tests, a small set of end-to-end journeys, and user tests on the live site. Every feature adds its tests in the same pull request, and every fixed defect in code gets a test that reproduces it.

```mermaid
flowchart LR
    C["Change on a branch"] --> PR["Pull request"]
    PR --> B["Backend tests"]
    PR --> F["Frontend tests"]
    PR --> E["End-to-end tests"]
    B --> Q{"All passed?"}
    F --> Q
    E --> Q
    Q -->|"no"| C
    Q -->|"yes"| M["Merge to main"]
    M --> T["All tests run again"]
    T -->|"passed"| D["Deploy to the live site"]
```

### 2.3 Test levels

| Level | What is tested | Tools | Tests |
|---|---|---|---|
| **Backend API and integration** | Every endpoint through the API against a real PostgreSQL database: validation, permissions, services, migrations, query counts, logging, and the documented API examples | pytest, pytest-django, factory_boy, coverage | 562 |
| **Frontend component and page** | Pages rendered with the real router and data fetching; the API is mocked at the network layer | Vitest, Testing Library, Mock Service Worker, V8 coverage | 296 |
| **Accessibility** | Automated WCAG checks on the main pages and dialogs; elements are found by role and label | axe-core, eslint-plugin-jsx-a11y | Within the frontend tests |
| **End-to-end** | User journeys in a real browser against the production build in Docker Compose | Playwright: desktop Chrome, Pixel 7 | 12 |
| **Static analysis** | Style, types, accessibility lint, backend module boundaries, migrations up to date | ruff, ESLint, TypeScript, Prettier, import-linter | Every change |
| **User tests** | Core journeys by people on the live site (section 5) | The deployed system | 3 participants, 4 tasks |

### 2.4 Environment

| Item | Setting |
|---|---|
| **CI runner** | GitHub Actions, ubuntu-latest |
| **Backend** | Python 3.13.18, Django 5.2.20, pytest 9.2.0, PostgreSQL 16 |
| **Frontend** | Node.js 24, Vitest 3.2.7, React 19.3, Mock Service Worker 2.15, axe-core 4.14 |
| **End-to-end** | Playwright 1.63 with Chromium (Desktop Chrome and Pixel 7 profiles) against docker compose up --build: PostgreSQL, the Django backend, and the frontend production build behind nginx |
| **User tests** | The deployed site on Render, on the participants' own devices |

### 2.5 Test data

- Data migrations fill the shared lists: 12 categories with icons and their craft types, tools, materials, and cultures, each with a description.
- Factories create users, crafts, places, stories, and reports with valid values.
- 48 sample crafts with credited photos are used on the live site and in the user tests.
- End-to-end runs create users and crafts with unique names and remove them afterwards.

### 2.6 Criteria

| Criterion | Rule |
|---|---|
| Entry | The branch builds, type checks, passes lint, and its migrations apply to a database with existing data |
| Pass | Every assertion of a test holds; an accessibility check finds no violations; an end-to-end journey completes |
| Exit for a release | All automated tests pass and none are skipped; backend statement coverage is at least 90% and frontend line coverage at least 85%; static analysis reports no errors; no open defect blocks a core journey (browse, register, publish, report) |

The tested build met all the exit criteria.

### 2.7 Defect management

Defects are logged as GitHub issues with the `bug` label, or fixed in the pull request where they are found. The fix goes in through a pull request whose checks must pass.

### 2.8 Practices

- **Real database.** Backend tests use PostgreSQL, not SQLite, so constraints behave as in production.
- **Accessible queries.** Frontend tests find elements by role and label, the way assistive technology does.
- **Query counts.** List, map, detail, and story endpoints have tests that keep the number of database queries fixed.
- **Migrations are tested** against records in their old shape.
- **Documented examples are tested.** Every request example in the API documentation is sent to the API, and the response must match.

## 3. Automated test results

### 3.1 Backend

562 tests in 31 files, all passed.

| Test file | Tests | Passed | Failed |
|---|---|---|---|
| `test_api_examples` | 21 | 21 | 0 |
| `test_area_filter` | 4 | 4 | 0 |
| `test_auth` | 20 | 20 | 0 |
| `test_browsing` | 27 | 27 | 0 |
| `test_colors` | 29 | 29 | 0 |
| `test_craft_date` | 12 | 12 | 0 |
| `test_craft_migration` | 1 | 1 | 0 |
| `test_craft_stories` | 24 | 24 | 0 |
| `test_crafts` | 50 | 50 | 0 |
| `test_dimensions_migration` | 2 | 2 | 0 |
| `test_geocoding` | 19 | 19 | 0 |
| `test_item_reports` | 33 | 33 | 0 |
| `test_lookups` | 38 | 38 | 0 |
| `test_media` | 23 | 23 | 0 |
| `test_multilingual_search` | 30 | 30 | 0 |
| `test_notifications` | 13 | 13 | 0 |
| `test_parts` | 26 | 26 | 0 |
| `test_places` | 12 | 12 | 0 |
| `test_practice_status` | 27 | 27 | 0 |
| `test_profiles` | 13 | 13 | 0 |
| `test_reference_data` | 2 | 2 | 0 |
| `test_registration` | 20 | 20 | 0 |
| `test_reports` | 11 | 11 | 0 |
| `test_request_logging` | 11 | 11 | 0 |
| `test_review` | 22 | 22 | 0 |
| `test_sample_crafts` | 17 | 17 | 0 |
| `test_social` | 20 | 20 | 0 |
| `test_stored_files` | 4 | 4 | 0 |
| `test_story` | 6 | 6 | 0 |
| `test_story_reports` | 15 | 15 | 0 |
| `test_core` | 10 | 10 | 0 |
| **Total** | **562** | **562** | **0** |

Statement coverage by module:

| Module | Statements | Missed | Covered |
|---|---|---|---|
| `accounts` | 379 | 12 | 96.8% |
| `config` | 95 | 22 | 76.8% |
| `core` | 351 | 19 | 94.6% |
| `crafts` | 1,914 | 46 | 97.6% |
| `moderation` | 873 | 40 | 95.4% |
| `notifications` | 151 | 3 | 98.0% |
| `social` | 166 | 2 | 98.8% |
| **Total** | **3,929** | **144** | **96.3%** |

`config` is lower because it holds the settings and start-up code.

### 3.2 Frontend

296 tests in 23 files, all passed. Coverage: statements 94.45%, branches 88.05%, functions 92.15%, lines 94.45%.

| Test file | Tests | Passed | Failed |
|---|---|---|---|
| `features/crafts/form.test.tsx` | 42 | 42 | 0 |
| `features/crafts/practiceStatus.test.tsx` | 14 | 14 | 0 |
| `features/moderation/moderation.test.tsx` | 21 | 21 | 0 |
| `features/crafts/browsing.test.tsx` | 23 | 23 | 0 |
| `features/crafts/detail.test.tsx` | 20 | 20 | 0 |
| `features/crafts/stories.test.tsx` | 15 | 15 | 0 |
| `features/moderation/storyReports.test.tsx` | 9 | 9 | 0 |
| `features/auth/auth.test.tsx` | 19 | 19 | 0 |
| `features/profiles/profiles.test.tsx` | 10 | 10 | 0 |
| `features/auth/registration.test.tsx` | 11 | 11 | 0 |
| `features/social/social.test.tsx` | 9 | 9 | 0 |
| `features/notifications/notifications.test.tsx` | 7 | 7 | 0 |
| `features/social/panels.test.tsx` | 6 | 6 | 0 |
| `api/client.test.ts` | 10 | 10 | 0 |
| `api/serverStatus.test.tsx` | 12 | 12 | 0 |
| `features/crafts/components/map/MapView.test.tsx` | 3 | 3 | 0 |
| `features/crafts/helpers.test.ts` | 14 | 14 | 0 |
| `features/crafts/components/map/world.test.tsx` | 4 | 4 | 0 |
| `features/crafts/components/map/markerCluster.test.ts` | 2 | 2 | 0 |
| `features/crafts/form/useDraft.test.ts` | 3 | 3 | 0 |
| `lib/errors.test.tsx` | 9 | 9 | 0 |
| `features/crafts/colors.test.ts` | 30 | 30 | 0 |
| `app/app.test.tsx` | 3 | 3 | 0 |
| **Total** | **296** | **296** | **0** |

### 3.3 End-to-end

12 journeys in a real browser against the production build in Docker, all passed in 1.3 minutes.

| # | Profile | File | Journey | Time | Result |
|---|---|---|---|---|---|
| 1 | desktop | `item-reports.spec.ts` | a tool a user added is reported and an admin merges it into the seeded one | 8.8s | Passed |
| 2 | desktop | `map-search.spec.ts` | a search shows every found craft on the map, even far apart | 3.5s | Passed |
| 3 | desktop | `map-search.spec.ts` | a craft made in several places has a pin in each | 3.4s | Passed |
| 4 | desktop | `moderation.spec.ts` | a reported craft is hidden by an admin and the reporter is notified | 11.8s | Passed |
| 5 | desktop | `practice-status.spec.ts` | the author's practice status is reported and an admin corrects it | 10.0s | Passed |
| 6 | desktop | `publish.spec.ts` | a new user registers, is signed in, and publishes a craft | 8.8s | Passed |
| 7 | desktop | `smoke.spec.ts` | the production build serves the map with security headers and no console errors | 1.2s | Passed |
| 8 | desktop | `smoke.spec.ts` | deep links load directly thanks to the index.html fallback | 310ms | Passed |
| 9 | desktop | `smoke.spec.ts` | unknown pages show the not found page | 253ms | Passed |
| 10 | desktop | `stories.spec.ts` | a user shares a story, readers open it, and the craft's author is notified | 8.8s | Passed |
| 11 | desktop | `stories.spec.ts` | a reported story is hidden by an admin and the reporter is notified | 12.3s | Passed |
| 12 | mobile | `responsive.spec.ts` | on mobile the filters open in a drawer and the map fills the screen | 1.4s | Passed |

## 4. Test cases

Automated tests run every test case, so each CI run checks all of them again. The last column but one names the tests: names starting with `test_` are backend files in [`backend/tests/`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/backend/tests); the others are frontend test files and end-to-end specs in [`frontend/`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/frontend). Where a name appears twice, the first is the frontend test and the second the end-to-end spec.

The table from each requirement to its test cases is in [SRS: Traceability](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/SRS#113-from-the-functional-requirements-to-the-test-cases).

| ID | Requirement | Test case | Steps | Expected result | Tests | Result |
|---|---|---|---|---|---|---|
| **TC-01** | FR-01 | Guest browses the map and the list | Open the map and the craft list without logging in. | Pins and craft cards appear; no login is asked for. | `test_browsing`; `browsing`; `smoke` | Passed |
| **TC-02** | FR-02 | Register and verify an account | Register with an email and a strong password, then open the verification link. | The account is created, verified, and signed in; weak passwords are rejected. | `test_registration`; `registration`; `publish` | Passed |
| **TC-03** | FR-02, NFR-09 | Log in, refresh, and log out | Log in, let the access token expire, call the API, then log out. | The token is refreshed once; after logout the refresh token is rejected. | `test_auth`; `client`; `auth` | Passed |
| **TC-04** | FR-02 | Reset a forgotten password | Request a reset, open the link, choose a new password. | The new password works; the link cannot be reused; other sessions end. | `test_auth`; `auth` | Passed |
| **TC-05** | FR-04, FR-10 | Publish a craft without approval | As a verified user, fill in the required fields and publish. | The craft is published at once and appears on the map. | `test_crafts`; `form`; `publish` | Passed |
| **TC-06** | FR-10 | Unverified users cannot publish | Try to publish with an account whose email is not verified. | The form asks to verify the email; the API returns 403. | `test_crafts`; `form` | Passed |
| **TC-07** | FR-09, FR-25 | Pick from the lists and add to them | Choose a category and craft type; add a missing tool with a description. | Types follow the category; the new tool is added for everyone and chosen. | `test_lookups`; `form` | Passed |
| **TC-08** | FR-25 | Lists show descriptions | Open the Category list and type in Other tools. | Each option shows its description, also in suggestions and tooltips. | `test_lookups`; `form`; `detail` | Passed |
| **TC-09** | FR-09 | A new category gets an icon | Add a category and pick the fish icon. | The category is saved with the icon; unknown icons are rejected. | `test_lookups`; `form` | Passed |
| **TC-10** | FR-27 | Pin a place by address or on the map | Type an address and press Pin address; then click the map. | Coordinates come from the address; clicking fills in the address. | `test_geocoding`; `form`; `publish` | Passed |
| **TC-11** | FR-04, FR-08 | A craft in several places | Add two places and mark the second as the origin. | Both places are saved; the origin is the main place; each has a map pin. | `test_places`; `form`; `detail`; `map-search` | Passed |
| **TC-12** | FR-05 | Description and story | Write a description and an optional story. | The craft page shows both, the story in its own section. | `test_story`; `form`; `detail` | Passed |
| **TC-13** | FR-07 | Dimensions with units | Add height in inches and weight in pounds. | Units follow the measure; a unit of another kind is rejected. | `test_crafts`; `form`; `helpers` | Passed |
| **TC-14** | FR-07 | Colors in any notation | Add rgb(30, 64, 175) and turquoise; add the same color twice. | Colors are stored as hex; duplicates are flagged. | `test_colors`; `form`; `colors` | Passed |
| **TC-15** | FR-24 | Craft date with eras | Enter about 500 BC; try a year in the future. | The page shows c. 500 BC; future years and year 0 are rejected. | `test_craft_date`; `form`; `detail` | Passed |
| **TC-16** | FR-06 | Photos, videos, and documents | Upload a photo with alt text, add a video link and a PDF. | Media are saved in order; a photo without alt text is refused. | `test_media`; `form`; `detail` | Passed |
| **TC-17** | FR-28 | Edit and delete own craft | Edit the name and delete the craft as the author; try as another user. | Changes are saved; other users get 403; deleted crafts disappear. | `test_crafts`; `form`; `detail` | Passed |
| **TC-18** | FR-22 | Filter by category, type, culture, country | Pick filters on the map and the list. | Results and counts follow the filters; the URL keeps them. | `test_browsing`; `browsing` | Passed |
| **TC-19** | FR-21 | Search by words and patterns | Search tile, kilim mexico, and floral. | Words match their start; every word must match; patterns are searched. | `test_browsing`; `browsing`; `map-search` | Passed |
| **TC-20** | FR-22 | Filter by main color | Choose Red in the color filter. | Crafts with reddish colors are found; counts per color are shown. | `test_colors`; `browsing` | Passed |
| **TC-21** | FR-23 | Search near a place | Type Kadıköy in the place box. | The map moves to the area; only crafts with a place there are shown. | `test_area_filter`; `test_geocoding`; `browsing` | Passed |
| **TC-22** | FR-11 | Report a craft | Report another user's craft with a reason. | The report is saved; the same user cannot report it twice while open. | `test_reports`; `moderation`; `moderation` | Passed |
| **TC-23** | FR-12, FR-15 | Admin reviews a report | As admin, hide the reported craft with a reason. | The craft is hidden; the reporter is notified; history is recorded. | `test_review`; `moderation`; `moderation` | Passed |
| **TC-24** | FR-11, FR-12 | Report and merge a list item | Report a user-added tool; the admin merges it into a seeded one. | Crafts move to the seeded tool; the duplicate is removed. | `test_item_reports`; `moderation`; `item-reports` | Passed |
| **TC-25** | FR-13, FR-14 | Favorite and follow | Favorite a craft and follow its author. | Counts update at once and roll back if the request fails. | `test_social`; `social`; `panels` | Passed |
| **TC-26** | FR-15 | Notifications | Follow an author who publishes; open the notifications. | A notification appears; opening the page marks it read. | `test_notifications`; `notifications` | Passed |
| **TC-27** | FR-16 to FR-19 | Profiles and privacy | Edit the profile, hide the email, open the public profile. | The public profile shows only what the privacy settings allow. | `test_profiles`; `profiles` | Passed |
| **TC-28** | NFR-05 | Accessibility of main pages | Run axe on the map, list, craft page, forms, and admin pages. | No violations; every control has a name; the map has a list view. | `browsing`; `detail`; `form`; `moderation`; `auth` | Passed |
| **TC-29** | NFR-03 | Mobile layout | Open the map on a Pixel 7 screen. | Filters open in a drawer and the map fills the screen. | `responsive` | Passed |
| **TC-30** | NFR-09 | Headers, permissions, rate limits | Load the production build; call admin endpoints as a user; log in repeatedly. | Security headers are set; users get 403; logins are rate limited. | `test_core`; `test_auth`; `test_review`; `smoke` | Passed |
| **TC-31** | FR-26, FR-15 | Share a story about a craft | As a user who did not publish the craft, share a story; open it as a reader. | The story is listed with its writer; the craft's author is notified; a second story is refused. | `test_craft_stories`; `stories`; `stories` | Passed |
| **TC-32** | FR-11, FR-12 | Report and hide a story | Report another user's story; as admin, hide it with a reason. | The story is hidden; the other open reports close; the reporter is notified. | `test_story_reports`; `storyReports`; `stories` | Passed |
| **TC-33** | API docs | Documented API examples work | Send every request example in the API documentation to the API. | Each response has the documented shape; error examples match exactly; docs/openapi.yaml is current. | `test_api_examples` | Passed |
| **TC-34** | NFR-11 | Every request is logged | Call the API with a password, an upload, and a long body. | Each request is one log line with its time; secrets are masked; uploads show name and size. | `test_request_logging` | Passed |
| **TC-35** | NFR-02 | List, map, and detail stay fast | Load the list, map pins, a craft, and its stories with many records. | The number of database queries stays the same however many records there are. | `test_browsing`; `test_crafts`; `test_craft_stories` | Passed |
| **TC-36** | FR-30 | The author sets the practice status | Publish a craft marked as living with a source; edit it to endangered. | The page shows the status and its source; each change is recorded; favoriters are notified. | `test_practice_status`; `practiceStatus` | Passed |
| **TC-37** | FR-30, FR-15 | A user reports the status and an admin accepts it | Report another user's craft as endangered with a source; as admin, accept it. | The craft's status and source change; the reporter and the favoriters are notified; a second open report is refused. | `test_practice_status`; `practiceStatus`; `practice-status` | Passed |
| **TC-38** | FR-22, FR-30 | Filter by practice status | Choose Endangered in the filters. | Only endangered crafts are listed; each status shows its count; cards show the badge. | `test_practice_status`; `practiceStatus` | Passed |
| **TC-39** | FR-21 | Search in other languages | Search halı, hali, and carpet; then choose Search only. | Carpets and kilims are found; Also matching names the items; the exact search finds only the words. | `test_multilingual_search`; `browsing` | Passed |
| **TC-40** | FR-25 | Link a new item to Wikidata | Add a material and pick its Wikidata item; add one while Wikidata is down. | Its English and Turkish names are stored and searchable; without Wikidata it is added unlinked. | `test_multilingual_search`; `test_lookups`; `form` | Passed |
| **TC-41** | FR-07 | Parts of a craft | Add a blade and a handle, each with materials, tools, colors, and dimensions. | Parts are saved and shown; search looks in parts and their materials. | `test_parts`; `form`; `detail` | Passed |
| **TC-42** | NFR-10 | Uploads survive a redeploy | Upload a photo with database storage; read it back by its URL. | The file is served from the database with a long cache time; deleting it removes the row. | `test_stored_files` | Passed |
| **TC-43** | NFR-02 | Server wake notice | Let the API answer slowly, with 502, or not at all; then answer. | The notice appears and polls the health check; error toasts wait; failed pages load again when it is up. | `serverStatus` | Passed |

## 5. User tests

### 5.1 Plan

- **Goal:** check that people can complete the core journeys on the live site without help, and collect their impressions.
- **Participants:** three people.
- **Method:** each participant used the live site on their own device, on their own, and reported back afterwards. Sessions were not recorded or timed.
- **Success:** a task counts as completed when the participant finished it without help.

### 5.2 Tasks and results

| Task | What the participant does | Requirements | Completed without help | Result |
|---|---|---|---|---|
| **T1 Find and open a craft** | Explore the map and open a craft's page. | FR-01, FR-03, NFR-01 | 3 of 3 | Passed |
| **T2 Search and filter** | Search for a craft and narrow the results with filters such as category, country, or color. | FR-21, FR-22 | 3 of 3 | Passed |
| **T3 Register and publish** | Create an account and publish a craft with photos and places. | FR-02, FR-04, FR-06, FR-10 | 3 of 3 | Passed |
| **T4 Social and reporting** | Favorite a craft, follow a contributor, share a story, or report content. | FR-11, FR-13, FR-14, FR-26 | 3 of 3 | Passed |

### 5.3 What we learned

- **Liked:** search and filters found what they were looking for, and the craft pages were informative.
- **Problem:** the first visit was slow. The free host sleeps after 15 minutes without visitors and takes about a minute to wake up. Once it is awake, the map pins load in about 0.15 seconds. NFR-02 excludes this first request, and the site now shows a notice while the server wakes up.

### 5.4 Limits and next steps

With three participants and self-reported results, these tests show that the core journeys can be completed, but they do not measure time or reveal small usability problems. The next round should:

- time first-time users on T1, to verify the 30-second target of NFR-01
- watch the participants while they work
- include more people from the target users: students, educators, and researchers

## 6. Defects

18 defects were found during implementation and testing. All are fixed and none are open.

| Severity | Found | Fixed | Open |
|---|---|---|---|
| High | 3 | 3 | 0 |
| Medium | 5 | 5 | 0 |
| Low | 10 | 10 | 0 |
| **Total** | **18** | **18** | **0** |

| ID | Issue | Severity | Defect | Resolution | Status |
|---|---|---|---|---|---|
| **D-01** | [#106](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/106) | High | After a search, crafts that were far apart had no pins on the map. | Clustering walked its clusters at a fractional zoom and skipped unclustered markers; the zoom is now rounded down. | Fixed (PR [#113](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/113)) |
| **D-02** | [#107](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/107) | Medium | Searching tile also found textiles; filter lists offered values with no results. | Search matches the start of words; filters come from facets of the current results. | Fixed (PR [#114](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/114)) |
| **D-03** | [#103](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/103) | Medium | End-to-end runs left users and crafts in the local database. | A global setup and teardown remove all data a run creates. | Fixed |
| **D-04** | [#111](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/111) | High | Editing a craft's places with a partial update returned a server error. | Nested defaults are filled in during validation. Found by a new test before merge. | Fixed (PR [#118](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/118)) |
| **D-05** | [#111](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/111) | Medium | The craft place serializer replaced the address lookup serializer in the API schema. | Renamed to CraftPlaceSerializer. | Fixed (PR [#118](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/118)) |
| **D-06** | [#111](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/111) | Low | A full end-to-end run hit the login rate limit. | API helpers log each user in once per test file. | Fixed (PR [#118](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/118)) |
| **D-07** | [#110](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/110) | Medium | Tooltips could not be closed with Escape while hovering (WCAG 1.4.13). | Escape is handled for the whole page. | Fixed (PR [#117](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/117)) |
| **D-08** | [#121](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/121) | Medium | In the redesigned form, a place's address field was squeezed to one word per line. | The floated legend is cleared. Found in visual checks. | Fixed (PR [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/123)) |
| **D-09** | [#121](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/121) | Low | Chip checkboxes could not be clicked by automation, only by people. | The input covers the chip, invisible but clickable. | Fixed (PR [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/123)) |
| **D-10** | [#121](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/121) | Low | The main photo on the craft page was cropped. | Photos are shown whole over a blurred backdrop. | Fixed (PR [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/123)) |
| **D-11** | [#108](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/108) | Low | A migration test failed after a new column: pending trigger events. | Deferred constraint checks run before each schema change in the test. | Fixed (PR [#115](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/115)) |
| **D-12** | PR [#151](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/151) | Low | The local Docker stack signed tokens with a 29-byte key, below the 32 bytes HS256 needs. Found in the verbose end-to-end output. | A longer key in docker-compose.yml; deployed keys are generated by the host. | Fixed (PR [#151](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/151)) |
| **D-13** | PR [#155](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/155) | Low | A story's footer was a paragraph that held the report dialog, so headings and paragraphs sat inside a p (invalid HTML). Found in the verbose frontend output. | The footer is a div; a test checks that the dialog is not inside a paragraph. | Fixed (PR [#155](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/155)) |
| **D-14** | PR [#155](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/155) | Low (tests) | A form test ended before the app opened the new craft, so its request reached the next test; the map stand-in gave the pins of one craft the same key. Found in the verbose frontend output. | The test waits for the craft page; the stand-in keys pins by place. | Fixed (PR [#155](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/155)) |
| **D-15** | PR [#149](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/149) | Low (docs) | The backend design document listed address search as for registered users only; it is public. | Corrected; the API test of guests confirms it. | Fixed (PR [#149](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/149)) |
| **D-16** | PR [#148](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/148) | Low (docs) | SRS v1.0 FR-12 said every reporter is notified; reviews of list-item reports send no notification. | FR-12 corrected to crafts and stories. | Fixed (PR [#148](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/148)) |
| **D-17** | PR [#195](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/195) | High (CI) | CI piped test output to tee without pipefail, so a failing test left its check green. Found when the end-to-end report on main showed a failure. | The jobs run with shell: bash, which adds pipefail. | Fixed (PR [#195](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/195)) |
| **D-18** | PR [#195](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/195) | Low (tests) | The practice status end-to-end test looked up the Note field by a label that also matched the radio whose hint says Use the note. | The test matches the label exactly. | Fixed (PR [#195](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/195)) |

## 7. Running the tests and reading the output

| Suite | Command | Needs |
|---|---|---|
| Backend | `pytest` in `backend/`; with coverage: `coverage run -m pytest`, then `coverage report` | PostgreSQL through `DATABASE_URL` |
| Frontend | `npm test` in `frontend/`; verbose with coverage: `npm run test:coverage` | Node.js 24 |
| End-to-end | `npm run test:e2e` in `frontend/` | `docker compose up -d --build` first |

The complete output of the tested run is in the repository, in [`docs/test-results/`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs/test-results). Every CI run also keeps the same reports as downloadable files for 90 days; see [[CI-CD Pipeline]].

| File | Contents | Command in CI |
|---|---|---|
| [`backend-pytest.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/backend-pytest.txt) | Every backend test by name with its result, the 10 slowest steps, and the summary | `coverage run -m pytest -o addopts="" -v --durations=10` |
| [`backend-coverage.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/backend-coverage.txt) | Statement coverage of every backend file, with the missed lines | `coverage report` |
| [`frontend-vitest.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/frontend-vitest.txt) | Every frontend test by file and name with its time, and the coverage of every file | `npm run test:coverage` |
| [`e2e-playwright.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/e2e-playwright.txt) | Every end-to-end journey with its browser profile and time | `npx playwright test` |

---

Submitted copy: [Test Plan and Results v3.0 (PDF)](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v3.0.pdf)
