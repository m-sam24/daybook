# Phase 0: Foundation Setup

> Status: **Planned** (2026-12-11)
> Master plan: [../PLAN.md](../PLAN.md)
> Decided: backend **Flask (Python)**, package manager **npm** (2026-12-14)

---

## Goal

Ek aisa base jisme:
- `docker compose up` se **Postgres + Redis** chal jaye
- **Backend** (Flask) start ho aur `/health` pe DB + Redis dono "ok" bataye
- **Web** (Next.js) aur **Mobile** (Expo) ka blank app chale aur backend ka `/health` call kar sake
- `packages/shared` se dono apps ek hi API client / types use karein
- Lint, format, tests aur CI shuru se set ho

Is phase mein **koi business feature nahi** banega (no users, no reminders). Sirf base.

---

## Machine pe abhi kya hai (checked 2026-12-11)

| Tool | Status | Action |
|---|---|---|
| git 2.39 | ✅ | – |
| Node 24.3 / npm 11 | ✅ | Package manager **npm** hi rahega (workspaces ke saath) |
| Python 3.9.6 | ⚠️ purana | **uv** install karke Python 3.12 lenge (system Python ko chhedenge nahi) |
| Docker | ❌ | **OrbStack** ya Docker Desktop install karna hoga |
| Homebrew | ✅ | Upar wale tools isse install honge |
| Postgres / Redis | ❌ | Local install nahi chahiye, Docker mein chalenge |

---

## Tasks

Har task chhota hai aur alag se check ho sakta hai. Order wahi rakhna hai jo neeche likha hai.

### 0.1 Prerequisites install
- [ ] Docker: `brew install --cask orbstack` (halka aur fast) ya Docker Desktop
- [ ] uv: `brew install uv`, phir `uv python install 3.12`
- [ ] Mobile testing: phone pe **Expo Go** app, ya Xcode iOS Simulator / Android Studio emulator

**Done:** `docker info` aur `uv --version` dono chal rahe hon.

### 0.2 Repo + monorepo setup
- [ ] `git init`, `.gitignore` (node, python, env, OS files), `.editorconfig`
- [ ] Root `package.json` with **npm workspaces** (`"workspaces": ["web", "mobile", "packages/*"]`)
- [ ] Turborepo (`turbo.json`) for `dev`, `build`, `lint`, `test` across JS packages
- [ ] `.nvmrc` (Node 24), `.python-version` (3.12)
- [ ] Root `Makefile` with short commands: `make up`, `make dev`, `make test`, `make lint`

**Done:** `npm install` root se chal jaye, first commit ho jaye.

### 0.3 Infra: Docker Compose
- [ ] `infra/docker-compose.yml`:
  - `postgres` image **pgvector/pgvector:pg16** (pgvector pehle se, AI ke liye ready)
  - `redis:7`
  - Named volumes (data restart pe safe rahe), healthchecks
- [ ] `infra/postgres/init.sql`: `CREATE EXTENSION IF NOT EXISTS vector;`
- [ ] Root `.env.example` (DB URL, Redis URL, ports). Real `.env` git mein nahi jayega

**Done:** `make up` → dono containers `healthy`, `psql` se connect karke `\dx` mein `vector` dikhe.

### 0.4 Backend skeleton (Flask)
- [ ] `backend/` mein uv project (`pyproject.toml`), Python 3.12
- [ ] Dependencies:
  - **Flask 3**: web framework
  - **flask-smorest**: Swagger docs (`/docs`) + `openapi.json` + request/response validation (marshmallow). Isi se web/mobile ke TypeScript types banenge
  - **Flask-SQLAlchemy** (SQLAlchemy 2) + **psycopg** (Postgres driver)
  - **Flask-Migrate** (Alembic): DB migrations
  - **Flask-CORS**, **python-dotenv**, **redis**
  - **gunicorn**: production server (baad mein deploy ke liye)
- [ ] **App factory pattern** (`create_app()`) + **Blueprints** (har feature ka alag blueprint)
- [ ] Folder layout (Phase 1 se features isme aayenge):
  ```
  backend/
  ├── app/
  │   ├── __init__.py      # create_app(): config, extensions, blueprints register
  │   ├── config.py        # env se settings (dev / test / prod)
  │   ├── extensions.py    # db, migrate, cors, api (smorest) objects
  │   ├── api/             # blueprints (abhi sirf health)
  │   ├── services/        # business logic (baad mein AI tools yahin se banenge)
  │   ├── models/          # SQLAlchemy models
  │   ├── schemas/         # marshmallow request/response schemas
  │   └── workers/         # Celery tasks / scheduler (Phase 2)
  ├── migrations/          # Flask-Migrate (Alembic)
  ├── tests/
  └── wsgi.py              # gunicorn entry point
  ```
