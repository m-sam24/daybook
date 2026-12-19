# Daybook

**Daybook** is a personal and professional day dashboard. It brings every reminder for the day into one place (work, important, and fun), together with the client or contact details needed to act on it. It is designed as a multi-tenant SaaS that can scale from a single user to large clinics and agencies.

- **Backend:** Flask 3, PostgreSQL 16 + pgvector, Redis, Celery
- **Web:** Next.js, TypeScript, Tailwind, shadcn/ui
- **Mobile:** Expo (React Native), TypeScript

## Repository structure

| Path | Contents |
|---|---|
| `backend/` | Flask API and workers, with its own `pyproject.toml` *(added in Phase 0)* |
| `frontend/web/` | Web dashboard, with its own `package.json` *(added in Phase 0)* |
| `frontend/mobile/` | Android and iOS app, with its own `package.json` *(added in Phase 0)* |
| `infra/` | Docker Compose (PostgreSQL, Redis) and deployment configuration |
| `docs/` | Architecture and planning documents |

Each app manages its own dependencies; there is no root `package.json`. See the master plan: [docs/PLAN.md](docs/PLAN.md)

## Contributing

All work happens on a branch cut from `main` and is merged through a pull request. The backend uses **snake_case** and the frontend uses **camelCase**. See [CONTRIBUTING.md](CONTRIBUTING.md).
