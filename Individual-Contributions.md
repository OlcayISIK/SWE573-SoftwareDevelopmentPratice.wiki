# Individual Contributions

In the format of the Milestone 2 specification; the same section is in the report [reports/m2_ISIK.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/reports/m2_ISIK.md).

### Olcay Işık

**Member:** Olcay Işık ([OlcayISIK](https://github.com/OlcayISIK)). This is an individual project; all 79 issues are assigned to me, and all 70 merged pull requests are mine.

**Responsibilities:** everything: requirements elicitation and specification, design, backend, frontend, testing, deployment, documentation, and project management.

**Main contributions:**

- Requirements: the elicitation (issues [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4) to [#7](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/7)), the SRS draft and v1.0 with its changelog ([#8](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/8), PR [#147](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/147)), use cases and user stories ([#9](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/9)).
- Design: backend and frontend architecture ([#10](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/10), PRs [#32](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/32), [#33](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/33), [#148](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/148)).
- Backend (Django REST API): accounts with JWT and email verification, crafts with places, colors, dates, media, and shared lists, search with filter counts, address lookup, reports and admin review, favorites, follows, notifications, stories, request logging (PRs [#45](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/45) to [#58](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/58), [#92](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/92) to [#95](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/95), [#142](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/142), [#144](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/144)).
- Frontend (React): token refresh, the clustered map with a list view, filters, craft pages, the structured craft form, admin queues, notifications, stories, and the redesign (PRs [#70](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/70) to [#84](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/84), [#96](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/96), [#97](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/97), [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/123), [#143](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/143)).
- Testing and operations: the three test suites, verbose CI reports, the CI/CD pipeline with deployment to Render, Docker, and the user tests (PRs [#81](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/81), [#132](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/132), [#150](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/150), [#151](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/151), [#155](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/155)).
- Documentation: the wiki, the API examples, the installation instructions, the user and technical documentation ([#16](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/16), PRs [#156](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/156), [#157](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/157)).

**API contributions:** `GET /api/v1/crafts/`, the craft search with filters, which I developed (back-end) and use (front-end). It combines a word-start text search over the craft's fields, tools, materials, and places with filters by category, craft type, culture, country, main color, and area; it returns only crafts the viewer may see, in pages.

Example call:

```
GET https://indigenous-crafts-api.onrender.com/api/v1/crafts/?search=kilim&country=Türkiye&pageSize=1
```

Response (from the deployment; nested category, craft type, and culture shortened to id and name):

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 36,
        "name": "Denizli Kilimi",
        "category": { "id": 2, "name": "Textiles" },
        "craft_type": { "id": 7, "name": "Kilim" },
        "culture": { "id": 25, "name": "Turkish" },
        "city": "Denizli",
        "country": "Türkiye",
        "latitude": 37.826949,
        "longitude": 29.238424,
        "cover_photo": null,
        "status": "published",
        "author": { "id": 7, "display_name": "Olcay" },
        "created_at": "2026-10-27T16:44:25.898917Z"
      }
    ],
    "total": 3,
    "page": 1,
    "pageSize": 1,
    "totalPages": 3
  },
  "message": "OK"
}
```

Context: the Crafts list page and the map's list view call it from the filter bar, which keeps the filters in the page address ([useCraftFilters.ts](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/frontend/src/features/crafts/hooks/useCraftFilters.ts), [api.ts](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/frontend/src/features/crafts/api.ts)). On the server, the view validates the filters and [selectors.py](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/backend/crafts/selectors.py) builds the query (`browse_crafts`, `_apply_filters`, `_matches`). It was built in PRs [#51](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/51) and [#114](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/114), and later extended with main colors ([#129](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/129)) and areas ([#131](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/131)).

**Code-related significant issues:**

| Issue | Pull request | Commits | Contribution |
|---|---|---|---|
| [#38 Craft entries](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/38) | [#50](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/50) | [5c96310](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/5c96310), merge [f3a4b00](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/f3a4b00) | The core data model and publishing without approval |
| [#39 Craft browsing, filters, and map pins](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/39) | [#51](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/51) | [a8e748c](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/a8e748c), merge [fd5766a](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/fd5766a) | The crafts list, filters, and lightweight map pins |
| [#60 API client and token refresh](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/60) | [#71](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/71) | [e784705](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/e784705), merge [3299cb6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/3299cb6) | Single-flight token refresh, so parallel requests never log the user out |
| [#62 Map and craft browsing](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/62) | [#74](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/74) | [dde9667](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/dde9667), merge [f90cd50](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/f90cd50) | The clustered world map and its accessible list view |
| [#87 Structured craft fields](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/87) | [#93](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/93) | [7ea2dd4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/7ea2dd4), merge [497346a](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/497346a) | Shared lists instead of free text, with a tested data migration |
| [#88 Address lookup](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/88) | [#94](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/94) | [7f2a91c](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/7f2a91c), merge [d6ada2c](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/d6ada2c) | Server-side, rate-limited, cached use of OpenStreetMap Nominatim |
| [#107 Search and filters](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/107) | [#114](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/114) | [4ad44e7](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/4ad44e7), merge [8c1bba9](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/8c1bba9) | Word-start search and filter lists with counts |
| [#111 Crafts in several places](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/111) | [#118](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/118) | [11c8661](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/11c8661), merge [a7fddf6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/a7fddf6) | One pin per place, with an optional origin |
| [#121 Redesign the interface](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/121) | [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/123) | [f88d9ca](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/f88d9ca), merge [1e8c703](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/1e8c703) | The visual design, with WCAG AA contrast and reduced motion |
| [#133 Log every API request](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/133) | [#134](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/134) | [dca91f7](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/dca91f7), merge [a450dfa](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/a450dfa) | Structured, masked request logs for the deployed system |
| [#139](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/139) to [#141 Stories](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/141) | [#142](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/142) to [#144](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/144) | [af55fa0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/af55fa0), [9813813](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/9813813), [71053b1](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/commit/71053b1) | Community stories with their own moderation |

**Non-code-related significant issues:**

| Issue | Explanation |
|---|---|
| [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4), [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5), [#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6) Elicitation | Interviews, a questionnaire, and a document analysis of UNESCO's and the V&A's records; the findings are on the wiki page Requirements Elicitation |
| [#7 Project proposal](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/7) | Problem, users, and scope |
| [#8 Requirements specification](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/8) | SRS draft with MoSCoW priorities and traceability, then v1.0 with a changelog |
| [#9 Use cases and user stories](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/9) | Use cases and user stories with acceptance criteria |
| [#10 System architecture](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/10) | Backend and frontend architecture, updated to the code at release |
| [#13](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/13), [#14](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/14) Testing | The test plan, the results with verbose output, and the user tests |
| [#16 Documentation](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/16) | User and technical documentation, installation instructions tested from a fresh clone |
| [#17 Report](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | This report, the milestone review, and AI_USAGE.md |

**Pull requests:** I created and merged all 70 pull requests; each feature pull request closes its task issue, and the release documents reference their deliverable issue. As the only member I had no other reviewer, and GitHub does not let an author approve their own pull request; every pull request was reviewed by me before merging and had to pass the backend, frontend, and end-to-end checks that protect the main branch, which also requires a branch to be up to date with main before it merges. There were no merge conflicts to resolve: the history has no conflict-resolution commits. Dependabot opened 9 dependency pull requests; none were merged yet.

**Additional information:** I ran the user tests (three participants on the live site), wrote the wiki (15 pages), and set up the issue template with SLA labels and the workflows that check them. The full figures are on the wiki page [Individual Contributions](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/Individual-Contributions).

## Contributions in numbers

| Measure | Count |
|---|---|
| Issues created and assigned | 79, of which 76 closed |
| Pull requests created and merged | 70 |
| Commits | 205, plus 67 merge commits |
| Lines added | 16,808 in the backend, 18,580 in the frontend, 316 in the CI and issue workflows (without lock files, generated API types, and binary files) |
| Code now in the repository | 11,457 lines of Python in 113 backend files (without migrations); 15,657 lines of TypeScript and CSS in 153 frontend files; 597 lines of end-to-end tests; 28 migrations |
| Automated tests written | 725: 462 backend, 252 frontend, 11 end-to-end |
| User tests organised | 1 round, 3 participants, 4 tasks |
| Wiki | 15 pages |
| Project documents | Proposal, SRS (draft and v1.0), use cases and user stories, backend and frontend architecture, test plan and results, user and technical documentation, milestone review, final report |
