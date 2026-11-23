# Milestone Review

Review of the milestone that delivers the working, deployed release of Indigenous Crafts, against Milestone 1 (requirements and design: SRS draft v0.1 of 4 October 2026, use cases, and architecture). Period: 4 October to 23 November 2026. Written 23 November 2026.

## 1. Summary

The MVP is built, tested, documented, and deployed. Anyone can explore crafts on a world map, search and filter them, and read their pages; registered users publish crafts, share stories, favorite, follow, and report content; admins review reports. Every change went through a pull request whose tests had to pass, and only a passing main branch was deployed.

| Measure | At Milestone 1 | Now |
|---|---|---|
| Functional requirements | 20 (draft) | 32: 27 completed, 1 partial, 4 not started (deferred or Won't) |
| Non-functional requirements | 8 (draft) | 12: 11 completed, 1 partial |
| Merged pull requests | 0 | 65 |
| Commits on main | 4 | 268 |
| Issues | 27 | 79, of which 76 closed |
| Automated tests | 0 | 725, all passing (462 backend, 252 frontend, 11 end-to-end) |
| Coverage | | 96.5% backend statements, 93.7% frontend lines |
| Deployment | None | Live at https://indigenous-crafts-swe.onrender.com, API at https://indigenous-crafts-api.onrender.com/api/docs/ |

## 2. Deliverables of this milestone

| Deliverable | Status | Where |
|---|---|---|
| Working, deployed, dockerized MVP | Done | Live site; `docker compose up --build`; [[Deployment and Operations]] |
| Updated SRS with a changelog against Milestone 1 | Done | [SRS v1.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_SRS_v1.0.pdf), section 1 |
| Design documents consistent with the code | Done | [Backend](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Backend_Architecture_v1.0.pdf) and [frontend](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Frontend_Architecture_v1.0.pdf) architecture v1.0 |
| Requirement status table | Done | [[Requirement Status]] |
| API documentation with examples | Done | Swagger UI at `/api/docs/`, examples for 8 endpoints; [docs/openapi.yaml](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/openapi.yaml) |
| Test plan and results, unit and user tests, verbose output | Done | [Test Plan and Results v2.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v2.0.pdf); [docs/test-results/](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs/test-results) |
| Installation instructions with Docker and system requirements | Done | [[Installation]]; [User and Technical Documentation v2.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_User_and_Technical_Documentation_v2.0.pdf) |
| Milestone review | Done | This page |
| Individual contributions | Done | [[Individual Contributions]] |
| Short video demo | To do | Planned in section 9 |
| AI_USAGE.md | Done | [AI_USAGE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/AI_USAGE.md); its summary goes into the final report |

## 3. What was built, and when

| Dates | Work | Pull requests |
|---|---|---|
| 6 Oct | Architecture documents; backend: setup, registration, login, profiles, crafts, browsing, media, reports, review, favorites, follows, notifications | #32 to #58 |
| 7 Oct | Frontend for every backend feature, end-to-end tests; then structured crafts: shared lists with seed data, address lookup, reports on list items, colors | #70 to #99 |
| 13 to 16 Oct | 35 sample crafts with credited photos; search by word starts with filter counts; description and story; dimensions with units; descriptions for list items; crafts in several places | #101 to #119 |
| 21 to 24 Oct | Category icons, a full redesign, search by features, main color, craft dates, search near a place; the CI/CD pipeline with deployment to Render; request logging | #122 to #134 |
| 2 to 9 Nov | Stories by registered users, shown as an accordion, and reporting and reviewing them | #142 to #144 |
| 23 Nov | Release documents: SRS v1.0, design documents, API examples, verbose test reports, test plan and results, installation, user documentation | #147 to #157 |

## 4. What changed since Milestone 1

**Requirements.** The SRS grew from 20 to 32 functional and from 8 to 12 non-functional requirements; 12 functional and 4 non-functional requirements were modified, and none were removed. The main reasons: the draft data model was too coarse (one region and one free-text description per craft), several elicitation findings had no requirement (search ranked second in the questionnaire), and implementation revealed constraints (free hosting, the OpenStreetMap usage policy, public write endpoints). The details are in the SRS v1.0 changelog.

**Design.** The architecture held: a React single-page application, a Django REST API split into apps with enforced boundaries, and PostgreSQL. What changed is the data model (structured lists, places, colors, dates, stories), and additions the draft did not have: server-side address lookup, request logging, a health check, and documented API examples.

**Plan.** The GitHub milestones were followed in order. All 55 implementation issues were closed by 9 November, before the Implementation due date (20 November). Work that came from using the running system (stories, places, the redesign, four new ways to search) was added as new task issues with their own estimates, so scope changes stayed visible.

## 5. Quality

- **Tests:** 725 automated tests pass on every pull request, up from 628 in October. Coverage is 96.5% of backend statements and 93.7% of frontend lines, above the 90% and 85% targets.
- **Defects:** 16 defects were found and fixed, each with a regression test where it was in code; none are open. The verbose test output added in this milestone revealed three of them, including invalid HTML around the story report dialog.
- **User tests:** three participants used the live site on their own; all completed the four tasks (find a craft, search and filter, register and publish, social features and reporting). They liked search, filters, and the craft pages, and found the first visit slow, which is the free host waking up.
- **Open:** NFR-01 (a first-time user finds a craft within 30 seconds) is partial because the user tests were not timed, and FR-02 is partial because the deployment has no email service, so it verifies new accounts automatically.

## 6. Process and tools

| Practice or tool | How it worked |
|---|---|
| GitHub issues with a template and SLA labels | 79 issues, each with acceptance criteria and an estimate (SLA1 to SLA4: 15, 45, 7, and 1). A workflow comments on issues without an SLA label or closed after their milestone; one issue, the project proposal (#7), was flagged overdue. |
| A branch and a pull request per task | 65 pull requests merged, each closing its task issue, so every change links to a task. |
| Protected main branch | Merges need the backend, frontend, and end-to-end checks to pass. |
| CI/CD on GitHub Actions | Tests, a production build, and deployment through Render deploy hooks, only from a passing main. Of the last 13 runs on main, 12 passed; the failed one (24 October) had a wrong deploy hook, which was fixed. |
| Render with Better Stack | Free hosting for the API, the site, and the database; request logs searchable in Better Stack. |
| Dependabot | Dependency update pull requests; six are open, including two major upgrades (zod 4 and Vitest 4). |
| AI assistance | Claude Code, for code (mixed by area; about 60% of the application code written by me), documents, and reports, always under my direction and checks; documented in [AI_USAGE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/AI_USAGE.md). |

## 7. What went well, and what did not

**Went well**

- Building the backend and frontend feature by feature, with tests in the same pull request, gave a complete first version within two days of Milestone 1 and kept it working while it grew.
- Using the running system with real sample crafts exposed weaknesses that the SRS draft could not show, such as crafts made in several places and searches that were too broad.
- Gating deployment on all tests meant no broken build reached the live site.
- Testing documents against reality found problems: following the installation steps from a fresh clone found three errors, and checking the design documents against the code found stale and wrong statements.

**Did not go well**

- Documentation fell behind the code between October and late November and had to be brought up to date at the end, with errors found only then (for example, which users may look up addresses, and who is notified after a review).
- The user tests were small and unmoderated, and did not measure time, so NFR-01 cannot be confirmed.
- The deployment still lacks email delivery and persistent file storage, so verification emails are not sent and uploads are lost when the backend redeploys.
- Two activities ran late or in bursts: the project proposal was flagged overdue, and most commits landed on a few intense days rather than steadily.

## 8. Lessons learned

- **Documents need tests too.** Each document checked against the system (installation from a fresh clone, design documents against the code, API examples sent to the API) had errors. Where it can be automated, it now is: the API examples and the committed schema are tested on every change.
- **Keep documentation in the same pull request as the change.** It costs little at the time and avoids a large catch-up at the end.
- **Look at verbose output, not only the pass count.** Warnings in a passing run pointed to a real markup bug.
- **Plan user tests before running them.** Decide what to measure (here, time to the first craft) and how to record it.
- **Small, traceable tasks keep scope changes visible.** New ideas became issues with estimates instead of silent additions.

## 9. Risks and plan to the final milestone

| Risk | Impact | Action |
|---|---|---|
| The free database expires after a set period | The live data is lost before the demo | Check the expiry date in Render and upgrade or recreate it before the presentation |
| The free host sleeps after 15 minutes | The first page of a demo takes about a minute | Open the site a few minutes before presenting |
| No email service on the deployment | FR-02 stays partial | Configure an email provider and turn off automatic verification, if time allows |
| Uploads are lost on redeploy | Photos added during the demo can disappear | Avoid redeploying before the demo; persistent storage is future work |
| Dependency updates are waiting | Security fixes are delayed; major upgrades may break code | Merge the minor updates; leave zod 4 and Vitest 4 until after the release |

Remaining work, by the course deadlines:

| Task | Due |
|---|---|
| Timed session with first-time users on finding a craft, to complete NFR-01 | Before the main deliverables |
| Pre-release of the software, tagged on main | One day before the demo, and no later than Monday 30 Nov 2026, 18:00 |
| Main deliverables on Moodle: the report and its links, with the AI usage summary, and the video demo | Monday 30 Nov 2026, 18:00 |
| Demonstration in class on the deployed system (#18) | On the assigned demo day |
| Milestone review, updated with the demo feedback | Saturday 5 Dec 2026, 23:59 |
| Code freeze and final pre-release; close Deployment / Release (#15) after a final check of the live site | Sunday 6 Dec 2026, 23:59 |
| Final report, digital, on Moodle | Friday 11 Dec 2026, 23:59 |
| Final report, bound hard copy, signed and identical to the digital one | Before the final exam: Tuesday 15 Dec 2026, 18:45 at the latest |
