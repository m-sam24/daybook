# Daybook: High-Level Plan

> Status: **Draft v0.3** (2026-12-15): scale architecture, multi-tenancy, repository layout
> This is the master plan. Each phase gets its own detailed plan in `docs/phases/phase-XX-<name>.md`.

---

## 1. Vision

A **personal and professional day dashboard** that gives users every reminder for their day:

- **Work:** profession-specific items (a doctor's patient appointments, an LIC/GIC agent's policy due dates, and so on)
- **Important:** deadlines, payments, renewals
- **Fun:** personal plans, birthdays, outings

When a reminder fires, it shows the **full record and the contact's details**, so the user can call or message on WhatsApp immediately.

Daybook runs on the web and on mobile (Android and iOS). An AI layer (RAG and tool calling) will be added later.

**Daybook is a scalable product (SaaS), not a single-user app.** It is intended for thousands to hundreds of thousands of users, including clinics and agencies working as teams. The architecture is designed for scale from day one (see [section 10](#10-scale-architecture)). It will launch on free hosting, but the code must be able to move to larger infrastructure without a rewrite.

### Example use cases

| User | Scenario | Expected behaviour |
|---|---|---|
| Doctor | Mr. Sharma has a regular check-up today at 11:00 | Push notification at 10:00 → tap → patient card (phone, last visit, notes) with a Call button |
| LIC agent | Mrs. Gupta's policy premium is due on 15 December | Reminders on 8 and 14 December → policy number, amount, contact, WhatsApp button |
| Anyone | A friend's birthday or a weekend movie plan | Morning reminder |

---

## 2. Core Concept: Generic Engine and Profession Templates

There is **no** profession-specific code. Everything is built from three building blocks:

| Block | Meaning | Doctor | LIC/GIC agent | Personal |
|---|---|---|---|---|
| **Contact** | Who it concerns | Patient | Policyholder | Friend / family |
| **Record** | What it is | Appointment | Policy / premium | Event / plan |
| **Reminder** | When to notify | 1 hour before | 7 days and 1 day before | 09:00 on the day |

- A **record type** is a template that defines which fields a record has (as a JSON schema).
- System templates: Doctor, LIC, GIC, Personal (initial set).
- Later: users can create their own record types and custom fields.

---

## 3. Architecture Overview

```
┌──────────────┐     ┌──────────────┐
│  web/        │     │  mobile/     │
│  Next.js     │     │  Expo (RN)   │──── SQLite (offline cache)
└──────┬───────┘     └──────┬───────┘
       │  (own packages per app; API types generated from OpenAPI)
       └─────────┬──────────┘
                 │ HTTPS (REST / JSON, /api/v1)
         ┌───────▼────────┐
         │  Backend API   │  Flask
         └───┬───────┬────┘
             │       │
   ┌─────────▼─┐   ┌─▼─────────┐      ┌─────────────────┐
   │ PostgreSQL│   │  Redis    │◄─────│ Worker/Scheduler│
   │ +pgvector │   │ (queue)   │      │ (reminder jobs) │
   └───────────┘   └───────────┘      └───────┬─────────┘
                                              │
                               ┌──────────────▼─────────────┐
                               │ Notifications: FCM push,   │
                               │ (later) WhatsApp / SMS     │
                               └────────────────────────────┘
                 (later) AI layer: LLM + tools + RAG on pgvector
```

### Key decisions

1. **One backend, one primary database.** Web and mobile use the same API, so there is no data-sync problem between clients.
2. **Data stores by purpose:** PostgreSQL (primary data), Redis (jobs and cache), pgvector (AI embeddings), SQLite (mobile offline cache).
3. **One repository, independent apps:** the `daybook` repository contains `backend/` (Flask API and workers) and `frontend/` (`web/` and `mobile/`). Each app has **its own packages** (`pyproject.toml` / `package.json`); there are no workspaces or shared packages, and each app is built, tested and deployed independently. Frontend API types are generated from the backend's OpenAPI document (`/openapi.json`) so the clients never drift from the API. The backend contract is versioned under `/api/v1`.
4. **Naming conventions:** snake_case in the backend (Python), camelCase in the frontend (TypeScript). The API exchanges camelCase JSON; the backend converts at the boundary. See [CONTRIBUTING.md](../CONTRIBUTING.md#naming-conventions).
5. **AI-ready from day one:** business logic lives in clean service functions (these later become AI tools), and notes carry an embedding column.

---

## 4. Tech Stack

| Layer | Choice | Status |
|---|---|---|
| Backend | Python **Flask 3** (app factory + blueprints) | ✅ Decided 2026-12-14 |
| API docs and validation | **flask-smorest** (OpenAPI/Swagger + marshmallow schemas) | Proposed |
| ORM / migrations | SQLAlchemy 2 (Flask-SQLAlchemy) + Alembic (Flask-Migrate) | Proposed |
| Primary database | PostgreSQL 16 + pgvector | Proposed |
| Queue / cache | Redis | Proposed |
| Worker / scheduler | Celery + Celery Beat | Proposed |
| Web | Next.js + TypeScript + Tailwind | Proposed |
| Mobile | React Native (Expo) + TypeScript | Proposed |
| Mobile offline | SQLite | Proposed |
| Push | Firebase Cloud Messaging (web), Expo Push (mobile) | Proposed |
| Auth | Email + password with JWT (phone OTP / Google later) | Proposed |
| Local development | Docker Compose | Proposed |
| AI (later) | Claude API (tool calling) + pgvector RAG | Later |

---

## 5. Repository Layout

One GitHub repository, [m-sam24/daybook](https://github.com/m-sam24/daybook):

```
daybook/
├── backend/                     # Flask API and workers
│   ├── app/                     # blueprints, services, models, workers
│   ├── migrations/              # Alembic
│   ├── tests/
│   └── pyproject.toml           # backend dependencies (uv)
├── frontend/
│   ├── web/                     # Next.js dashboard (own package.json)
│   └── mobile/                  # Expo app (own package.json)
├── infra/                       # docker-compose (PostgreSQL, Redis), deployment configs
├── docs/                        # PLAN.md (this file), phases/
└── Makefile                     # shortcuts: make up / dev-backend / dev-web / dev-mobile / test
```

There is no root `package.json`. The root `Makefile` only runs commands inside each app's folder. The API runs at `http://localhost:8000` during local development.

---

## 6. Data Model (high level)

**Multi-tenant from day one:** all data belongs to an **organization (workspace)**, not directly to a user. A solo user has a personal workspace. A clinic or agency is one workspace with several members (for example a doctor and a receptionist, or an agency owner and agents).

| Table | Key fields | Purpose |
|---|---|---|
| `organizations` | id, name, type (personal / clinic / agency), plan, settings | Tenant (workspace) |
| `users` | id, name, phone, email, timezone | Login account |
| `memberships` | org_id, user_id, role (owner / admin / member / viewer) | Who belongs to which workspace, and with what permissions |
| `contacts` | id, **org_id**, owner_user_id, name, phone, email, address, tags | Clients, patients, friends |
| `record_types` | id, **org_id** (null = system), name, category, fields_schema (JSON) | Templates |
| `records` | id, **org_id**, assignee_user_id, contact_id, record_type_id, title, category, due_at, data (JSONB), status | Appointments, policies, events |
| `reminder_rules` | id, **org_id**, record_type_id, offset, channel | For example "push 7 days before" |
| `reminders` | id, **org_id**, record_id, user_id, fire_at, status | Concrete scheduled reminders |
| `notification_log` | id, **org_id**, reminder_id, channel, sent_at, result | What was sent, and when |
| `notes` | id, **org_id**, contact_id / record_id, text, embedding | History and RAG |
| `devices` | id, user_id, platform, push_token | Push delivery |
| `audit_log` | id, **org_id**, actor_user_id, action, entity, at | Who changed what |

Every query is filtered by `org_id` (tenant isolation), and every large table has `(org_id, ...)` indexes.

**Core flow:**
Record created → reminders generated from rules → worker sends a push at `fire_at` → user taps it → contact card (Call / WhatsApp) → Done / Snooze.

Recurring records (yearly premiums, quarterly check-ups) are supported.

---

## 7. Phases (roadmap)

Each phase gets its own detailed plan. Phases are ordered by dependency.

| # | Phase | Goal (definition of done) | Depends on | Detailed plan |
|---|---|---|---|---|
| 0 | **Foundation setup** | Repository layout, Docker (PostgreSQL + Redis), lint/format, environment config; everything starts with one command | – | [phase-00-foundation.md](phases/phase-00-foundation.md) ✅ planned |
| 1 | **Backend core** | Auth, organizations and users, CRUD API for contacts, record types and records, migrations, tests | 0 | `phases/phase-01-backend-core.md` |
| 2 | **Reminder engine** | Reminder generation from rules, recurring records, scheduler and workers, notification log | 1 | `phases/phase-02-reminder-engine.md` |
| 3 | **Web dashboard** | Today / Upcoming / Overdue views, contact card, record create/edit, calendar view | 1 | `phases/phase-03-web-dashboard.md` |
| 4 | **Notifications** | Push (web + mobile), Done / Snooze actions, device registration | 2 | `phases/phase-04-notifications.md` |
| 5 | **Mobile app** | Core web features, push, offline SQLite cache, Call/WhatsApp deep links | 1, 4 | `phases/phase-05-mobile-app.md` |
| 6 | **Profession templates** | Doctor, LIC, GIC and Personal presets; profession choice during onboarding; custom field builder | 1, 3 | `phases/phase-06-templates.md` |
| 7 | **AI layer** | Daily brief, chat assistant (tool calling), RAG over notes and documents, message drafting | 1–6 | `phases/phase-07-ai.md` |
| 8 | **Integrations** | WhatsApp/SMS to clients, Google Calendar sync, CSV/Excel import | 2, 4 | `phases/phase-08-integrations.md` |
| 9 | **Deployment and operations** | Hosting, CI/CD, backups, monitoring, staging, load testing, app store release | all | `phases/phase-09-deploy.md` |

**MVP = Phases 0 to 4:** a working reminder system on the web with push notifications. Mobile, templates and AI follow.

---

## 8. AI Scope (Phase 7 preview)

Not everything needs RAG. There are three distinct approaches:

| Approach | Used for | Example |
|---|---|---|
| **Tool calling** | Structured data | "How many check-ups do I have this week?" → `get_records(...)` |
| **RAG** | Unstructured text (notes, PDFs) | "What did this patient complain about last time?" |
| **Generation** | Writing content | A WhatsApp message for a premium reminder; the morning daily brief |

Prepare for this now: a clean service layer, a `notes.embedding` column, and organization-scoped data access (the AI must never see another tenant's data).

---

## 9. Non-functional Requirements

- **Privacy:** patient and client data is sensitive: encryption at rest, per-organization data isolation, audit log, role-based access.
- **Time zones:** store everything in UTC; display in the user's time zone.
- **Reliability:** reminders must not be missed (retries and logging).
- **Offline:** the mobile app shows today's reminders without an internet connection.
- **Language:** English UI first, Hindi later (keep the UI i18n-ready).

---

## 10. Scale Architecture

Goal: **scale from one user to one million users without a rewrite.** Start small and free, but make every component independently scalable.

### Principles (from day one)

| # | Principle | What it means |
|---|---|---|
| 1 | **Stateless API** | No sessions or files held in Flask process memory. Auth uses JWT; files go to object storage. Any number of API instances can run behind a load balancer |
| 2 | **Independently scalable components** | API, workers (reminder delivery), scheduler, web and mobile are deployed separately. If reminder volume grows, scale only the workers |
| 3 | **Multi-tenancy (`org_id`)** | Thousands of clinics and agencies in one database, each isolated. Large tenants can later move to a dedicated database or shard |
| 4 | **Queue-first** | Notifications, email, WhatsApp, AI and imports all run as background jobs (Celery + Redis). The API never does slow work inline |
| 5 | **Idempotent, retry-safe jobs** | A job that runs twice still sends only one notification (`SKIP LOCKED`, idempotency keys) |
| 6 | **Database designed for growth** | Correct indexes, cursor-based pagination on every list, **monthly partitioning** for large tables (`reminders`, `notification_log`), read replicas later |
| 7 | **Caching** | Hot data (today view, templates) in Redis; rate limiting per user and per organization |
| 8 | **API versioning** | `/api/v1/...`, so older mobile app versions keep working |
| 9 | **12-factor configuration** | All settings come from environment variables. The same Docker image runs in dev, staging and production |
| 10 | **Observability** | Structured JSON logs, request IDs, metrics, error tracking (Sentry), health checks |
| 11 | **Feature flags and plans** | Free / Pro / Clinic plans with per-organization limits (contacts, AI usage, WhatsApp messages) |
| 12 | **External file storage** | Uploads (PDFs, prescriptions) go to S3-compatible object storage; the database stores only references |

### Growth stages

| Stage | Users (approx.) | Setup |
|---|---|---|
| **1. Launch (free)** | 0 – 1,000 | Docker Compose on one free VM (API, worker, PostgreSQL, Redis); web on Vercel |
| **2. Growth** | 1,000 – 50,000 | Managed PostgreSQL and Redis, 2–4 API instances, separate workers, CDN, backups, staging environment |
| **3. Scale** | 50,000+ | Kubernetes or managed containers with auto-scaling, PostgreSQL read replicas and partitioning, dedicated queues for notification fan-out, multi-region if needed |

Moving between stages changes only the **infrastructure**, not the application code. That is the purpose of the principles above.

---

## 11. Decisions

- [x] Backend: **Flask** (Python). Decided 2026-12-14
- [x] Package manager: **npm**, with **separate packages per app** (no workspaces). Decided 2026-12-15
- [x] Repository: **one** (`daybook`) with `backend/` and `frontend/` (web + mobile) folders. Decided 2026-12-15
- [x] Naming: **snake_case** in the backend, **camelCase** in the frontend; the API speaks camelCase JSON. Decided 2026-12-15
- [x] Product: **scalable multi-tenant SaaS** (personal users plus clinic/agency teams). Decided 2026-12-15
- [x] Documentation language: **English**. Decided 2026-12-15
- [ ] Authentication: phone OTP, email, or Google sign-in?
- [ ] Final product name ("Daybook" is the working name)
- [ ] Hosting for stage 2 and beyond: AWS / GCP / Azure / DigitalOcean?
- [ ] Pricing plans (Free / Pro / Clinic) and their limits

---

## 12. Next Step

The Phase 0 plan is ready: [phases/phase-00-foundation.md](phases/phase-00-foundation.md). Next: implement Phase 0, then write the Phase 1 plan.
