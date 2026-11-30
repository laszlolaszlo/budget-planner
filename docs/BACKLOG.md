# Backlog

The stories are in priority order: the top "ready" story comes next.
Each story becomes one `TASKS.md`, one branch, one PR and (if it changes a package) one release.
The architecture is in [ARCHITECTURE.md](ARCHITECTURE.md).

**Legend:** ✅ done · 🔜 next · ⏳ ready · 🧊 icebox (not planned yet)

---

## Done

| # | Story | Result |
|---|---|---|
| 0 | Working agreement | AGENTS.md, LICENSE, .gitignore |
| 0b | Architecture and backlog | this file, ARCHITECTURE.md |

---

## 1. 🔜 Walking skeleton – backend and infra

**Story:** As a developer, I want a running backend and database in Docker Compose, so that every
next story can be built and tested on a working base.

**Why this order:** A thin, end-to-end "walking skeleton" finds setup problems (Docker, DB,
config, migrations) early, before any feature depends on them.

**Acceptance criteria**
- `docker compose up` starts `db` and `backend`. The backend hot reloads.
- DB data is in a named volume. The DB and backend ports are not published.
- An init script creates the test database and the two DB roles with default privileges
  (ARCHITECTURE.md §1.1).
- `Settings` (pydantic-settings) loads all config. A missing value stops the app at startup.
  `.env.example` lists all keys.
- `GET /api/v1/health` returns `200` with `{"status": "ok", "database": "ok"}`, or
  `503 {"status": "error", "database": "unavailable"}` if the DB is down.
- Alembic is initialised (async `env.py`, migration role), with no tables yet.
- The backend image runs as non-root. `.dockerignore` excludes `.env*`, `source/` and `.git`.
- pre-commit runs ruff, ty and gitleaks.
- Tests: unit (config) and integration (health with the real test DB). Coverage ≥ 90%.
- `backend/CHANGELOG.md` is started (`[Unreleased]`).
- Who writes what: ARCHITECTURE.md §5.3. The agent writes the infra, the user writes
  `core/config.py`, `core/db.py`, `main.py` and the health router (TDD).

## 2. ⏳ Walking skeleton – frontend

**Story:** As a user, I want to open the app on my phone and see that it is connected, so that
we know the frontend, the backend and the DB work together.

**Why this order:** It completes the walking skeleton end to end, and it sets the frontend
patterns (API client, store, i18n, Tailwind) that every later screen reuses.

**Acceptance criteria**
- Vite + Vue 3 + TypeScript (strict) + Pinia + Vue Router + vue-i18n (`hu`) + Tailwind v4 run in Compose with hot reload.
- The Vite proxy forwards `/api` to `http://backend:8000` (ARCHITECTURE.md §1). Only the
  frontend port is published, on `127.0.0.1`.
- The home page shows the app name and the backend health status (in Hungarian), and it looks good on mobile and desktop.
- One API client module (the error-code mapping comes in story 4, together with the error format).
- Tests: Vitest (API client, store, health component) and Playwright (home page, mobile + desktop).
- The frontend image runs as non-root. `frontend/CHANGELOG.md` is started.

## 3. ⏳ CI pipeline and first release

**Story:** As the project owner, I want every PR checked automatically, so that `main` always
meets the quality and security rules.

**Why this order:** Every feature story after this one is protected by automatic gates.

**Acceptance criteria**
- GitHub Actions runs all checks from AGENTS.md §14.1: backend, frontend, gitleaks, Trivy `fs`
  and Trivy `image`. CRITICAL fails the run, HIGH only warns.
- Hardening: actions pinned to a full SHA, minimal `permissions:`, no `pull_request_target`.
- Alembic check: upgrade → downgrade → upgrade on an empty DB, plus `alembic check`.
- The checks are added as required status checks to the `main` branch protection. The agent
  prints the `gh api` command, and the user runs it.
- Release `backend-v0.1.0` and `frontend-v0.1.0` with changelogs and GitHub Releases.

## 4. ⏳ Create and list months

**Story:** As a user, I want to create a budget for a month and see all my months, so that I can
start planning.

**Acceptance criteria**
- `budget_month` table and its migration (ARCHITECTURE.md §2).
- `GET /months` (newest first), `POST /months` (without copy), `GET /months/{id}` (with an empty
  `lines` list; the summary comes in story 6).
- The error format (ARCHITECTURE.md §4.1) is in place for all errors: domain, validation
  (without input echo), unknown route, wrong method, internal error.
- A duplicate year+month gives `409 month_exists`. An unknown ID gives `404 month_not_found`.
  An invalid year or month gives `422 validation_error`.
