# AGENTS.md — Working Agreement

These are the rules for the AI agent, the code and the project. Every task must follow them.
If a rule is not clear, or two rules conflict, the agent stops and asks the user.

---

## 1. Purpose

Budget Planner is a mobile-first, responsive web app for monthly personal budgets.
It replaces a spreadsheet: income lines, planned expense lines (recurring and one-off),
spent amounts, the bank used, and "money left over" (income minus expenses).

- Frontend: Vite + Vue 3 + Pinia + Tailwind CSS (TypeScript).
- Backend: FastAPI (Python 3.13).
- Database: PostgreSQL.
- Runtime: Docker Compose.

The domain model and the API come from the architecture task, not from this file.

---

## 2. Communication

- The agent talks to the user in **English**, with **simple words and short sentences**, but uses
  correct technical terms. The user is still learning English.
- If the user asks, the agent explains the topic or question in **Hungarian** too.
- **Code is English only:** names, comments, docstrings, log messages, error messages and commit
  messages.
- **UI text is Hungarian**, but it lives only in the vue-i18n locale files
  (`frontend/src/i18n/locales/hu.json`). Code uses English keys. There are no hard-coded UI strings
  in components.
- **Docs are English only, in simple sentences:** AGENTS.md, TASKS.md, backlog, changelogs and README.
- At the start and end of each task, the agent briefly explains in Agile terms **why this task
  comes now and why the steps are in this order** (see §15).

---

## 3. Agent workflow

1. **Plan first, code later.** Think it through, write the plan into `TASKS.md`, then build.
2. **One task at a time.** One story or feature per `TASKS.md`. Do not start the next task before
   the current one is done.
3. **Minimal scope (YAGNI).** Build only what the user asked for. Do not add extra features,
   options or "nice to have" code. Ideas go to the backlog, not into the code.
4. **Simplest working solution.** Prefer simple, readable code over clever code.
5. **Check facts.** Before adding or using a library, check its current docs (Context7 or the
   official docs). Use the latest stable version that is compatible with the rest of the stack.
6. **Git: generate commands only.** The agent never runs `git commit`, `git push`, `gh pr merge`
   or any other command that changes git history or GitHub state. It prints the exact commands,
   and the user runs them. Read-only commands (`git status`, `git diff`, `git log`) are allowed.
7. **Never touch secrets.** The agent never reads, prints or commits `.env` values. When a config
   key changes, the agent updates `.env.example` and tells the user which key to add to `.env`.
8. **Independent review.** The agent runs an **independent sub-agent** for a quality and security
   review after **every backend step** (this includes the backend code the user writes) and
   **once after the frontend steps** of a task (see §3.2). It runs once more for the whole task
   before the PR. Real findings are fixed before the next step.

### 3.1 TASKS.md lifecycle

1. At the start of a task, the agent creates `TASKS.md` in the repo root (template in §16).
2. Steps are **atomic**: one small, testable change each, with enough detail to do them in order.
3. The agent ticks off each step when it is done.
4. When the task is done, the agent moves the file to
   `docs/tasks/archive/<task-name>-tasks.md` (kebab-case, for example `budget-api-tasks.md`).
   Only one `TASKS.md` exists in the repo root at a time.

### 3.2 Step cadence

- **Backend:** one atomic step at a time. After each step: checks (ruff, ty, pytest) →
  review sub-agent → commit command → **wait for the user**.
- **Frontend:** the frontend is **100% written by the agent**. The agent does all frontend steps
  of a `TASKS.md` in one go. Then it runs the frontend checks (lint, `vue-tsc` type check, Vitest,
  build, Playwright) and the review sub-agent, and gives the commit command(s).

---

## 4. Backend collaboration protocol (TDD)

The user writes the backend code to practise. The agent is designer, test writer, mentor and
reviewer.

1. **Design:** the agent explains the step: its goal, the files, the function signatures, and why.
2. **Red:** the agent writes the **failing pytest tests** first, plus short hints.
3. **Green:** the **user** writes the implementation until the tests pass.
4. **Refactor + review:** the agent reviews the code: correctness, PEP 8/PEP 20, DRY, SRP,
   typing, security. Then the review sub-agent runs. The user fixes the findings, with help if needed.
5. The agent does **not** write backend production code, unless the user asks for it explicitly.

Who writes what in the backend:

