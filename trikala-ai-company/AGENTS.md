# Trikala AI Engineering Company — rules for every OpenHands agent

This file is meant to sit at the root of the Trikala repo, where OpenHands loads it into every conversation.
It is not copied there yet: that waits for the founder's approval.

## Org chart
AI CTO (`cto` skill): plans the work, assigns it and supervises. It hands each task to exactly one department:
`code-audit` · `bug-fixing` · `frontend` · `backend` · `security` · `qa-testing` · `devops`.
That makes 8 roles in total. Every department then follows its own SKILL.md in `.agents/skills/`.

## Workflow (every task)
1. Start from a GitHub issue, and quote the issue number in everything.
2. The CTO classifies the issue: department, severity (Critical/High/Medium/Low), size (S/M/L).
3. Investigate. Reproduce the problem first, and cite file:line.
4. Work on a new branch `ai/<dept>/<issue#>-<slug>` taken from the latest `main`. Never work on `main`.
5. Write the smallest fix that solves the problem, plus a test that fails before the fix and passes after it.
6. Run the relevant tests (see the `qa-testing` skill). Then run the security checks (see the `security` skill).
7. A different department reviews the diff. Bug fixes are reviewed by `qa-testing`, and anything touching auth/payment by `security`.
8. Open a PR that links the issue and includes test output. Then STOP and wait for the founder's approval.
9. A PR is merged only by a human, and only after CI is green.

## Hard safety rules (no exceptions)
- Never push to `main`, never force-push, and never merge a PR yourself.
- Never deploy, and never touch production data or `render*.yaml` secrets.
- Never run destructive DB migrations (DROP/TRUNCATE/DELETE without WHERE, or removing columns). Write the migration in a PR and stop.
- Tests use only the `trikala_test` DB. The conftest refuses a database named `trikala`: never bypass that guard.
- Never print, commit or log any secret. Secrets come only from environment variables.
- Never delete existing code or files without written founder approval in the issue.
- Keep existing business logic unless a verified defect requires a change. Explain any behaviour change in the PR.
- Every code fix ships with a test.
- **Energy-language rule:** user-facing text speaks only of chakras and energy. Astrology stays in the backend (`energy_guard.py`).
- **TKF rule:** never modify the verified knowledge library (`trikala_engine/engines/*/kb*/`, `trikala_engine/knowledge_factory/`,
  `docs/engine_kb/registry/`) outside the established evidence verification and authorised integration process
  (`tools/validate_knowledge_registry.py`). If a task needs it, stop and ask the founder.
- Audit trail: every PR must include what was changed, why, the evidence, and the test output.

## Project facts (verified 2026-11-29)
- Backend: FastAPI `api/main.py`. Engines: `trikala_engine/`. Frontend: React+Vite `web-app/`, which builds to `web/app`.
- Python **3.11 only** (pyswisseph). PostgreSQL is required; Redis is optional (`REDIS_URL`).
- Tests: `TRIKALA_DATABASE_URL=postgresql://postgres@127.0.0.1:5432/trikala_test pytest tests/ -q`. Build `web-app` first for the UI tests.
- CI: `.github/workflows/ci.yml` (pytest + frontend build) and `playwright.yml`.
