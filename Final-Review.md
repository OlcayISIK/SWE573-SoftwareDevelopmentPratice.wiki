# Final Review

The final review, in the nine parts of the milestone review. **Olcay Işık** · 6 December 2026 · Period reviewed: the MVP pre-release 0.2.0-beta (23 November 2026) to the pre-release v0.9 and the code freeze (6 December 2026). The review of the period before it is on the wiki page [Milestone Review](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/Milestone-Review).

## 1. Project status

**What works.** Everything in the MVP still works, and the core workflow runs end to end on the deployment (https://indigenous-crafts-swe.onrender.com): exploring crafts on a clustered map and in a list, search and filters with counts, craft pages, publishing and editing crafts, community stories, favorites, follows, notifications, and reporting with admin review. Added in this period: whether a craft is still practiced, set by its author with a source and corrected through reports and admin review; crafts made of parts, each with its own materials, tools, colors, and dimensions; search by the English and Turkish names of list items, from Wikidata; the new crafts of followed people in the People you follow panel; the selected pin highlighted on the map; uploads that outlast redeploys; a notice while the free host wakes up; and 48 real sample crafts, among them Turkish and Yörük crafts, each with credited photos. 870 automated tests pass, and only a passing main branch is deployed.

**What does not work.**

- The deployment has no email service: new accounts are verified automatically, and verification and password-reset emails are not sent (FR-02 is not completed).
- Whether a first-time user finds a craft within 30 seconds (NFR-01) has not been measured.
- Not built, as Won't in this release: the AI assistance layer (FR-20) and related crafts (FR-31).

**What changed in this period.** 23 merged pull requests, from [#171](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/171) to [#202](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/202), with 32 commits; the automated tests grew from 725 to 870. The requirements went from SRS v1.0 to [SRS v2.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_SRS_v2.0.pdf): FR-30 moved from Won't to built, and FR-31 was added as Won't. Every document was brought up to date for the pre-release [v0.9](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/releases/tag/v0.9), and every file deliverable is now in [deliverables/](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/deliverables).

## 2. Requirements addressed, with evidence links

Every requirement, with links to its documentation, code, tests, and deployed feature, is on the wiki page [Requirement Status](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/Requirement-Status). Completed means documented, tested, and deployed: 28 of 31 functional and 11 of 12 non-functional requirements. The work of this period:

| Area | Requirements | Evidence |
|---|---|---|
| Practice status: living, endangered, or no longer practiced | FR-30, FR-22, FR-15 | PRs [#184](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/184), [#185](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/185), [#187](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/187); tests `test_practice_status.py`, `practiceStatus.test.tsx`, end-to-end `practice-status.spec.ts` |
| Crafts made of parts, with their own materials, tools, colors, and dimensions | FR-07, FR-21 | PRs [#177](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/177), [#178](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/178), [#191](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/191); tests `test_parts.py` |
| Search by names in other languages, from Wikidata | FR-21, FR-25, NFR-12 | PR [#181](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/181); tests `test_multilingual_search.py` |
| New crafts of followed people | FR-14, FR-15 | PR [#183](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/183) |
| Reporting user-added list items from the craft form | FR-11 | PR [#173](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/173); end-to-end `item-reports.spec.ts` |
| Map: the selected pin highlighted | FR-01 | PR [#171](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/171) |
| Operations: uploads kept in the database, the wake-up notice | NFR-10, NFR-02 | PRs [#189](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/189), [#193](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/193) |
| Sample content: 48 real crafts with credited photos and dates | NFR-04, NFR-12 | PRs [#192](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/192), [#194](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/pull/194); credits in `CREDITS.md` |

## 3. Requirements deferred or dropped, with justification

| Requirement | Decision | Justification |
|---|---|---|
| FR-30 Practice status | Won't in SRS v1.0; built in this period | The interviews and the questionnaire asked whether a craft is still practiced, so it was built ([#165](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/165), [#166](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/166)), first with sourced proposals that admins approved. Review before any status appeared was too slow for authors, who know their crafts best, so the author now sets it with an optional source, other users report a wrong status, admins accept or reject the reports, and every change is kept in a history ([#186](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/186)) |
| FR-31 Related crafts | Won't in this release | Planned in [#167](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/167) and [#168](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/168), then closed as not planned: the work after the MVP went to the practice status, which the interviews and the questionnaire asked for. FR-31 stays in SRS v2.0 as Won't, so the decision is visible |
| FR-20 AI assistance layer | Won't in this release | Optional and not needed for the core workflow; kept in issue [#24](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/24) |
| FR-02 email part | Not completed | Implemented and tested; the deployment has no email provider |
| NFR-01 30-second target | Not completed | The user tests showed the task is completed without help, but did not time it |

The changelog against the MVP is in [SRS v2.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_SRS_v2.0.pdf), section 1.

## 4. Design changes and the reasoning behind them

| Change | Reasoning |
|---|---|
| Crafts made of parts, each with its own materials, tools, colors, and dimensions | One list per craft cannot say which part is made of what, such as an iron blade and a walnut handle |
| List items linked to Wikidata, with their English and Turkish names and narrower kinds stored with the item | A search for "rug" missed crafts listed as halı or kilim, and a Turkish search missed crafts described in English; storing the names means searches never wait for Wikidata and still work when it is down |
| Practice status set by the author and corrected through reports and admin review, with a history | Admin approval before any status appeared was too slow; sourced reports and the history keep a wrong status correctable |
| Uploaded files kept in the database in production | The free host has no persistent disk, so uploads were lost on every redeploy; the same `/media/` addresses are kept |
| A notice while the free host wakes up | The first visit after a quiet period takes about a minute, and the user tests found the first visit slow; the notice says why |

The architecture held: a React single-page application, a Django REST API split into apps whose boundaries are enforced in CI, and PostgreSQL. The [backend](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Backend_Architecture_v2.0.pdf) and [frontend](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Frontend_Architecture_v2.0.pdf) architecture v2.0 describe the system at v0.9, and the use cases now have UML diagrams.

## 5. Test coverage: what is tested, what is not, and why

**Tested.** 870 automated tests: 562 backend tests through the API against PostgreSQL, 296 frontend tests of pages and components with accessibility checks, and 12 end-to-end journeys in a real browser against the production build in Docker, on desktop and phone. Coverage is 96.3% of backend statements and 94.5% of frontend lines. In this period the tests grew by 145, among them the practice status from the author to the admin's decision, parts, search by other names, and files kept in the database. Two defects were found and fixed: a CI step that piped the test output without failing on a failed test, so a failing test left its check green (D-17), and an end-to-end test that found the wrong field (D-18); both came from reading the verbose output. All 18 defects of the project are fixed. Results and verbose output: [Test Plan and Results v3.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v3.0.pdf) and [docs/test-results/](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs/test-results).

**Not tested, and why.**

| Not tested | Why |
|---|---|
| Real email delivery | No email provider is configured; emails are checked with Django's test outbox instead |
| The live OpenStreetMap and Wikidata services | Tests must not depend on outside services or break their usage policies; stand-ins return the answers, and a test checks that items are still added when Wikidata is down |
| Browsers other than Chromium; load at production scale | Out of scope for the course; query counts are tested instead of load |
| The features of this period with users | The user tests ran before them; they are covered by automated and end-to-end tests |
| Time to find a first craft (NFR-01) | The user tests were not timed |

## 6. Deployment status

| Item | Status |
|---|---|
| Site | https://indigenous-crafts-swe.onrender.com |
| API and documentation | https://indigenous-crafts-api.onrender.com/api/docs/ |
| Release | Pre-release [v0.9](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/releases/tag/v0.9), tagged on main and deployed; code freeze on 6 December 2026 |
| Dockerized | Yes: `docker compose up --build` runs the whole stack; the end-to-end tests run against it in CI |
| Hosting | Render: Docker web service, static site, and PostgreSQL; deployed by the CI pipeline only after all tests pass on main |
| Installation | Wiki page [Installation](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/wiki/Installation), tested from a fresh clone |

**Known issues.** The free host sleeps after 15 minutes without visitors, so the first page takes about a minute; the site now says so while it waits. Uploads count against the free database's storage limit, and the free database expires after a set period. There is no email service.

## 7. Reflection: what this period taught me

- **Users know their own crafts.** The first design of the practice status asked an admin to approve every status; letting the author set it and others report it was simpler and closer to what people asked for.
- **A green check is not proof.** A failing end-to-end test passed CI for a while because the output was piped without `pipefail`; reading the verbose report, not only the check, found it.
- **Store what you depend on.** Keeping the Wikidata names with each item, and the uploads in the database, removed two ways the live site could fail.
- **Figures in documents go stale quickly.** Counts written on 4 December were out of date two days later and had to be recounted from the repository; documents with figures need their date.
- **Working with AI needs checks.** AI output can look right while being wrong; my checks caught several such mistakes (listed in [AI_USAGE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/AI_USAGE.md)).

## 8. Plan for the period to the end of the course

| Task | Due |
|---|---|
| Code freeze and pre-release v0.9 | Sunday 6 December 2026, 23:59 |
| Final report, digital, on Moodle | Friday 11 December 2026, 23:59 |
| Presentation and demonstration ([#18](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/18)) | 11 to 12 December 2026 |
| Final report, bound hard copy, signed and identical to the digital one | Tuesday 15 December 2026, by 18:45 |

After the code freeze, only documents change. Future work is in the final report, section 15.

## 9. AI usage summary for this period

I used one AI tool, Claude Code (Anthropic's Claude, working in the repository from VS Code), for code generation, document generation, and report generation. **Not all of the code was generated with AI:** code is mixed by area, and overall I wrote about 60% of the application code myself, while about 40% was drafted with AI from tasks I specified. Documents and reports were drafted with AI from the code, the tests, and the issue history, then reviewed, corrected, and approved by me. I set each task, its details, and its limits, made the decisions, and checked the output through pull request reviews, the automated tests, and checks against the code and the live site. The full account is in [AI_USAGE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/AI_USAGE.md).
