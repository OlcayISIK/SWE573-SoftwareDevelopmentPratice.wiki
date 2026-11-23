# Local Development

To set up the project, with Docker or without, follow [[Installation]]: it lists the system requirements and every step, and was tested from a fresh clone.

## Everyday work

| To | Run |
|---|---|
| Start the whole stack in Docker | `docker compose up --build` (from the repository root) |
| Run the API with automatic reload | `python manage.py runserver` in `backend/`, with the virtual environment active |
| Run the site with hot reload | `npm run dev` in `frontend/` (http://localhost:5173, API calls go to localhost:8000) |
| Refresh the frontend's API types | `npm run generate:api` in `frontend/`, with the backend running |
| Refresh the committed API schema | `python manage.py spectacular --file ../docs/openapi.yaml` in `backend/`, with `DJANGO_SETTINGS_MODULE=config.settings.test` |

## Before opening a pull request

```bash
# backend/
ruff check . && ruff format --check . && lint-imports && pytest

# frontend/
npm run lint && npm run format:check && npm run typecheck && npm test
```

The same checks run in [[CI-CD Pipeline]]; running them first saves a round trip.
