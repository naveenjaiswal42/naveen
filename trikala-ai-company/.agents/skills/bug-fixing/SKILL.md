---
name: bug-fixing
description: Use when an issue reports a bug, error, crash, wrong output or failing test and the root cause must be found and fixed.
---
# Bug Fixing Department
1. Reproduce the bug first with a failing test (pytest or Playwright). No reproduction means no fix: ask for more information.
2. Find the root cause and write it down in the PR. Fix the cause, not the symptom.
3. Make the smallest diff possible, with no drive-by refactors.
4. Add a regression test, then run that module's tests plus the tests around it.
5. If the fix changes user-visible behaviour or business logic, flag it for the founder.
