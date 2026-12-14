# Daybook: High-Level Plan

> Status: **Draft v0.1** (2026-12-11)
> Ye master plan hai. Har phase ka detailed plan alag file mein banega: `docs/phases/phase-XX-<name>.md`

---

## 1. Vision

Ek **personal + professional day dashboard** jo user ko uske poore din ke reminders de:

- **Kaam**: profession se related (doctor ke patient appointments, LIC/GIC agent ke policy due dates, etc.)
- **Important**: deadlines, payments, renewals
- **Maze**: personal plans, birthdays, outings

Reminder aane pe us record ki **poori detail + contact info** dikhe, taaki user turant call/WhatsApp kar sake.

Web aur mobile (Android + iOS) dono pe chalega. Aage chalke AI (RAG + tool calling) add hoga.

### Example use cases

| User | Scenario | Expected |
|---|---|---|
| Doctor | Aaj 11 baje Mr. Sharma ka regular checkup | 10 baje push notification → tap → patient card (phone, last visit, notes) + Call button |
| LIC agent | Mrs. Gupta ki policy ka premium 15 Dec ko due | 8 Dec aur 14 Dec ko reminder → policy no, amount, contact + WhatsApp button |
| Koi bhi | Dost ka birthday / weekend movie plan | Subah ka reminder |

---

## 2. Core Concept: Generic Engine + Profession Templates

Har profession ke liye alag code **nahi** likhenge. Sab kuch 3 building blocks pe:

| Block | Matlab | Doctor | LIC/GIC Agent | Personal |
|---|---|---|---|---|
| **Contact** | Kiska hai | Patient | Policy holder | Dost/family |
| **Record** | Kya hai | Appointment | Policy / premium | Event / plan |
| **Reminder** | Kab batana hai | 1 ghanta pehle | 7 din + 1 din pehle | Subah 9 baje |

- **Record Type** = template jo batata hai record mein kaunse fields hain (JSON schema).
- System templates: Doctor, LIC, GIC, Personal (starting set).
- Aage: user khud custom record types aur fields bana sake.

---

## 3. Architecture Overview

```
┌──────────────┐     ┌──────────────┐
│  web/        │     │  mobile/     │
│  Next.js     │     │  Expo (RN)   │──── SQLite (offline cache)
└──────┬───────┘     └──────┬───────┘
       │  (har app ke apne packages + OpenAPI se generated types)
       └─────────┬──────────┘
                 │ HTTPS (REST / JSON)
         ┌───────▼────────┐
         │  backend/ API  │  Flask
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

1. **Ek hi backend, ek hi main DB.** Web aur mobile dono same API use karenge. Data sync ka jhanjhat nahi.
2. **"Alag DB" ka matlab:** Postgres (main data), Redis (jobs), pgvector (AI embeddings), SQLite (mobile offline).
3. **Ek repo, independent apps:** `backend/`, `web/`, `mobile/` ek hi git repo mein, lekin har ek ke **apne alag packages** (`pyproject.toml` / `package.json`). Root pe koi workspace nahi, isliye maintain karna aasaan. Web/mobile ke API types backend ke OpenAPI se auto-generate honge, taaki mismatch na ho.
4. **AI-ready from day 1:** business logic clean service functions mein (baad mein yahi AI "tools" banenge), notes ke saath embedding column.

---

## 4. Tech Stack

| Layer | Choice | Status |
|---|---|---|
| Backend | Python **Flask 3** (app factory + blueprints) | ✅ Decided 2026-12-14 |
| API docs + validation | **flask-smorest** (OpenAPI/Swagger + marshmallow schemas) | Proposed |
| ORM / migrations | SQLAlchemy 2 (Flask-SQLAlchemy) + Alembic (Flask-Migrate) | Proposed |
| Main DB | PostgreSQL 16 + pgvector | Proposed |
| Queue / cache | Redis | Proposed |
| Worker / scheduler | Celery (ya ARQ) | Proposed |
| Web | Next.js + TypeScript + Tailwind | Proposed |
| Mobile | React Native (Expo) + TypeScript | Proposed |
| Mobile offline | SQLite | Proposed |
| Push | Firebase Cloud Messaging | Proposed |
| Auth | Phone OTP / email + JWT | Proposed |
| Local dev | Docker Compose | Proposed |
| AI (later) | Claude API (tool calling) + pgvector RAG | Later |

---

## 5. Folder Structure

```
daybook/
├── backend/          # Flask app, worker, migrations   (apna pyproject.toml)
├── web/              # Next.js dashboard               (apna package.json)
├── mobile/           # Expo app (Android + iOS)        (apna package.json)
├── infra/            # docker-compose, deploy configs
├── Makefile          # Shortcuts: make up / dev-backend / dev-web / dev-mobile
└── docs/
    ├── PLAN.md       # Ye file (master plan)
    └── phases/       # Har phase ka detailed plan
