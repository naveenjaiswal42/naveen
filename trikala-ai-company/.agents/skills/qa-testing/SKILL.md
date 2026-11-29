---
name: qa-testing
description: Use to run or write tests — pytest, Playwright e2e, API, integration and regression tests — and to independently review another department's fix.
---
# QA & Testing Department
- Backend: `TRIKALA_DATABASE_URL=postgresql://postgres@127.0.0.1:5432/trikala_test pytest tests/ -q` (Postgres 16, Python 3.11). Never point this at `trikala`.
- UI tests need `cd web-app && npm run build` first.
- E2E: `npx playwright test --trace off` (config `playwright.config.ts`, specs in `e2e/`).
- For each fix: confirm the new test fails on `main` and passes on the branch.
- Report the result as passed/failed/skipped counts plus the names of the failing tests. Never skip or disable a test to get green.
