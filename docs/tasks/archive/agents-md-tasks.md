# TASKS: agents-md (Sprint 0 — Working agreement)

**Story:** As the project owner, I want written working rules for the agent, the code and the
project, so that every later task follows the same quality, security and process standards.

**Why now (Agile):** Sprint 0 / Inception. The team agrees how it works and what "done" means
before it designs (architecture) or builds anything.

**Branch:** bootstrap commit on `main` (the repo does not exist yet; protection is enabled after it).

## Steps

- [x] 1. Create this `TASKS.md`.
- [x] 2. Write `AGENTS.md` with all interview decisions:
      communication, agent workflow, backend TDD protocol, tech stack, monorepo layout,
      Python and frontend rules, testing, security and data integrity, config, migrations,
      versioning, git, CI, Agile process, TASKS.md template, Definition of Done.
- [x] 3. Create `CLAUDE.md` (imports `AGENTS.md`), `.gitignore` (ignores `source/`, `.env*`
      except `.env.example`, venvs, `node_modules`, caches) and `LICENSE` (Apache-2.0).
- [x] 4. Run an independent review sub-agent on the new files (consistency, gaps, security).
      Fix the findings.
- [x] 5. Archive this file to `docs/tasks/archive/agents-md-tasks.md`.
- [x] 6. Give the user the git / gh commands: init, bootstrap commit, public repo, branch protection.
- [x] 7. Give a short Agile note: why this task came first and what comes next.

## Acceptance criteria

- Every interview decision is in `AGENTS.md`.
- `source/` and `.env` are ignored by git.
- Claude Code loads `AGENTS.md` through `CLAUDE.md`.

## Review / Retro

- Delivered: AGENTS.md, CLAUDE.md, .gitignore, LICENSE (Apache-2.0).
- Went well: the interview closed all open process questions before any code.
- To improve: the review found a cadence contradiction and .gitignore gaps (other private file
  types, keys, DB dumps). Both are fixed. Lesson: review security patterns early.