- The `get_request_context` auth seam is added.
- Frontend: the API client maps error `code`s to `errors.<code>` i18n keys.
- UI: a month list page, and a "new month" form (year + month picker). Tapping a month opens its detail page.
- Tests: unit, integration and E2E (create, then see it in the list).
- Release: backend 0.2.0, frontend 0.2.0.

## 5. ⏳ Manage lines of a month

**Story:** As a user, I want to add, edit, delete and reorder income and expense lines, so that my
month shows my plan.

**Acceptance criteria**
- `budget_line` table and its migration with all constraints.
- `POST /months/{id}/lines`, `PATCH /lines/{id}`, `DELETE /lines/{id}`, `PUT /months/{id}/lines/order`.
- Rules: unique name per month, case-sensitive (`409 line_name_exists`), `planned_amount` 0–999,999,999,
  max 200 lines per month (`409 line_limit_reached`), the delete takes the month lock,
  position and reorder rules with row locks (ARCHITECTURE.md §3.3, §3.4), PATCH rules (§4).
- UI: income and expense lines in one ordered list. Add/edit in a form. Delete asks for
  confirmation in an in-app dialog. Reorder with up/down buttons (they work on touch screens and
  with the keyboard).
- Amounts are shown and entered as whole forints: `utils/money.ts` with `formatHuf` and
  `parseHuf` (ARCHITECTURE.md §6, including the no-break space rules).
- Tests: unit (also money utils), integration and E2E.
- Release: backend 0.3.0, frontend 0.3.0.

## 6. ⏳ Month summary

**Story:** As a user, I want to see my total income, planned expenses and money left over, so that
I know if my plan fits my income.

**Acceptance criteria**
- `domain` function for the summary (ARCHITECTURE.md §3.2). Here `spent` is 0 because payments come later.
- `GET /months/{id}` returns `summary`.
- UI: a summary card at the top of the month page. A negative "left over" is shown in red.
- Tests: unit (pure function, edge cases), integration and E2E.
- Release: backend 0.4.0, frontend 0.4.0.

## 7. ⏳ Payments on a line and automatic status

**Story:** As a user, I want to record what I really paid on an expense line, so that I can see
what is done, partial or over budget.

**Acceptance criteria**
- `payment` table and its migration with all constraints.
- `GET/POST /lines/{id}/payments`, `PATCH/DELETE /payments/{id}`.
- Rules: payments only on expense lines (`409 payment_on_income_line`). Amount 1–999,999,999,
  max 500 payments per line (`409 payment_limit_reached`) (ARCHITECTURE.md §2.2). A kind change with payments is blocked (`409 line_has_payments`).
- `spent` and `status` on each line (ARCHITECTURE.md §3.1). The summary includes `spent` and `actual_left_over`.
- UI: tap a line to see and add payments (amount, date with today as the default, note). Each
  line shows a status badge (colour + text, not only colour).
- UI: when you delete an expense line that has payments, the confirmation dialog warns that its
  payments are deleted too.
- Tests: unit (status function), integration and E2E.
- Release: backend 0.5.0, frontend 0.5.0.

## 8. ⏳ Create a month by copying another month

**Story:** As a user, I want a new month to start with all lines of a previous month, so that I
don't type my plan again every month.

**Acceptance criteria**
- `POST /months` accepts `copy_from_month_id`. It copies all lines (kind, name, planned amount,
  position), but no payments, in one transaction.
- An unknown source gives `404`.
- UI: the "new month" form preselects the latest month (the newest year + month, not the newest
  created) as the source. The user can choose "empty" instead. If no month exists, "empty" is the
  only option.
- Tests: integration (the copy is complete and has no payments; rollback on error) and E2E.
- Release: backend 0.6.0, frontend 0.6.0.

## 9. ⏳ Delete a month

**Story:** As a user, I want to delete a month I created by mistake, so that my list stays clean.

**Acceptance criteria**
- `DELETE /months/{id}` deletes the month, its lines and its payments (cascade, one transaction).
- UI: a delete action that asks for confirmation in an in-app dialog and shows the month name.
- Tests: integration (cascade) and E2E.
- Release: backend 0.7.0, frontend 0.7.0.

---

## 🧊 Icebox

These ideas are not planned yet. Before one is planned, it gets acceptance criteria and a priority.

- Bank accounts per line (managed list, totals per account)
- Categories for lines (grouping, subtotals)
- Expense chart (for example a donut by category)
- CSV import of old months
- Month lock (read-only closed months)
- Authentication and multiple users (uses the auth seam, ARCHITECTURE.md §5.2)
- English UI (`en` locale)
- Multi-currency
- Received payments for income lines
- Production deployment (production images, reverse proxy, TLS)
- Database backup and restore (`pg_dump`). The data is personal, so this is a candidate for an
  early priority.
