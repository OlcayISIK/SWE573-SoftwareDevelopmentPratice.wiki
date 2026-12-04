# Testing

The project follows a test pyramid: many fast API and component tests, a small set of end-to-end tests for the main user journeys, and user tests with real people on the live site. Every feature task adds its tests in the same pull request, and every fixed bug gets a test that reproduces it.

The full plan and results are in **[Test Plan and Results v3.0](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/Indigenous_Crafts_Test_Plan_and_Results_v3.0.pdf)**: scope, test levels, environment, criteria, results per test file, 43 test cases, the user tests, and the defect log. The status of each requirement, with links to its tests, is on [[Requirement Status]].

| Level | What is tested | Tools | Tests (4 Dec 2026, v0.9) |
|---|---|---|---|
| Backend | Every endpoint through the API against a real PostgreSQL database: validation, permissions, services, migrations, query counts, logging, and the documented API examples | pytest, pytest-django, factory_boy, coverage | 562 |
| Frontend | Pages and components rendered with real routing and data fetching; the API is mocked at the network layer | Vitest, Testing Library, Mock Service Worker, axe | 296 |
| End-to-end | User journeys in a real browser against the production build in Docker | Playwright (desktop Chrome, Pixel 7) | 12 |
| Static analysis | Style, types, accessibility lint, backend layering | ruff, ESLint, TypeScript, Prettier, import-linter | Every change |
| User tests | Core journeys by people on the live site | The deployed system | 3 participants, 4 tasks |

All automated suites run on every pull request, and a failing test fails its check; see [[CI-CD Pipeline]].

## Results

All 870 automated tests pass. Coverage meets both targets:

| Measure | Result | Target |
|---|---|---|
| Backend statements (excluding migrations and tests) | 96.3% | 90% |
| Frontend lines | 94.5% | 85% |

## Verbose output

Every CI run keeps a verbose report of each suite as a downloadable artifact for 90 days. The reports of the tested run are in the repository, in [`docs/test-results/`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/tree/main/docs/test-results):

| File | Contents |
|---|---|
| [`backend-pytest.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/backend-pytest.txt) | Every backend test by name with its result, the slowest steps, and the summary |
| [`backend-coverage.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/backend-coverage.txt) | Statement coverage of every backend file, with the missed lines |
| [`frontend-vitest.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/frontend-vitest.txt) | Every frontend test by file and name with its time, and the coverage of every file |
| [`e2e-playwright.txt`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/test-results/e2e-playwright.txt) | Every end-to-end journey with its browser profile and time |

## User tests

Three participants used the live site on their own and reported back. Each did four tasks: find and open a craft; search and filter; register and publish a craft; and favorite, follow, share a story, or report. **All three completed all four tasks without help.** They liked the search and filters and found the craft pages informative. The one problem reported was a slow first visit, which is the free host waking up after 15 minutes without visitors. Timings were not recorded, so the 30-second target of NFR-01 is not measured yet. Details are in section 5 of the test plan and results.

## Running the tests

| Suite | Command | Needs |
|---|---|---|
| Backend | `pytest` in `backend/`; with coverage: `coverage run -m pytest` then `coverage report` | PostgreSQL through `DATABASE_URL` |
| Frontend | `npm test` in `frontend/`; verbose with coverage: `npm run test:coverage` | Node.js 24 |
| End-to-end | `npm run test:e2e` in `frontend/` | `docker compose up -d --build` first |

## Practices

- **Real database.** Backend tests use PostgreSQL, not SQLite, so constraints behave as in production.
- **Accessible queries.** Frontend tests find elements by role and label, the way assistive technology does.
- **Query counts.** List, map, detail, and story endpoints have tests that keep the number of database queries fixed.
- **Migrations are tested** against records in their old shape.
- **Documented examples are tested.** Every request example in the API documentation is sent to the API, and the response must match.
- **No external services in tests.** The address lookup and Wikidata are replaced by stand-ins.
- **Clean end-to-end data.** Test users and their crafts, stories, and reports are removed after each run.