| File type | Owner |
|---|---|
| Tests and test fixtures (`conftest.py`) | agent |
| Routers, services, repositories | user |
| ORM models, Pydantic schemas | user (the agent gives the design) |
| Alembic migrations | user generates, both review (the agent explains each change) |
| Infra and tool config (Dockerfile, Compose, DB init script, CI, `pyproject.toml` tool settings, `alembic.ini`, `migrations/env.py`) | agent |
| Application code in `core/` (settings, DB session, errors, request context) and `main.py` | user (the agent gives the design) |

The full table is in docs/ARCHITECTURE.md §5.3.

---

## 5. Tech stack

Exact versions are pinned by lock files (`uv.lock`, `package-lock.json`), not in this file.

| Area | Choice |
|---|---|
| Python | 3.13, managed with **uv** |
| API | FastAPI, Pydantic v2 |
| DB access | SQLAlchemy 2.0 **async** + asyncpg |
| Migrations | Alembic |
| Config | pydantic-settings (reads `.env` with python-dotenv) |
| Python quality | ruff (lint + format), ty (type check) |
| Python tests | pytest, pytest-asyncio, pytest-cov, httpx (async test client) |
| Frontend | Vite, Vue 3 (`<script setup>`, Composition API), TypeScript (strict), Pinia, Vue Router |
| UI text | vue-i18n (`hu` default and fallback locale) |
| Styling | Tailwind CSS v4 via `@tailwindcss/vite` (mobile-first) |
| Frontend tests | Vitest, Vue Test Utils, Playwright (E2E) |
| Node | active LTS, npm |
| Database | PostgreSQL (latest stable) |
| Runtime | Docker Compose with named volumes (see §5.1) |
| Security scan | Trivy (filesystem + images), gitleaks (secrets) |
| CI | GitHub Actions |

### 5.1 Development environment

- macOS + Visual Studio Code.
- **Everything runs in Docker Compose:** db, backend and frontend. The source code is
  bind-mounted, and the backend and frontend use **hot reload**. DB data lives in a **named volume**.
- The local `.venv` (uv) and `node_modules` exist **only for VS Code tooling** (IntelliSense,
  ruff, ty, pre-commit). The app does not run from them.
- Tests that need the database run against the PostgreSQL test DB in Compose.

---

## 6. Monorepo layout

```text
budget-planner/
├── AGENTS.md            # this file
├── CLAUDE.md            # imports AGENTS.md for Claude Code
├── TASKS.md             # only while a task is active
├── LICENSE              # Apache-2.0
├── .env.example         # all keys, empty or dummy values
├── docker-compose.yml
├── backend/             # FastAPI app, own version + CHANGELOG.md
├── frontend/            # Vue app, own version + CHANGELOG.md
├── docs/
│   ├── ARCHITECTURE.md  # domain model, API, structure, decision log
│   ├── BACKLOG.md       # user stories
│   └── tasks/archive/   # finished TASKS.md files
├── .github/workflows/   # CI
└── source/              # private input files — NEVER committed (git-ignored)
```

The inner structure of `backend/` and `frontend/` is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## 7. Python coding rules

- **PEP 8** (enforced by ruff) and **PEP 20** (the Zen of Python): explicit, simple, readable.
- **DRY:** no copy-paste logic. Shared logic goes into one function or module.
- **Single Responsibility:** one function, class or module does one job.
- **Layers** (each layer only calls the layer below it):
  `api` (routers: HTTP only) → `services` (business rules) → `repositories` (DB queries) → `models` (ORM).
  - Pydantic schemas (API input/output) are **separate** from ORM models.
  - No business logic in routers. No SQL in services.
- **Type hints everywhere.** `ty` must report no errors. Do not use `Any` without a reason.
- **Async all the way:** async routes, async sessions, no blocking calls in async code.
- **Dependencies via FastAPI `Depends`:** DB session, settings and (later) the current user.
  No global mutable state.
- **Errors:** raise domain exceptions in services and map them to HTTP errors in one place.
  Never return stack traces or internal details to the client.
- Short English docstrings on modules, classes and functions whose purpose is not obvious from the name.
- ruff and ty must be clean before every commit.

---

## 8. Frontend coding rules

