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
- **Har app independent:** `backend/`, `web/`, `mobile/` ke apne alag packages (`pyproject.toml` / `package.json`, apna `node_modules`). Ek app ka upgrade dusre ko na tode
- Lint, format, tests aur CI shuru se set ho

Is phase mein **koi business feature nahi** banega (no users, no reminders). Sirf base.

---

## Machine setup (checked 2026-12-15)

| Tool | Status |
|---|---|
| git 2.39 | ✅ |
| Node 24.3 / npm 11 | ✅ Package manager **npm** (har app ka alag) |
| Python 3.12 (via **uv**) | ✅ System ka Python 3.9 nahi chheda |
| Docker 29 + Compose v5 (via **OrbStack**) | ✅ |
| Postgres / Redis | Local install nahi chahiye, Docker mein chalenge |
| GitHub | ✅ github.com/m-sam24/daybook (public) |

---

## Tasks

Har task chhota hai aur alag se check ho sakta hai. Order wahi rakhna hai jo neeche likha hai.

### 0.1 Prerequisites install ✅
- [x] Docker via **OrbStack**
- [x] **uv** + Python 3.12
- [ ] Mobile testing: phone pe **Expo Go** app, ya Xcode iOS Simulator / Android Studio emulator

### 0.2 Repo setup (independent apps)
- [x] `git init`, `.gitignore`, GitHub remote
- [ ] `.editorconfig`, `.nvmrc` (Node 24), `.python-version` (3.12)
- [ ] **Root pe koi `package.json` nahi.** Har app apne folder mein self-contained:
  ```
  backend/   → pyproject.toml + uv.lock   (apna .venv)
  web/       → package.json + package-lock.json   (apna node_modules)
  mobile/    → package.json + package-lock.json   (apna node_modules)
  ```
- [ ] Root `Makefile` sirf shortcut ke liye (andar har folder mein jaake command chalata hai): `make up`, `make dev-backend`, `make dev-web`, `make dev-mobile`, `make test`, `make lint`

**Kyun alag?** Har app apni speed se upgrade ho sakta hai (Expo ka React version Next.js se alag ho sakta hai), install/debug simple, aur kisi ek folder ko alag repo mein nikalna bhi aasaan.

**Done:** `cd web && npm install` aur `cd mobile && npm install` dono alag-alag chal jayein.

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

### 0.5 API types (har app mein alag, backend se auto-generate)
- [ ] Koi shared package nahi. Web aur mobile dono mein apna `src/api/` folder:
  - `schema.d.ts`: backend ke `/openapi.json` se **auto-generated** types (`openapi-typescript`)
  - `client.ts`: chhota `fetch` wrapper (base URL env se, token header)
- [ ] Dono apps mein script: `npm run gen:api` (backend chalu ho to latest types kheench le)
- [ ] Generated file commit hogi, taaki backend band ho tab bhi app build ho

**Kyun aise?** Types ka "source of truth" backend hai, isliye web aur mobile mein mismatch nahi hoga, aur dono apps phir bhi poori tarah independent rahenge.

**Done:** web aur mobile dono mein `npm run gen:api` se `getHealth()` typed ho.

### 0.6 Web skeleton (Next.js)
- [ ] `create-next-app` (App Router, TypeScript, Tailwind, ESLint) in `web/`
- [ ] **shadcn/ui** setup (dashboard components ke liye)
- [ ] Ek page `/` jo backend health dikhaye (green/red status)
- [ ] `.env.local.example` with `NEXT_PUBLIC_API_URL`

**Done:** `cd web && npm run dev` (ya `make dev-web`) → http://localhost:3000 pe "Backend: OK" dikhe.

### 0.7 Mobile skeleton (Expo)
- [ ] `create-expo-app` (TypeScript, Expo Router) in `mobile/`, default Metro config (koi monorepo jugaad nahi)
- [ ] Ek screen jo backend health dikhaye
- [ ] Note: phone pe `localhost` nahi chalega, laptop ka LAN IP use karna hai (env se)

**Done:** Expo Go / simulator mein app khule aur "Backend: OK" dikhe.

### 0.8 Code quality
- [ ] Har app ka apna lint config: web/mobile mein ESLint + Prettier, backend mein ruff
- [ ] **pre-commit** framework (root pe ek `.pre-commit-config.yaml`, `uv tool install pre-commit`): har folder ke liye uska apna linter chalaye. Root pe `package.json` ki zarurat nahi
- [ ] Commit message convention: Conventional Commits (`feat:`, `fix:`, `chore:`)

**Done:** galat formatted file commit karne pe hook use rok de / fix kar de.

### 0.9 CI (GitHub Actions)
- [ ] **Alag workflow har app ka**, `paths:` filter ke saath (sirf web badla to sirf web ka CI chale):
  - `backend.yml`: ruff, mypy, pytest (Postgres + Redis service containers)
  - `web.yml`: lint, typecheck, build
  - `mobile.yml`: lint, typecheck
- [ ] Push aur PR pe automatically chale

**Done:** GitHub pe push karte hi CI green ho.

### 0.10 Docs
- [ ] README mein "Getting started": prerequisites → `make up` → `make dev`
- [ ] `docs/DECISIONS.md`: tech choices aur unki wajah (ADR style, chhota)

**Done:** koi naya banda sirf README padh ke 15 min mein project chala le.

---

## Phase 0 complete kab maana jayega

1. Fresh clone → `make up`, phir `make dev-backend` / `make dev-web` / `make dev-mobile` → teeno chal jayein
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
- [x] Docker: **OrbStack**. Installed 2026-12-15
- [x] GitHub repo: **public**, m-sam24/daybook. 2026-12-15
- [x] Package manager: **npm**, **har app ke alag packages** (no workspaces). Decided 2026-12-15

---

## Estimated effort

| Task | Approx |
|---|---|
| 0.1 Prerequisites | ✅ done |
| 0.2–0.3 Repo + infra | 1 hr |
| 0.4 Backend | 2 hr |
| 0.5–0.7 API types, web, mobile | 2–3 hr |
| 0.8–0.10 Quality, CI, docs | 1–2 hr |
| **Total** | **~1 din** |
