# Individual Contributions

Indigenous Crafts is an individual project: one member did all of the work, from requirements elicitation to deployment. The numbers below come from the repository, its issues and pull requests, and the wiki, as of 23 November 2026.

## Member

| | |
|---|---|
| **Name** | Olcay Işık |
| **GitHub** | [OlcayISIK](https://github.com/OlcayISIK) |
| **Role** | Sole developer: requirements, design, backend, frontend, testing, deployment, documentation, and project management |
| **Assigned issues** | All 79 issues in the repository |

Commits appear under three names, all of them this account: "Olcay ISIK" for commits made locally, "Olcay Işık" for pull requests merged on GitHub, and "Ærebos" on the initial commit and on some wiki edits, which uses the same GitHub address.

## Contributions in numbers

| Measure | Count |
|---|---|
| Issues created and assigned | 79, of which 76 closed |
| Pull requests created and merged | 67 |
| Commits | 205, plus 67 merge commits |
| Lines added | 16,808 in the backend, 18,580 in the frontend, 316 in the CI and issue workflows (without lock files, generated API types, and binary files) |
| Code now in the repository | 11,457 lines of Python in 113 backend files (without migrations); 15,657 lines of TypeScript and CSS in 153 frontend files; 597 lines of end-to-end tests; 28 migrations |
| Automated tests written | 725: 462 backend, 252 frontend, 11 end-to-end |
| User tests organised | 1 round, 3 participants, 4 tasks |
| Wiki | 14 pages |
| Project documents | Proposal, SRS (draft and v1.0), use cases and user stories, backend and frontend architecture, test plan and results, user and technical documentation, milestone review, final report |

## Contributions by area

| Area | Work | Evidence |
|---|---|---|
| Requirements | Interviews, questionnaire, and document analysis; the proposal; the SRS draft with MoSCoW priorities and traceability; use cases and user stories; SRS v1.0 with a changelog against Milestone 1 | Issues [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4) to [#9](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/9), [#19](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/19) to [#27](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/27); PR [#147](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/147) |
| Design | Backend and frontend architecture: modular monolith with enforced module boundaries, feature-based single-page application; updated to match the code at release | Issues [#10](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/10), [#28](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/28), [#29](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/29); PRs [#32](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/32), [#33](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/33), [#148](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/148) |
| Backend | Django REST API: accounts with JWT and email verification, profiles and privacy, crafts with places, colors, dates, media, and shared lists, search and filter counts, address lookup, reports and admin review, favorites, follows, notifications, stories, request logging | 37 backend issues; PRs [#45](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/45) to [#58](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/58), [#92](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/92) to [#95](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/95), [#142](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/142), [#144](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/144) |
| Frontend | React application: token refresh, map with clustering and list view, filters, craft pages, the structured craft form with drafts, admin queues, notifications, stories, and the redesign | 33 frontend issues; PRs [#70](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/70) to [#84](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/84), [#96](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/96), [#97](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/97), [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/123), [#143](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/143) |
| Testing | Backend, frontend, and end-to-end suites; documented API examples tested against the API; verbose reports with coverage in CI; the test plan and results; the user tests | Issues [#13](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/13), [#14](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/14), [#69](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/69), [#103](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/103); PRs [#81](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/81), [#150](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/150), [#151](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/151), [#155](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/155) |
| Deployment and operations | Docker images and Docker Compose; the CI/CD pipeline that deploys only a passing main; Render setup; request logs in Better Stack; the protected main branch | Issues [#15](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/15), [#57](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/57), [#133](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/133); PRs [#58](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/58), [#132](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/132), [#134](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/134) |
| Documentation | The wiki; API documentation with examples; installation instructions tested from a fresh clone; user and technical documentation; requirement status | Issue [#16](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/16); PRs [#150](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/150), [#156](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/156), [#157](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/157); [[Installation]], [[Requirement Status]] |
| Project management | Six milestones, an issue template with acceptance criteria and estimates, SLA labels with workflows that check them, the project board (79 items), and the milestone review | Issue template and SLA workflows (26 September); [[Development Workflow]]; [[Milestone Review]] |

## Significant code-related issues

| Issue | Pull request | Why it matters |
|---|---|---|
| [#38 Craft entries](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/38) | [#50](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/50) | The core data model and publishing without approval |
| [#60 API client and token refresh](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/60) | [#71](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/71) | Single-flight token refresh, so parallel requests never log the user out |
| [#62 Map and craft browsing](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/62) | [#74](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/74) | The clustered world map and its accessible list view |
| [#87 Structured craft fields](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/87) | [#93](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/93) | Shared lists instead of free text, with a tested data migration |
| [#88 Address lookup](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/88) | [#94](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/94) | Server-side, rate-limited, cached use of OpenStreetMap Nominatim |
| [#107 Search and facets](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/107) | [#114](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/114) | Word-start search and filter lists with counts |
| [#111 Crafts in several places](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/111) | [#118](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/118) | One pin per place, with an optional origin |
| [#121 Redesign the interface](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/121) | [#123](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/123) | The visual design, with WCAG AA contrast and reduced motion |
| [#139](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/139) to [#141 Stories](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/141) | [#142](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/142) to [#144](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/144) | Community stories with their own moderation |
| [#133 Log every API request](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/133) | [#134](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/134) | Structured, masked request logs for the deployed system |

## Significant management-related issues

| Issue | Contribution |
|---|---|
| [#7 Project proposal](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/7) | Problem, users, and scope |
| [#8 Requirements specification](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/8) | SRS draft, then v1.0 with a changelog |
| [#12 Implementation](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/12) | Parent of the implementation tasks, each with acceptance criteria and an estimate |
| [#15 Deployment and release](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/15) | Render deployment and the pipeline that gates it |
| [#17 Final project report](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | The report, and the milestone review |

## Pull requests

All 67 pull requests were created and merged by Olcay Işık. Each closes its task issue. As the only member, there were no other reviewers: every pull request was reviewed by its author and had to pass the backend, frontend, and end-to-end checks that protect the main branch. Dependabot opened 9 dependency pull requests; none were merged yet.

## AI assistance

AI assistance was used in this project. Its use is documented in AI_USAGE.md, with a summary in the report.