- [ ] `GET /health` → `{ status, db, redis, version }`
- [ ] `flask db init` + ek empty baseline migration
- [ ] CORS config (web localhost ke liye)
- [ ] Port **8000** (Mac pe 5000 pe AirPlay Receiver chalta hai, isliye Flask ka default port avoid karenge)
- [ ] Tooling: **ruff** (lint + format), **mypy** (types), **pytest** (Flask test client)
- [ ] Ek test: `/health` 200 return kare

**Done:** `make dev-backend` → http://localhost:8000/docs pe Swagger khule, `/health` mein `db: ok, redis: ok`, `pytest` pass.

### 0.5 Shared package
- [ ] `packages/shared` (TypeScript): API base URL config, `fetch` wrapper, `getHealth()`
- [ ] **OpenAPI se types auto-generate** (`openapi-typescript`) taaki backend aur frontend ke types kabhi mismatch na hon
- [ ] Script: `npm run gen:api` → backend ka `/openapi.json` padh ke types bana de

**Done:** web aur mobile dono `import { getHealth } from "@daybook/shared"` kar sakein.

### 0.6 Web skeleton (Next.js)
- [ ] `create-next-app` (App Router, TypeScript, Tailwind, ESLint) in `web/`
- [ ] **shadcn/ui** setup (dashboard components ke liye)
- [ ] Ek page `/` jo backend health dikhaye (green/red status)
- [ ] `.env.local.example` with `NEXT_PUBLIC_API_URL`

**Done:** `npm run dev -w web` → http://localhost:3000 pe "Backend: OK" dikhe.

### 0.7 Mobile skeleton (Expo)
- [ ] `create-expo-app` (TypeScript, Expo Router) in `mobile/`
- [ ] Monorepo ke saath Metro bundler config (shared package resolve ho)
- [ ] Ek screen jo backend health dikhaye
- [ ] Note: phone pe `localhost` nahi chalega, laptop ka LAN IP use karna hai (env se)

**Done:** Expo Go / simulator mein app khule aur "Backend: OK" dikhe.

### 0.8 Code quality
- [ ] Prettier + ESLint (JS side), ruff (Python side): root se ek command
- [ ] **pre-commit hooks** (husky + lint-staged, aur ruff) taaki kharab code commit na ho
- [ ] Commit message convention: Conventional Commits (`feat:`, `fix:`, `chore:`)

**Done:** galat formatted file commit karne pe hook use rok de / fix kar de.

### 0.9 CI (GitHub Actions)
- [ ] Workflow: backend (ruff, mypy, pytest with Postgres + Redis service containers), JS (lint, typecheck, build)
- [ ] PR pe automatically chale

**Done:** GitHub pe push karte hi CI green ho. (GitHub repo banana hai ya nahi, ye user decide karega.)

### 0.10 Docs
- [ ] README mein "Getting started": prerequisites → `make up` → `make dev`
- [ ] `docs/DECISIONS.md`: tech choices aur unki wajah (ADR style, chhota)

**Done:** koi naya banda sirf README padh ke 15 min mein project chala le.

---

## Phase 0 complete kab maana jayega

1. Fresh clone → `make up && make dev` → backend, web, mobile teeno chal jayein
2. Web aur mobile dono pe "Backend: OK" (DB + Redis connected)
3. `make test` aur `make lint` pass
4. CI green (agar GitHub repo bana)

---

## Phase 0 mein kya nahi hoga

- Auth, users, contacts, records (Phase 1)
- Reminders / worker logic (Phase 2), sirf `workers/` folder ki jagah banegi
- Push notifications, Firebase (Phase 4)
- Deployment (Phase 9)

---

## Decide karna hai (Phase 0 shuru karne se pehle)

- [x] Backend: **Flask**. Decided 2026-12-14
- [ ] **Docker: OrbStack ya Docker Desktop?** (recommendation: OrbStack, Mac pe halka)
- [ ] **GitHub repo** abhi banana hai ya baad mein? (CI ke liye chahiye)
- [x] Package manager: **npm** (workspaces). Decided 2026-12-14

---

## Estimated effort

| Task | Approx |
|---|---|
| 0.1 Prerequisites | 30 min (mostly downloads) |
| 0.2–0.3 Repo + infra | 1 hr |
| 0.4 Backend | 2 hr |
| 0.5–0.7 Shared, web, mobile | 2–3 hr |
| 0.8–0.10 Quality, CI, docs | 1–2 hr |
| **Total** | **~1 din** |
