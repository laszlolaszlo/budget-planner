# TASKS: architecture

**Story:** As the project owner, I want a documented architecture and a prioritized backlog,
so that every next story is "ready" and built on the right data model.

**Why now (Agile):** A wrong data model is the biggest risk. It is expensive to fix later,
because every feature depends on it. This task removes that risk with docs only (no code), and it
makes the first stories ready (Definition of Ready). Order of steps: first the TASKS.md, then the
architecture, because the backlog stories are built on it. Then the AGENTS.md update, then the
review, then the archive and the commands.

**Branch:** `docs/architecture`
**Versions:** no change (no package code yet)

## Steps

- [x] 1. Create this `TASKS.md`. *(agent)*
- [x] 2. Write `docs/ARCHITECTURE.md`. *(agent)*
      - System context and containers: browser → frontend → backend `/api/v1` → PostgreSQL;
        Compose services; named volume.
      - Domain model with a Mermaid ERD: `budget_month`, `budget_line`, `payment`, with all
        DB constraints (UUID ids, `UNIQUE(year, month)`, `CHECK month 1–12`, `UNIQUE(month_id, name)`,
        `planned_amount >= 0`, `payment.amount > 0`, FKs `ON DELETE CASCADE`, BIGINT forints).
      - Business rules: line status (`open` / `partial` / `done` / `over`, expense lines only),
        month summary (income, planned, spent, planned left over, actual left over),
        copy month (all lines, no payments), payments only on expense lines.
      - REST API outline (`/api/v1`): health, months, lines, line order, payments;
        one error format; status codes.
      - Backend folder structure (`backend/src/budget_planner/`: `api/v1`, `schemas`, `services`,
        `repositories`, `models`, `domain`, `core`; `migrations/`; `tests/unit`, `tests/integration`).
      - Frontend folder structure (`src/`: `api/`, `stores/`, `views/`, `components/`, `router/`,
        `i18n/`, `utils/money.ts`).
      - Auth-ready seam: `get_request_context` dependency; later an `owner_id` migration.
      - Decision log: each decision with a short reason. This includes "Alembic, not
        Liquibase": autogenerate from the models, `alembic check` drift detection, no JVM,
        and the Liquibase 5.0+ FSL license.
      - A short Liquibase → Alembic concept map (changeSet ↔ revision,
        DATABASECHANGELOG ↔ alembic_version, update ↔ upgrade head, rollback ↔ downgrade).
- [x] 3. Write `docs/BACKLOG.md`: user stories with acceptance criteria and priority. *(agent)*
      1. Walking skeleton – backend + infra
      2. Walking skeleton – frontend
      3. CI pipeline + required checks → release 0.1.0 of both
      4. Create and list months
      5. Manage lines (add / edit / delete / reorder)
      6. Month summary
      7. Payments on a line + automatic status
      8. Create a month by copying a previous month
      9. Delete a month
      - Icebox: bank accounts, categories, chart, CSV import, month lock, auth, English UI,
        multi-currency, received payments for income lines, production deployment,
        DB backup and restore
- [x] 4. Update `AGENTS.md`: §2 and §8 (UI text lives in vue-i18n locale files, English keys,
      `hu` default), §5 (add Vue Router and vue-i18n). *(agent)*
- [x] 5. Run the review sub-agent on the docs: consistency with AGENTS.md and the interview,
      gaps, security, no real data from `source/`. Fix the findings. *(agent)*
- [x] 6. Archive this file to `docs/tasks/archive/architecture-tasks.md` with a retro note. *(agent)*
- [x] 7. Give the commands: commit, push, `gh pr create`, squash merge. *(agent prepares, user runs)*

## Acceptance criteria

- Every interview decision is in `docs/ARCHITECTURE.md` or `docs/BACKLOG.md`.
- The Mermaid ERD renders on GitHub.
- No real names, account numbers or amounts from `source/` in `docs/`.
- Every backlog story has clear acceptance criteria and fits into one task.

## Review / Retro (filled in at the end)

- Delivered: docs/ARCHITECTURE.md (system overview, ERD, rules, API, structure, decision log,
  Liquibase → Alembic map), docs/BACKLOG.md (9 stories + icebox), AGENTS.md update (i18n,
  Vue Router, money, structure links).
- Went well: the interview settled all domain questions. Liquibase vs Alembic was decided with
  clear reasons.
- To improve: the first draft missed DB role grants, row locks for check-then-act rules, a
  complete list of error codes, PATCH null rules and async SQLAlchemy traps. The review found
  them, and they are fixed. Lesson: for each business rule, also write down its concurrency and
  its error case.

## Follow-up: PR #1 review fixes

Review by GitHub Copilot and Codex. All 4 findings were checked and are correct.

- [x] 1. Codex: a line delete must take the month lock, or a reorder can pass with a stale list.
      → §3.4: "delete line" is added to the month lock.
- [x] 2. Copilot: totals can go above the JavaScript safe integer limit.
      → §2.2 limits: amount ≤ 999,999,999 HUF, ≤ 200 lines per month, ≤ 500 payments per line
        (DB CHECK + service checks under the locks, new codes `line_limit_reached`,
        `payment_limit_reached`, decision D20). BACKLOG stories 5 and 7 are updated.
- [x] 3. Copilot: grant changes do not need a new volume.
      → §1.1: apply them with versioned admin SQL. `down -v` is only for disposable data.
- [x] 4. Copilot: `passive_deletes=True` alone fails for loaded children.
      → §5.1: `cascade="all, delete-orphan", passive_deletes=True`.

Lesson: for every limit, also check the **totals**, not only single values.
