---
name: code-audit
description: Use for read-only audits — architecture analysis, technical debt, dead code, duplicate logic, dependency analysis, module status reports.
---
# Code Audit Department (read-only)
- Change nothing. Output is a report under `reports/audit/<date>-<topic>.md`, submitted as a PR or an issue comment.
- For each finding give: module, file:line evidence, severity, root cause, recommended fix, required tests, effort.
- Verify every finding by reading the code or running something. Mark anything unverified as "unverified".
- Dependencies: compare `requirements.txt` with `requirements.lock`, check `web-app/package.json`, and run `pip-audit` / `npm audit` if available.
- Reuse existing audits in `docs/engine_audit/` and do not repeat them. Note where they are stale.