- **Mobile-first:** design for small screens first, then add `sm:`/`md:`/`lg:` styles.
- TypeScript **strict**. No `any` without a reason.
- Vue 3 `<script setup lang="ts">` single-file components. Small components with one job each.
- **Pinia** stores hold app state. All API calls go through one API client module, not through components.
- Accessibility: semantic HTML, labels for inputs, keyboard support, enough color contrast.
- No secrets in frontend code. Only `VITE_*` public config.
- **i18n:** every UI text goes through vue-i18n (`t('some.key')`) with English keys. API error
  `code`s map to `errors.<code>` keys.
- Show money with HUF formatting (`Intl.NumberFormat('hu-HU', ...)`). Amounts are whole forints
  (integers). Never calculate money with floats.

---

## 9. Testing rules

- **Test every feature.** No feature is done without tests.
- **Backend:** TDD (§4). Coverage **≥ 90%** (CI fails below this). Integration tests run against a
  real **PostgreSQL test database** in Docker (not SQLite). Each test is isolated (transaction
  rollback or a clean DB).
- **Frontend:** Vitest + Vue Test Utils for stores, the API client and components.
- **E2E:** Playwright on a **mobile** and a **desktop** viewport for the main user flows.
- **Bug fix = failing test first**, then the fix.
- Tests are part of the same step as the code. They are never added "later".

---

## 10. Security and data integrity

Security, data security and data integrity are the top priorities.

- **Secrets:** `.env` is never committed. `.env.example` has the **same keys with empty or dummy
  values**. When a key is added or removed, both files are updated in the same step.
- **Private data:** `source/` and any real personal financial data are never committed.
  **Never copy real values from `source/`** (names, account numbers, amounts) into code, tests,
  seed data, the backlog or docs. All examples use fake, anonymised data. gitleaks finds secrets,
  but not personal data, so this is a human and agent rule.
- **Docker images:** a `.dockerignore` excludes `.env*`, `source/`, `.git` and local tool folders,
  so they never get into an image.
- **Input validation:** every API input is validated by Pydantic (types, ranges, lengths).
- **SQL:** only the SQLAlchemy ORM/Core with bound parameters. Never build SQL with string formatting.
- **Money:** never a float. Amounts are whole forints: `BIGINT` in the DB, `int` in Python,
  integer `number` in TypeScript (see docs/ARCHITECTURE.md §2.2).
- **DB constraints:** NOT NULL, foreign keys, unique and CHECK constraints protect integrity in
  the DB, not only in Python.
- **Transactions:** each write use case runs in one transaction. It commits fully or rolls back fully.
- **Time:** store UTC, timezone-aware datetimes.
- **Logs:** no secrets and no personal financial details in logs.
- **CORS:** allow only the known frontend origin(s).
- **Containers:** run as a non-root user and use minimal base images. Do not publish the DB port.
  If it is needed for development, bind it to `127.0.0.1` only.
- **Least privilege:** the app's DB user has only the rights it needs.
- **Scans:**
  - **Trivy `fs`** (`--scanners vuln,secret,misconfig`) scans dependencies (`uv.lock`,
    `package-lock.json`), secrets and config files. It **replaces pip-audit and npm audit**,
    so do not add those tools.
  - **Trivy `image`** scans every Docker image.
  - **CRITICAL** findings **block** the build and the release.
  - **HIGH** findings are warnings. They are fixed in the next task.
  - **gitleaks** runs in pre-commit and in CI.

### 10.1 Authentication readiness

There is no authentication in the first versions. To add it later without a big refactor:

- Request context (for example, the current user) comes from **one FastAPI dependency**.
- All data access goes through **services and repositories**, never directly from routers.
- Later, auth means one new dependency plus a migration that adds an owner column.

---

## 11. Configuration

- All settings live in one `Settings` class (pydantic-settings, with `env_file=".env"`). It reads
  environment variables first, then `.env` (python-dotenv). In containers, the values come from
  Compose environment variables.
- Passwords and keys use `SecretStr`.
- If a required setting is missing or invalid, the app **fails at startup**.
- Docker Compose passes values from `.env`. Values are never hard-coded in compose files or code.

---

## 12. Database migrations

- **Every** change to the DB model has an **Alembic migration** in the same step.
- Autogenerate is only a draft: always read and fix the generated script.
- Every migration has a working `upgrade()` **and** `downgrade()`.
- Never edit a migration that is already merged to `main`. Create a new one.
- Data migrations must keep existing data correct. They are tested.
- CI checks it: `upgrade head` on an empty DB, then `downgrade base`, then `upgrade head` again,
  and it confirms that the models and the migrations match (no missing migration).

