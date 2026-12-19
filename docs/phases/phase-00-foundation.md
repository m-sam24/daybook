# Phase 0: Foundation Setup

> Status: **Planned** (updated 2026-12-15)
> Master plan: [../PLAN.md](../PLAN.md)
> Decided: backend **Flask (Python)**, package manager **npm**, **one repository** with `backend/` and `frontend/`; **snake_case** in the backend, **camelCase** in the frontend

---

## Goal

A working base in which:
- `docker compose up` starts **PostgreSQL and Redis**
- The **backend** (Flask) starts and `/health` reports both the database and Redis as "ok"
- Blank **web** (Next.js) and **mobile** (Expo) apps start and can call the backend's `/health`
- **One repository** (`daybook`) with `backend/` and `frontend/` (`web/` and `mobile/`). Each app has its own packages (`pyproject.toml` / `package.json`, its own `node_modules`), so upgrading one app never breaks another
- Linting, formatting, tests and CI are in place from the start

This phase contains **no business features** (no users, no reminders). It is only the foundation.

---

## Machine setup (checked 2026-12-15)

| Tool | Status |
|---|---|
| git 2.39 | ✅ |
| Node 24.3 / npm 11 | ✅ Package manager: **npm** (separate per app) |
| Python 3.12 (via **uv**) | ✅ System Python 3.9 left untouched |
| Docker 29 + Compose v5 (via **OrbStack**) | ✅ |
| PostgreSQL / Redis | No local install needed; they run in Docker |
| GitHub | ✅ github.com/m-sam24/daybook (public) |

---

## Tasks

Each task is small and can be verified on its own. Work through them in the order listed.

### 0.1 Install prerequisites ✅
- [x] Docker via **OrbStack**
- [x] **uv** and Python 3.12
- [ ] Mobile testing: **Expo Go** on a phone, or the Xcode iOS Simulator / Android Studio emulator

### 0.2 Repository setup
- [x] Repository `daybook` on GitHub (public), `.gitignore`, `CONTRIBUTING.md` (branch workflow and naming conventions)
- [x] Layout: `backend/`, `frontend/web/`, `frontend/mobile/`, `infra/`, `docs/`
- [ ] `.editorconfig` at the root
- [ ] Backend: `backend/.python-version` (3.12); `backend/pyproject.toml` and `backend/uv.lock` (own `.venv`)
- [ ] Frontend: `.nvmrc` (Node 24); **no `package.json` at the root**; `frontend/web/` and `frontend/mobile/` each have their own `package.json` and `package-lock.json`
- [ ] Root `Makefile` (shortcuts only; each target runs inside the relevant folder): `make up`, `make down`, `make dev-backend`, `make worker`, `make dev-web`, `make dev-mobile`, `make gen-api`, `make test`, `make lint`

**Why independent apps in one repository?** One place for code, docs and issues, while each app keeps its own dependencies, so upgrading one never breaks another. Each app can still be built, tested and deployed on its own.

**Done when:** `cd frontend/web && npm install` and `cd frontend/mobile && npm install` each work independently.

### 0.3 Infrastructure: Docker Compose
- [ ] `infra/docker-compose.yml`:
  - `postgres` using the **pgvector/pgvector:pg16** image (pgvector preinstalled, ready for AI)
  - `redis:7`
  - Named volumes (data survives restarts) and health checks
- [ ] `infra/postgres/init.sql`: `CREATE EXTENSION IF NOT EXISTS vector;`
- [ ] `.env.example` at the repository root (database URL, Redis URL, ports). The real `.env` is never committed

**Done when:** `make up` → both containers are `healthy`, and `\dx` in `psql` lists `vector`.

### 0.4 Backend skeleton (Flask)
- [ ] uv project (`pyproject.toml`) in `backend/`, Python 3.12
- [ ] Dependencies:
  - **Flask 3**: web framework
  - **flask-smorest**: Swagger docs (`/docs`), `openapi.json`, and request/response validation (marshmallow). The frontend's TypeScript types are generated from this
  - **Flask-SQLAlchemy** (SQLAlchemy 2) and **psycopg** (PostgreSQL driver)
  - **Flask-Migrate** (Alembic): database migrations
  - **Flask-CORS**, **python-dotenv**, **redis**
  - **gunicorn**: production server (for deployment later)
- [ ] **App factory pattern** (`create_app()`) and **blueprints** (one blueprint per feature)
- [ ] Folder layout (features are added here from Phase 1 onward):
  ```
  backend/
  ├── app/
  │   ├── __init__.py      # create_app(): config, extensions, blueprint registration
  │   ├── config.py        # settings from environment (dev / test / prod)
  │   ├── extensions.py    # db, migrate, cors, api (smorest) objects
  │   ├── api/             # blueprints (only health for now)
  │   ├── services/        # business logic (later exposed as AI tools)
  │   ├── models/          # SQLAlchemy models
  │   ├── schemas/         # marshmallow request/response schemas
  │   └── workers/         # Celery tasks / scheduler (Phase 2)
  ├── migrations/          # Flask-Migrate (Alembic)
  ├── tests/
  └── wsgi.py              # gunicorn entry point
  ```
