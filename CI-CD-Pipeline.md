# CI/CD Pipeline

One GitHub Actions workflow, [`.github/workflows/ci.yml`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/.github/workflows/ci.yml), tests every change and deploys `main` to Render.

```mermaid
flowchart LR
    T([Pull request<br/>or push to main]) --> B[Backend tests]
    T --> F[Frontend tests]
    B --> E[End-to-end tests]
    F --> E
    E -->|push to main only| D[Deploy to Render]
    D --> R1[Backend web service]
    D --> R2[Frontend static site]
```

## When it runs

| Event | Jobs that run |
|---|---|
| A pull request is opened or updated | Backend, frontend, and end-to-end tests |
| A pull request is merged (push to `main`) | All tests, then the deploy |

A newer push to the same branch cancels the run in progress, so only the latest code is tested.

The jobs run their steps in bash with `pipefail`, so a failing test fails its check even though its output is also saved to a report with `tee`.

## Jobs

### Backend tests

Runs on Ubuntu with a **PostgreSQL 16** service container and Python 3.13.

1. `ruff check` and `ruff format --check`: lint and formatting
2. `lint-imports`: the layering contract between the backend apps
3. `makemigrations --check`: no model change is missing a migration
4. `pytest`: every API, service, and migration test against a real database

### Frontend tests

Runs on Node.js 24.

1. `npm run lint`: ESLint, including accessibility rules
2. `npm run format:check`: Prettier
3. `npm run typecheck`: TypeScript
4. `npm test`: Vitest component and page tests, with axe accessibility checks
5. `npm run build`: the production build

### End-to-end tests

Starts only when both test jobs pass.

1. `docker compose up --build`: the whole stack (database, backend, frontend behind nginx), built the same way as production
2. Playwright runs the user journeys in Chromium, on a desktop and a Pixel 7 profile
3. On failure, the Playwright traces are uploaded as an artifact and the backend logs are printed

### Deploy to Render

Runs only on a push to `main`, and only when every test job passed.

1. Calls the Render **deploy hook** of the backend web service
2. Calls the Render **deploy hook** of the frontend static site

The hooks are stored as repository secrets, `RENDER_BACKEND_DEPLOY_HOOK` and `RENDER_FRONTEND_DEPLOY_HOOK`. Without them, the step is skipped with a warning instead of failing.

Render's own auto-deploy is turned **off** on both services, so the pipeline is the only way code reaches production. A change that fails any test is never deployed.

## Required checks

Branch protection on `main` requires the three test jobs to pass before a pull request can be merged. "Deploy to Render" is not required, because it only runs after the merge. See [[Development Workflow]].

## Reading a failed run

| Failed job | Where to look |
|---|---|
| Backend tests | The step that failed: ruff, import-linter, migrations, or the pytest output |
| Frontend tests | The step that failed; Vitest prints the failing test and the page it rendered |
| End-to-end tests | The `playwright-results` artifact (traces with screenshots) and the "Backend logs" step |
| Deploy to Render | The curl error: a 404 means a hook URL is wrong or was regenerated |

## Lessons from running it

- **Same versions as development.** CI first ran Node 22 while development used Node 24; a test passed locally and failed in CI. CI now uses the same versions.
- **Mind rate limits in tests.** Login is limited to 10 a minute; end-to-end helpers get tokens for test users from Django directly, and the real login form is tested once through the UI.
- **Timing bugs surface in CI.** A faster CI runner exposed a real race in saving form drafts, which was fixed with a test that reproduces it on purpose.
