# Deliverables

Every deliverable is a GitHub issue with the `deliverable` label, in the milestone it belongs to. The finished documents are in the repository, in [docs/](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs), with earlier versions in [docs/archive/](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs/archive); the links below open them.

## Requirements Elicitation (due 2 October 2026)

| Deliverable | Issue | Result |
|---|---|---|
| Stakeholder interviews | [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4) | Plan and findings: [[Requirements Elicitation]] |
| User questionnaire | [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5) | Plan and findings: [[Requirements Elicitation]] |
| Document analysis of existing craft resources (UNESCO, V&A) | [#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6) | Plan and findings: [[Requirements Elicitation]] |
| Project proposal | [#7](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/7) | Problem, users, and scope: [[Requirements Elicitation]] |

**What came out of it:** people want photos first, search and filters by material and region, browsing region by region, real cultural context instead of generic text, mobile use, and trustworthy, sourced content. These findings are traced to the requirements in the SRS and to the features in the final report.

## Design & Specification (due 30 October 2026)

| Deliverable | Issue | Document |
|---|---|---|
| Software Requirements Specification (functional and non-functional requirements, MoSCoW priorities, traceability) | [#8](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/8) | [Indigenous_Crafts_SRS_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_SRS_v1.0.pdf) (updated, with a changelog against Milestone 1); draft v0.1: [Indigenous_Crafts_SRS_v0.1.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_SRS_v0.1.pdf) |
| Use cases and user stories with acceptance criteria | [#9](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/9) | [Indigenous_Crafts_Use_Cases_and_User_Stories_v0.1.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Use_Cases_and_User_Stories_v0.1.pdf) |
| System architecture: backend | [#10](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/10) | [Indigenous_Crafts_Backend_Architecture_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Backend_Architecture_v1.0.pdf) (updated to the implemented system; source: [BACKEND_ARCHITECTURE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/BACKEND_ARCHITECTURE.md)); first version: [Indigenous_Crafts_Backend_Architecture_v0.1.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_Backend_Architecture_v0.1.pdf) |
| System architecture: frontend | [#10](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/10) | [Indigenous_Crafts_Frontend_Architecture_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Frontend_Architecture_v1.0.pdf) (updated to the implemented system; source: [FRONTEND_ARCHITECTURE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/FRONTEND_ARCHITECTURE.md)); first version: [Indigenous_Crafts_Frontend_Architecture_v0.1.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_Frontend_Architecture_v0.1.pdf) |
| AI assistance layer (optional, future) | [#24](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/24) | Open |

## Implementation (due 20 November 2026)

The source code in this repository. Every feature was built as a task issue under the parent issue [#12](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/12) and merged through a pull request; see [[Development Workflow]]. The project board is exported to [docs/project-board.csv](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/project-board.csv).

## Testing (due 1 December 2026)

| Deliverable | Issue | Document |
|---|---|---|
| Test plan | [#13](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/13) | [Indigenous_Crafts_Test_Plan_and_Results_v2.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v2.0.pdf) (plan and results, with the user tests); first version: [Indigenous_Crafts_Test_Plan_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_Test_Plan_v1.0.pdf) |
| Test cases and test results | [#14](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/14) | [Indigenous_Crafts_Test_Plan_and_Results_v2.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v2.0.pdf) (plan and results, with the user tests) and verbose output: [docs/test-results/](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs/test-results); first version: [Indigenous_Crafts_Test_Cases_and_Test_Results_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_Test_Cases_and_Test_Results_v1.0.pdf) |

## Release & Docs (due 7 December 2026)

| Deliverable | Issue | Document |
|---|---|---|
| Deployment and release | [#15](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/15) | Live at https://indigenous-crafts-swe.onrender.com; see [[Deployment and Operations]] |
| User and technical documentation | [#16](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/16) | [Indigenous_Crafts_User_and_Technical_Documentation_v2.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_User_and_Technical_Documentation_v2.0.pdf) (user guide with stories and story reports; tested installation steps and system requirements); first version: [Indigenous_Crafts_User_and_Technical_Documentation_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_User_and_Technical_Documentation_v1.0.pdf) |
| Requirement status table | [#15](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/15) | [[Requirement Status]]: every SRS v1.0 requirement as completed, partial, or not started, with links to its documentation, code, tests, and live feature |
| API documentation (OpenAPI, Swagger UI) | [#16](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/16) | [docs/openapi.yaml](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/openapi.yaml): every endpoint, with example requests, responses, and errors for log in, crafts (list, details, publish), profiles, stories, reports, and admin review; interactive at [/api/docs/](https://indigenous-crafts-api.onrender.com/api/docs/) |
| Installation instructions (Docker and system requirements) | [#16](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/16) | [[Installation]]: system requirements, installation with Docker and without, running the tests, and troubleshooting; tested from a fresh clone |

## Project Closeout (due 12 December 2026)

| Deliverable | Issue | Document |
|---|---|---|
| Milestone 2 report (uploaded to Moodle, identical to this file) | [#17](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | [reports/m2_ISIK.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/reports/m2_ISIK.md): submission links, deliverables, requirements status, testing, AI usage summary, and individual contributions |
| Pre-release | [#15](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/15) | [0.2.0-beta, tag milestone-2](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/releases/tag/milestone-2): requirements covered and known limitations |
| Milestone review (submitted separately) | [#17](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | [[Milestone Review]] and [reports/m2_review_ISIK.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/reports/m2_review_ISIK.md), also as [Indigenous_Crafts_Milestone_Review_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Milestone_Review_v1.0.pdf) |
| Individual contributions | [#17](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | [[Individual Contributions]], also as [Indigenous_Crafts_Individual_Contributions_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Individual_Contributions_v1.0.pdf) |
| AI usage | [#17](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | [AI_USAGE.md](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/AI_USAGE.md): the tool, its use by area, reliance, checks, and limitations, with a summary for the report |
| Final project report | [#17](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/17) | [Indigenous_Crafts_Final_Project_Report_v2.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Final_Project_Report_v2.0.pdf) (with the milestone review, contributions, and AI usage summaries; the video link is added before submission); first version: [Indigenous_Crafts_Final_Project_Report_v1.0.pdf](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/archive/Indigenous_Crafts_Final_Project_Report_v1.0.pdf) |
| Presentation and demonstration | [#18](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/18) | Open |
