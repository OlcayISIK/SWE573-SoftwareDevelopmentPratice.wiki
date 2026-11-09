# Local Development

## Everything in Docker

From the repository root:

```bash
docker compose up --build
```

| Address | What |
|---|---|
| http://localhost:5173 | The map (production build behind nginx) |
| http://localhost:8000/api/v1/ | The API |
| http://localhost:8000/api/docs/ | Interactive API documentation |

Sample crafts load on the first start.

## Backend

Needs Python 3.10 or newer and PostgreSQL 16.

```bash
cd backend
python -m venv .venv
.venv/Scripts/activate        # Windows; use source .venv/bin/activate elsewhere
pip install -e ".[dev]"
# set DATABASE_URL in backend/.env
python manage.py migrate
python manage.py load_sample_crafts
python manage.py createsuperuser
python manage.py runserver
```

## Frontend

Needs Node.js 24.

```bash
cd frontend
npm ci
npm run dev                   # http://localhost:5173, API calls go to localhost:8000
npm run generate:api          # refresh the API types from the running backend
```

## Before opening a pull request

```bash
# backend/
ruff check . && ruff format --check . && lint-imports && pytest

# frontend/
npm run lint && npm run format:check && npm run typecheck && npm test
```

The same checks run in [[CI-CD Pipeline]]; running them first saves a round trip.