---

## 13. Versioning and release notes

- **SemVer** (`MAJOR.MINOR.PATCH`). Backend and frontend have **separate versions**, and both
  start at `0.1.0`.
  - Backend version: `backend/pyproject.toml`. Frontend version: `frontend/package.json`.
- **Release notes:** `backend/CHANGELOG.md` and `frontend/CHANGELOG.md` in
  [Keep a Changelog](https://keepachangelog.com/) format (Added, Changed, Fixed, Security, ...).
  - Every task adds its changes under `## [Unreleased]`.
  - A release moves them under the new version with the date.
- A DB migration is always named in the backend changelog.
- **Git tags:** `backend-vX.Y.Z` and `frontend-vX.Y.Z`. Each tag also gets a GitHub Release
  (`gh release create`) with the changelog text.
- A release is not allowed while there is a CRITICAL Trivy finding.

---

## 14. Git workflow

- **GitHub Flow.** `main` is protected: no direct push, no force push, no deletion, PR required,
  CI checks required. The rules apply to admins too.
- **One branch per task:** `<type>/<short-name>`, for example `feat/budget-api` or `chore/ci`.
- **Conventional Commits:** `<type>(<scope>): <summary>`
  - types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `build`
  - scopes: `backend`, `frontend`, `infra`, `docs`
  - example: `feat(backend): add budget month model`
- PRs are **squash merged**. The PR title follows Conventional Commits.
- The agent prepares the commands (`git add`, `git commit`, `git push`, `gh pr create`, ...).
  **The user runs them.**
- **pre-commit hooks:** ruff (lint + format), ty (a local hook: `uv run ty check`, because it
  needs the project venv), gitleaks. Never skip them (`--no-verify`).

### 14.1 CI and quality gates (GitHub Actions)

These are required status checks on every PR:

- Backend: ruff check, ruff format check, ty, pytest with coverage ≥ 90%, Alembic migration check.
- Frontend: lint, type check, Vitest, production build, Playwright E2E.
- Security: gitleaks, Trivy `fs`, Trivy `image` (CRITICAL fails the run).

CI hardening (the repo is public):

- Pin third-party actions to a full commit SHA.
- Set minimal `permissions:` (default `contents: read`).
- Never use `pull_request_target`. Never print secrets in CI logs.

---

## 15. Agile process (light Scrum)

- **Backlog:** `docs/BACKLOG.md`. Each item is a user story:
  `As a <user>, I want <goal>, so that <benefit>.` It has acceptance criteria and a priority.
- **Flow:** one story → one `TASKS.md` → one branch → one PR → one release (when it changes a package).
- **Order:** the highest priority story that is "ready" comes first. The agent briefly explains
  what risk it removes and which story it unblocks.
- **Review + retro:** at the end of each task, the archived tasks file gets a short section:
  what was delivered, what went well, and what to improve.

### 15.1 Definition of Ready

A story is ready when it has clear acceptance criteria, no open questions, and fits into one task.

### 15.2 Definition of Done

- [ ] All acceptance criteria are met.
- [ ] Tests are written and pass. Backend coverage is ≥ 90%.
- [ ] ruff, ty, frontend lint and type check are clean.
- [ ] The review sub-agent found no open issues.
- [ ] Migrations exist and are tested (if the model changed).
- [ ] `.env.example` is in sync (if config changed).
- [ ] The CHANGELOG(s) are updated.
- [ ] No CRITICAL Trivy findings. No leaked secrets.
- [ ] Docs are updated (if behavior or setup changed).
- [ ] `TASKS.md` is archived and has a review/retro note.
- [ ] The user has the commit, push and PR commands.

---

## 16. TASKS.md template

```markdown
# TASKS: <task-name>

**Story:** As a <user>, I want <goal>, so that <benefit>.
**Why now (Agile):** <one or two sentences>
**Branch:** <type>/<short-name>
**Versions:** backend <x.y.z → x.y.z> / frontend <x.y.z → x.y.z>

## Steps
- [ ] 1. <atomic step: goal, files, tests, who writes it (agent / user)>
- [ ] 2. ...

## Acceptance criteria
- ...

## Review / Retro (filled in at the end)
- Delivered:
- Went well:
- To improve:
```
