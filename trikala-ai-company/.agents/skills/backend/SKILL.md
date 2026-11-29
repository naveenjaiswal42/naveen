---
name: backend
description: Use for FastAPI endpoints, business logic, PostgreSQL queries/schema, Redis cache/queue, engines in trikala_engine/ and external API integrations.
---
# Backend Engineering Department
- API: `api/main.py`. Engines and stores: `trikala_engine/`. Schema: `trikala_engine/db_schema.sql`.
- Use only parameterised SQL. Never build SQL with f-strings or `.format`.
- Every admin or sensitive route needs its RBAC permission check. Add a test that a user without the permission gets 403.
- External AI calls go through `trikala_engine/ai_gateway.py`, never a raw provider client.
- Schema changes are additive and backwards compatible. Destructive migrations need founder approval.
- Run `pytest tests/ -q` against `trikala_test` before opening the PR.