- [ ] `GET /api/v1/health` → `{ status, db, redis, version }`
- [ ] `flask db init` and an empty baseline migration
- [ ] CORS configuration (allow the local web origin)
- [ ] Port **8000** (macOS uses port 5000 for AirPlay Receiver, so avoid Flask's default port)
- [ ] Tooling: **ruff** (lint + format), **mypy** (types), **pytest** (Flask test client)
- [ ] **camelCase at the API boundary:** a base marshmallow schema maps snake_case Python fields to camelCase JSON keys (`due_at` → `dueAt`), so the frontend only ever sees camelCase
- [ ] One test: `/api/v1/health` returns 200

**Done when:** `make dev-backend` → Swagger opens at http://localhost:8000/docs, `/api/v1/health` reports `db: ok, redis: ok`, and `pytest` passes.

### 0.5 API types (generated from the backend, per app)
- [ ] No shared package. Both web and mobile have their own `src/api/` folder:
  - `schema.d.ts`: types **generated** from the backend's `/openapi.json` (`openapi-typescript`)
  - `client.ts`: a small `fetch` wrapper (base URL from environment, auth header)
- [ ] A script in both apps: `npm run gen:api` (pulls the latest types from a running backend)
- [ ] The generated file is committed, so the apps build even when the backend is not running

**Why this approach?** The backend is the single source of truth for types, so web and mobile cannot drift out of sync, while both apps stay fully independent.

**Done when:** after `npm run gen:api`, `getHealth()` is fully typed in both web and mobile.

### 0.6 Web skeleton (Next.js)
- [ ] `create-next-app` (App Router, TypeScript, Tailwind, ESLint) in `frontend/web/`
- [ ] **shadcn/ui** setup (dashboard components)
- [ ] A `/` page that shows backend health (green/red status)
- [ ] `.env.local.example` with `NEXT_PUBLIC_API_URL`

**Done when:** `make dev-web` → http://localhost:3000 shows "Backend: OK".

### 0.7 Mobile skeleton (Expo)
- [ ] `create-expo-app` (TypeScript, Expo Router) in `frontend/mobile/`, with the default Metro configuration
- [ ] A screen that shows backend health
- [ ] Note: `localhost` does not work from a phone; use the laptop's LAN IP (from environment)

**Done when:** the app opens in Expo Go or a simulator and shows "Backend: OK".

### 0.8 Code quality
- [ ] Each app has its own lint configuration: ESLint + Prettier for web and mobile, ruff for the backend
- [ ] **pre-commit** framework (one `.pre-commit-config.yaml` at the root; install with `uv tool install pre-commit`) that runs each app's own linters on the files that changed
- [ ] Naming rules enforced by linters: ruff `pep8-naming` (snake_case) in the backend, ESLint `@typescript-eslint/naming-convention` (camelCase) in the frontend
- [ ] Commit message convention: Conventional Commits (`feat:`, `fix:`, `chore:`)

**Done when:** committing a badly formatted file is blocked or auto-fixed by the hook.

### 0.9 CI (GitHub Actions)
- [ ] **A separate workflow per app**, with `paths:` filters (a web-only change runs only the web pipeline):
  - `backend.yml`: ruff, mypy, pytest (PostgreSQL + Redis service containers)
  - `web.yml`: lint, typecheck, build
  - `mobile.yml`: lint, typecheck
- [ ] Runs automatically on push and on pull requests

**Done when:** CI is green on GitHub after a push.

### 0.10 Documentation
- [ ] "Getting started" in the README: `make up`, then `make dev-backend` / `make dev-web` / `make dev-mobile`
- [ ] `docs/DECISIONS.md`: technology choices and the reasons for them (short, ADR style)

**Done when:** a new developer can run the project within 15 minutes using only the READMEs.

---

## Definition of done for Phase 0

1. Fresh clone → `make up`, then `make dev-backend` / `make dev-web` / `make dev-mobile` → all three run
2. Web and mobile both show "Backend: OK" (database and Redis connected)
3. `make test` and `make lint` pass
4. CI is green

---

## Out of scope for Phase 0

- Auth, organizations, users, contacts, records (Phase 1)
- Reminder and worker logic (Phase 2); only the `workers/` folder is created
- Push notifications, Firebase (Phase 4)
- Deployment (Phase 9)

---

## Decisions

- [x] Backend: **Flask**. Decided 2026-12-14
- [x] Docker: **OrbStack**. Installed 2026-12-15
- [x] GitHub: **public** repository m-sam24/daybook. 2026-12-15
- [x] Package manager: **npm**, with **separate packages per app** (no workspaces). Decided 2026-12-15
- [x] Repository: **one** (`daybook`) with `backend/` and `frontend/`. Decided 2026-12-15
- [x] Naming: **snake_case** in the backend, **camelCase** in the frontend; the API speaks camelCase JSON. Decided 2026-12-15

---

## Estimated effort

| Task | Estimate |
|---|---|
| 0.1 Prerequisites | ✅ done |
| 0.2–0.3 Repository and infrastructure | 1 hour |
| 0.4 Backend | 2 hours |
| 0.5–0.7 API types, web, mobile | 2–3 hours |
| 0.8–0.10 Quality, CI, docs | 1–2 hours |
| **Total** | **~1 day** |
