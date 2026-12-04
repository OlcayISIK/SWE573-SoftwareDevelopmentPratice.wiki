# Installation

Indigenous Crafts can be installed in two ways:

- **With Docker (recommended):** one command starts the database, the API, and the site, with 48 sample crafts.
- **Without Docker:** the backend and frontend run directly on your machine, for development.

Both ways were tested from a fresh clone on 23 November 2026, on Windows 11 with Docker Desktop, and the Docker way also runs on Ubuntu in every CI run. The times and sizes below were measured in those tests.

## System requirements

| | With Docker | Without Docker |
|---|---|---|
| **Software** | Git, and Docker with Compose v2 (the `docker compose` command): Docker Desktop on Windows and macOS, Docker Engine on Linux. Tested with Docker 28.3 and Compose 2.38. | Git, Python 3.10 or newer (3.13 recommended), Node.js 20 or newer (22 or 24 recommended), PostgreSQL 16 |
| **Operating system** | Windows 10 or 11 (Docker Desktop with WSL 2), macOS, or Linux | Windows, macOS, or Linux |
| **Memory** | 4 GB RAM, 8 GB recommended. The running containers use about 260 MB; Docker Desktop needs more on top. | 4 GB RAM |
| **Disk space** | About 2 GB free: about 820 MB of images, about 60 MB of data, and the build cache | About 1 GB free: about 320 MB of Node packages, the Python environment, and the database |
| **Ports** | 5173 (the site) and 8000 (the API) must be free | 5173, 8000, and your PostgreSQL port |
| **Network** | Internet for the first build, and at run time for the map tiles (OpenStreetMap) and address lookup | The same |
| **Browser** | A current Chrome, Edge, Firefox, or Safari | The same |

**Python 3.10.0 is not supported:** with it, the newest pytest stops with an internal error. Use a newer 3.10 release (tested with 3.10.22) or a newer Python.

## Install with Docker

1. Get the code:

   ```bash
   git clone https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice.git
   cd SWE573-SoftwareDevelopmentPratice
   ```

2. Start Docker Desktop (Windows and macOS) and wait until it says Docker is running.

3. Build and start everything:

   ```bash
   docker compose up --build
   ```

   The first build took about 45 seconds on the test machine, and the site was ready 10 seconds later; on a slow connection the first build takes several minutes while it downloads the base images. Add `-d` to run it in the background.

4. Open the site:

   | Address | What |
   |---|---|
   | http://localhost:5173 | The map |
   | http://localhost:8000/api/v1/crafts/ | The API (every endpoint is under `/api/v1/`) |
   | http://localhost:8000/api/docs/ | Interactive API documentation |
   | http://localhost:8000/api/v1/health/ | Health check: `{"success": true, "data": {"status": "ok"}, ...}` |

5. Create an admin account, to review reports:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

   It asks for an email and a password. The account gets the admin role and a verified email, so you can log in at http://localhost:5173/login right away and see the admin menu.

**What starts:** PostgreSQL 16; the backend, which waits for the database, runs the migrations, creates the cache table, loads the 48 sample crafts with their photos (only the first time), and starts Gunicorn; and the frontend production build behind nginx. In this local setup new accounts are verified without email, and uploaded photos are kept in a Docker volume.

### Everyday commands

| To | Run |
|---|---|
| Stop (your data is kept) | `docker compose down` |
| Start again (ready in about 15 seconds) | `docker compose up -d` |
| See the backend's logs | `docker compose logs -f backend` |
| Rebuild after pulling new code | `docker compose up --build -d` |
| Delete all data and start fresh | `docker compose down -v` |

## Install without Docker

### 1. Database

Create a PostgreSQL 16 user and database, for example in `psql`:

```sql
CREATE USER ic WITH PASSWORD 'ic' CREATEDB;
CREATE DATABASE indigenous_crafts OWNER ic;
```

`CREATEDB` lets the tests create their own test database.

### 2. Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate             # Windows; on macOS and Linux: source .venv/bin/activate
python -m pip install --upgrade pip
pip install ".[dev]"
copy .env.example .env             # on macOS and Linux: cp .env.example .env
```

Edit `backend/.env`:

- `DATABASE_URL`: your database, for example `postgres://ic:ic@localhost:5432/indigenous_crafts`
- `DJANGO_SECRET_KEY` and `JWT_SIGNING_KEY`: any long random text; the signing key needs at least 32 characters

Then prepare the database and start the API:

```bash
python manage.py migrate
python manage.py createcachetable
python manage.py load_sample_crafts     # optional: the 48 sample crafts
python manage.py createsuperuser
python manage.py runserver
```

The API is at http://localhost:8000/api/v1/. With the development settings in `.env.example`, new accounts are verified without email, and emails are printed in the terminal instead of being sent.

Upgrade pip first: the pip that comes with older Pythons cannot install this project. `createcachetable` is needed because rate limits are counted in a database table; without it every API request except the health check fails with error 500.

### 3. Frontend

In a second terminal:

```bash
cd frontend
npm ci
copy .env.example .env             # on macOS and Linux: cp .env.example .env
npm run dev
```

The site is at http://localhost:5173. The development server forwards `/api` and `/media` to the backend at `VITE_PROXY_TARGET` (http://localhost:8000 by default), so both must be running.

## Run the tests

| Suite | Command | Needs |
|---|---|---|
| Backend (562 tests) | `pytest` in `backend/` | The database user can create databases |
| Frontend (296 tests) | `npm test` in `frontend/` | Nothing else |
| End-to-end (12 tests) | `npx playwright install chromium` once, then `npm run test:e2e` in `frontend/` | The Docker stack running: `docker compose up -d --build` |

Verbose output with coverage: `coverage run -m pytest` then `coverage report` in `backend/`, and `npm run test:coverage` in `frontend/`. See [[Testing]].

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `docker compose` cannot connect to the Docker engine | Docker Desktop is not running. Start it and wait until it is ready. |
| A port is already in use | Another program uses 5173 or 8000. Stop it, or change the left-hand port numbers under `ports:` in `docker-compose.yml`. |
| `pip install` says editable mode requires a setuptools-based build | pip is too old. Run `python -m pip install --upgrade pip`, then `pip install ".[dev]"`. |
| pytest stops with `INTERNALERROR` and `'NodeId' object has no attribute '_str_cache'` | Python 3.10.0. Install a newer Python and recreate the virtual environment. |
| Every API request fails with error 500 and `relation "cache_table" does not exist` | Run `python manage.py createcachetable`. |
| Tests fail with `permission denied to create database` | Give the database user the right: `ALTER USER ic CREATEDB;` |
| The map shows no tiles | The browser cannot reach `tile.openstreetmap.org`; check the internet connection. |

## The deployed system

The live site runs on Render from the same Dockerfiles: see [[Deployment and Operations]]. For the day-to-day development workflow, see [[Local Development]] and [[Development Workflow]].
