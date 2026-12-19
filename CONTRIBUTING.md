# Contributing

`main` must always be **stable**. Nobody commits directly to `main`. Every piece of work gets its own branch cut from `main`, and is merged back through a pull request (PR) after review.

## Workflow

```bash
git switch main
git pull
git switch -c feature/phase-0-backend-skeleton
# ... work in small commits ...
git push -u origin feature/phase-0-backend-skeleton
# Open a PR on GitHub → CI passes → Squash and merge → delete the branch
```

## Branch naming

| Prefix | Use for | Example |
|---|---|---|
| `feature/` | New functionality | `feature/phase-1-auth` |
| `fix/` | Bug fixes | `fix/reminder-timezone` |
| `docs/` | Documentation only | `docs/scale-architecture` |
| `chore/` | Setup, configuration, dependencies | `chore/ci-workflows` |
| `refactor/` | Code improvements with no behaviour change | `refactor/record-service` |
| `hotfix/` | Urgent production fixes | `hotfix/push-crash` |

Use lowercase words separated by hyphens, and include the phase number where it applies (for example `feature/phase-2-dispatcher`).

## Rules

1. **One branch, one task.** Keep branches small and short-lived (1–3 days). Split large phases into several branches (for example, Phase 0 → infra, backend skeleton, web skeleton, mobile skeleton, CI).
2. **Commit messages** follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
3. **Before opening a PR,** update from `main` (merge or rebase) and make sure tests and linters pass.
4. **Merge with "Squash and merge"** so that `main` keeps one clean commit per PR.
5. **Delete the branch after merging,** both on GitHub and locally (`git branch -d <name>`).
6. **Never commit secrets.** This repository is public. `.env` is ignored; only `.env.example` is committed.

## Naming conventions

The backend uses **snake_case**; the frontend uses **camelCase**. Linters enforce both (ruff `pep8-naming` in the backend, ESLint `@typescript-eslint/naming-convention` in the frontend).

### Backend (`backend/`, Python): snake_case

| Item | Style | Example |
|---|---|---|
| Variables, functions, methods | snake_case | `due_at`, `get_today_records()` |
| Modules and files | snake_case | `reminder_service.py` |
| Database tables and columns | snake_case | `notification_log.sent_at` |
| Classes | PascalCase (Python standard) | `ReminderService` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |

### Frontend (`frontend/web/`, `frontend/mobile/`, TypeScript): camelCase

| Item | Style | Example |
|---|---|---|
| Variables, functions, hooks | camelCase | `dueAt`, `getTodayRecords()`, `useTodayRecords()` |
| Files and folders | camelCase | `apiClient.ts`, `recordForm/` |
| Object keys and API fields | camelCase | `{ contactId, dueAt }` |
| React components and types | PascalCase (required by React/TypeScript) | `RecordCard.tsx`, `type Reminder` |
| Constants | UPPER_SNAKE_CASE | `API_BASE_URL` |

Framework-mandated names are exempt (for example Next.js `page.tsx`, `layout.tsx`, and `[recordId]` route folders).

### API boundary

The API speaks **camelCase JSON**. The backend's base marshmallow schema maps snake_case attributes to camelCase keys (`due_at` ↔ `dueAt`), so Python code stays snake_case and the frontend only ever sees camelCase. Generated TypeScript types are therefore camelCase as well.

## Releases (later)

- Production is deployed from `main` using version tags: `v0.1.0`, `v0.2.0`, and so on.
- Once a staging environment exists: merges to `main` deploy to staging automatically, and tags deploy to production.
