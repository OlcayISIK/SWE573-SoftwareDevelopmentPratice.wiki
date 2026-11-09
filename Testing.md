# Testing

The project follows a test pyramid: many fast API and component tests, and a small set of end-to-end tests for the main user journeys. Every feature task adds its tests in the same pull request, and every fixed bug gets a test that reproduces it. The full plan and results are on the [[Deliverables]] page (issues #13 and #14).

| Level | What is tested | Tools | Tests (9 Nov 2026) |
|---|---|---|---|
| Backend | Every endpoint through the API against a real PostgreSQL database: validation, permissions, services, migrations, query counts | pytest, pytest-django, factory_boy | 444 |
| Frontend | Pages and components rendered with real routing and data fetching; the API is mocked at the network layer | Vitest, Testing Library, Mock Service Worker, axe | 252 |
| End-to-end | User journeys in a real browser against the production build in Docker | Playwright (desktop Chrome, Pixel 7) | 11 |
| Static analysis | Style, types, accessibility lint, backend layering | ruff, ESLint, TypeScript, Prettier, import-linter | Every change |

All of them run on every pull request; see [[CI-CD Pipeline]].

## Running the tests

| Suite | Command | Needs |
|---|---|---|
| Backend | `pytest` in `backend/` | PostgreSQL through `DATABASE_URL` |
| Frontend | `npm test` in `frontend/` | Node.js 24 |
| End-to-end | `npm run test:e2e` in `frontend/` | `docker compose up -d --build` first |

## Practices

- **Real database.** Backend tests use PostgreSQL, not SQLite, so constraints behave as in production.
- **Accessible queries.** Frontend tests find elements by role and label, the way assistive technology does.
- **Query counts.** List, map, detail, and story endpoints have tests that keep the number of database queries fixed.
- **Migrations are tested** against records in their old shape.
- **No external services in tests.** The address lookup is replaced by a stand-in.
- **Clean end-to-end data.** Test users and their crafts, stories, and reports are removed after each run.