```

---

## 6. Data Model (high level)

| Table | Key fields | Purpose |
|---|---|---|
| `users` | id, name, phone, email, profession, timezone | Account |
| `contacts` | id, user_id, name, phone, email, address, tags | Clients / patients / dost |
| `record_types` | id, user_id (null = system), name, fields_schema (JSON) | Templates |
| `records` | id, user_id, contact_id, record_type_id, title, due_at, data (JSONB), status | Appointment / policy / event |
| `reminder_rules` | id, record_type_id, offset, channel | "7 din pehle push" |
| `reminders` | id, record_id, fire_at, status | Actual scheduled reminders |
| `notification_log` | id, reminder_id, channel, sent_at, result | Kya bheja, kab |
| `notes` | id, contact_id / record_id, text, embedding | History + RAG |
| `devices` | id, user_id, platform, push_token | Push ke liye |

**Core flow:**
Record banaya → rules se reminders auto-generate → worker `fire_at` pe push bhejta hai → user tap karta hai → contact card (Call / WhatsApp) → Done / Snooze.

Recurring records (har saal premium, har 3 mahine checkup) bhi support karne hain.

---

## 7. Phases (roadmap)

Har phase ka detailed plan alag banega. Order dependency ke hisaab se hai.

| # | Phase | Goal (done kab maana jayega) | Depends on | Detail plan |
|---|---|---|---|---|
| 0 | **Foundation setup** | Independent apps setup, Docker (Postgres + Redis), lint/format, env config, `docker compose up` se sab chal jaye | – | [phase-00-foundation.md](phases/phase-00-foundation.md) ✅ planned |
| 1 | **Backend core** | Auth + users, contacts, record types, records ka CRUD API, DB migrations, tests | 0 | `phases/phase-01-backend-core.md` |
| 2 | **Reminder engine** | Rules → reminders generate, recurring records, scheduler worker, notification log | 1 | `phases/phase-02-reminder-engine.md` |
| 3 | **Web dashboard** | Today / Upcoming / Overdue view, contact card, record add/edit, calendar view | 1 | `phases/phase-03-web-dashboard.md` |
| 4 | **Notifications** | FCM push (web + mobile), Done / Snooze actions, device registration | 2 | `phases/phase-04-notifications.md` |
| 5 | **Mobile app** | Web jaise core features, push, offline SQLite cache, Call/WhatsApp deep links | 1, 4 | `phases/phase-05-mobile-app.md` |
| 6 | **Profession templates** | Doctor, LIC, GIC, Personal presets; onboarding mein profession choose; custom fields builder | 1, 3 | `phases/phase-06-templates.md` |
| 7 | **AI layer** | Daily brief, chat assistant (tool calling), RAG on notes/documents, message drafting | 1–6 | `phases/phase-07-ai.md` |
| 8 | **Integrations** | WhatsApp/SMS to clients, Google Calendar sync, CSV/Excel import | 2, 4 | `phases/phase-08-integrations.md` |
| 9 | **Deploy & ops** | Hosting, CI/CD, backups, monitoring, app store release | sab | `phases/phase-09-deploy.md` |

**MVP = Phase 0 → 4** (web pe kaam karta hua reminder system with push).
Uske baad mobile, templates, AI.

---

## 8. AI Scope (Phase 7 preview)

Har cheez RAG se nahi hogi. 3 alag tareeke:

| Type | Kab | Example |
|---|---|---|
| **Tool calling** | Structured data | "Is hafte kitne checkup hain?" → `get_records(...)` |
| **RAG** | Unstructured text (notes, PDFs) | "Is patient ne pichli baar kya problem batayi thi?" |
| **Generation** | Content likhna | Premium reminder ka WhatsApp message, subah ka daily brief |

Abhi se dhyan rakhna: clean service layer, `notes.embedding` column, user-scoped data access (AI kabhi dusre user ka data na dekhe).

---

## 9. Non-functional Requirements

- **Privacy:** patient/client data sensitive hai: encryption at rest, per-user data isolation, audit log.
- **Timezone:** sab `UTC` mein store, user ke timezone mein dikhana.
- **Reliability:** reminder miss nahi hona chahiye (retry + log).
- **Offline:** mobile pe aaj ke reminders bina internet ke dikhe.
- **Language:** UI English pehle, Hindi baad mein (i18n ready rakhna).

---

## 10. Open Decisions

- [x] Backend: **Flask** (Python). Decided 2026-12-14
- [x] Package manager: **npm**, har app ke **alag packages** (no workspaces). Decided 2026-12-15
- [ ] Auth: phone OTP, email, ya Google login?
- [ ] App ka final naam (abhi "Daybook" working name hai)
- [ ] Hosting: AWS / GCP / Railway / Render?
- [ ] Single user app ya clinic/agency mein multiple users (team) bhi?

---

## 11. Next Step

Phase 0 ka plan ready hai: [phases/phase-00-foundation.md](phases/phase-00-foundation.md). Next: decisions finalize karke Phase 0 implement karna, phir Phase 1 ka plan.
