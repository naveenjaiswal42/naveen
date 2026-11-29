# Trikala AI IT Company: Phase 1 report (29 Nov 2026)

Scope: points A–E of the "first execution priority". **No Trikala source code was changed.**
Every finding below was verified by reading the code or running something. Items marked ✅ were re-checked by hand.

---

## 1. Installation report

| Step | Result |
|---|---|
| Target machine | ⚠️ **No Windows PC is connected to this session.** Everything ran in a Linux cloud container (4 CPU, 15 GB RAM, 60 GB free), which is **temporary**. |
| Docker | Docker Engine 29.9.3: started and working |
| Python / Git / Node | Python 3.11 + 3.13, Git, Node 22: present |
| Official repo | `github.com/OpenHands/OpenHands` cloned (commit `1e738f7`, 28 Nov 2026). The product is now named **Agent Canvas** |
| Install method | Official "Option 2: Docker sandbox", image `ghcr.io/openhands/agent-canvas:1.46.0`. No forks, no third-party scripts |
| UI | ✅ `http://localhost:8000/canvas` → 200, page title "OpenHands" (screenshot taken) |
| Backend | ✅ `/alive` → `{"status":"ok"}` |
| LLM | ❌ **Not configured.** There is no API key and none was hardcoded. You need to choose a provider and enter the key yourself in the UI (Settings → LLM) |

### Commands for your Windows PC (from the official `README.windows.md`)
Prerequisite: Docker Desktop for Windows. In PowerShell:
```powershell
docker pull ghcr.io/openhands/agent-canvas:1.46.0
$env:PROJECTS_PATH = Join-Path $HOME "projects"
New-Item -ItemType Directory -Force -Path $env:PROJECTS_PATH, (Join-Path $env:USERPROFILE ".openhands") | Out-Null
docker run -it --rm `
  -p 127.0.0.1:8000:8000 `
  -e AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true `
  -v "$($env:USERPROFILE)\.openhands:/home/openhands/.openhands" `
  -v "$($env:PROJECTS_PATH):/projects" `
  ghcr.io/openhands/agent-canvas:1.46.0
```
Then `git clone` Trikala into `%USERPROFILE%\projects\trikala` and open http://localhost:8000/canvas.
Keep the port bound to 127.0.0.1 only. Do not expose it on the LAN or internet.

## 2. Configuration report
- Config files: `trikala-ai-company/AGENTS.md` (shared workflow + hard safety rules) and `.agents/skills/<dept>/SKILL.md` (8 roles).
- ✅ All 9 files were loaded by OpenHands' own SDK loader (`load_project_skills`): `agents`, `cto`, `code-audit`, `bug-fixing`, `frontend`, `backend`, `security`, `qa-testing`, `devops`.
- **Not yet copied into the Trikala repo.** To activate them, copy the folder into Trikala's root through a PR (needs your approval).

## 3. GitHub integration report
- ✅ This session can read and write `naveenjaiswal42/trikala` (clone, CI status read).
- OpenHands itself does not have GitHub access yet. On your machine: Settings → Integrations → GitHub, using a **fine-grained PAT** limited to the `trikala` repo (Contents: R/W, Pull requests: R/W, Issues: R/W). Do not give it admin rights.
- **Must do on GitHub:** turn on branch protection for `main`: require a PR, 1 approval, CI green, and no force-push. The "never push to main" rule is enforced only by this setting. AGENTS.md alone can't enforce it.

## 4. Eight-department configuration
| Role | Skill | Writes code? | Key restriction |
|---|---|---|---|
| AI CTO | `cto` | No | Triage and assign only; never merges |
| Code Audit | `code-audit` | No (reports only) | Read-only |
| Bug Fixing | `bug-fixing` | Yes | Failing test first, minimal diff |
| Frontend | `frontend` | Yes | Energy-language rule, 375px check |
| Backend | `backend` | Yes | Parameterised SQL, RBAC test, AI calls via `ai_gateway` |
| Security | `security` | Review | Mandatory reviewer for auth/payment/PII |
| QA & Testing | `qa-testing` | Tests | Only `trikala_test` DB; never skip a test |
| DevOps | `devops` | CI/Docker via PR | Never deploys |

TKF special rule: AGENTS.md forbids agents from changing `engines/*/kb*/`, `knowledge_factory/` and `docs/engine_kb/registry/`.

## 5. Master audit: top findings (priority order)

| # | Sev | Module | Finding | Evidence | Fix | Effort |
|---|---|---|---|---|---|---|
| 1 | **Critical*** | DevOps/Auth | ✅ `render.yaml` auto-deploys on every push with `TRIKALA_ENV=dev`, `DEMO_OTP=1` and `DEMO_UNLOCK=1`. The OTP is returned to the caller (`dev_code`), so **anyone can log in as any account** and all paid content is free. *Critical if real users are on this instance; `render.prod.yaml:4-5` says it was kept deliberately for demos.* | `render.yaml:20,30,59,63`; `api/auth.py:109` | Make `render.prod.yaml` the default; refuse to boot with demo flags on a public host | S |
| 2 | **High** | CI/Release | ✅ **CI on `main` is red** (the last 5 runs failed), yet Render auto-deploys anyway. Locally: **57 failed / 2773 passed / 14 skipped** | GitHub CI run #172; local pytest | Fix the tests (see section 7); deploy only after checks pass | M |
| 3 | **High** | Payment | ✅ Every `refund.*` webhook (including `refund.failed`) is treated as a completed refund: status flips, credit note is booked, access is revoked | `workflows/payment_events.py:198,232` | Act only on `refund.processed`; reverse on `refund.failed` | M |
| 4 | **High** | Payment | Recurring billing: the code assumes gateway idempotency that doesn't exist. A crash between charge and invoice leads to a second real charge. The lock is per-process | `billing_store.py:48,770,925`; `payments.py:146` | DB-level claim/advisory lock before charging | M |
| 5 | **High** | Data | `TRIKALA_WIPE_DEMO_DATA=1` makes boot delete `orders`, `order_items`, enrollments and certificates. It is guarded only by a marker key, and that key has already been renamed once | `render.yaml:49`; `store.py:340`; `main.py:571` | Remove the flag; make it a manual admin command with a backup first | S |
| 6 | **High** | Healing/AI | ✅ The healing LLM call is broken (`cli.messages(...)` instead of `.messages.create`, and no model). The error is swallowed, yet `capabilities()` reports it as available. The test mock hides this | `healing_generator.py:72`; `ai_gateway.py:55` | Correct the call; add `"healing"` to PURPOSES | S |
| 7 | **High** | Astrology | swisseph is not thread-safe, but the lock covers only the raw astro routes; aura/healing/couple compute charts without it. 7 astro routes have no rate limit | `main.py:139-150`; `api/astro.py:503-627` | Lock inside the adapter; add the rate limit | M |
| 8 | **High** | TKF | `kb_v3` is marked "protected / not wired", yet it is loaded at runtime. `validate_kb_v3.py` reports **420 errors** and isn't run in CI. Protection is detect-only (no CODEOWNERS) | `face/graha_v1/kb_loader.py:20` | Founder decision, then CODEOWNERS + a CI step | S–M |
| 9 | High | Privacy | Biometric scan photos are kept for 100 years (36500 days); legal review is pending (DPDP) | `render*.yaml` | Finite retention + legal sign-off | S |
| 10 | Medium | Security | X-Forwarded-For can be spoofed (`--forwarded-allow-ips=*`), which defeats per-IP limits | `Dockerfile:82` | Trust only Render's proxy | S |
| 11 | Medium | Payment | Finance role gets 403 on the refund route; a second partial refund is impossible; invoice numbers come from `COUNT(*)+1` and collide | `orders.py:172,181`; `billing_store.py:159` | `require_perm`, a DB sequence | S each |
| 12 | Medium | LMS | Live-class recordings are publicly fetchable without a signed URL | `admin/lms.py:785`; `media.py:76` | `mark_protected` | S |
| 13 | Medium | Security | Tokens in localStorage + a broad CSP (all of jsdelivr, `unsafe-inline`); report iframes have no `sandbox` | `shared/src/lib/api.js:5`; `Reports.jsx:249` | Nonce CSP, `sandbox` | S–L |
| 14 | Medium | DevOps | Container runs as root; images not pinned by digest; `redis` client missing from requirements; no SAST/dep-audit/secret-scan in CI | `Dockerfile`; `kv.py:48` | Harden + add CI gates | S–M |
| 15 | Medium | AI cost | Unknown models are priced at $0, so the budget cap under-counts; aura prose ignores the budget; premium PDF has no throttle | `aicost.py:12`; `aura_prose.py:297` | Fail-closed pricing, budget check | S–M |
| 16 | Medium | Frontend | No frontend unit tests; `e2e/example.spec.ts` is boilerplate (it tests playwright.dev) | `web-app/package.json` | Vitest + real Playwright smoke tests | M |
| 17 | Low | Tests | The test suite writes `data/graha_v1_*.json` into the repo, and these files are not in `.gitignore` | `data/` after a test run | gitignore / tmp dir | S |

Things done well (verified): JWT with token-epoch revocation, hashed OTP with limits, RBAC on all `/admin` routes, server-side pricing, HMAC on webhooks, SSRF guard, no secrets in git (history checked too).

## 6. Module status (11 modules)
| Module | Status | Tests | Top issue |
|---|---|---|---|
| Aura Report Engine (+PDF) | Live | Yes | #15, Chromium per request without a cap |
| Chakra Engine | Live, model **unvalidated** (pilot not run) | Yes | 3 copies of the chakra order |
| Astrology | Live (PyJHora 4.8.7) | Yes | #7 |
| Healing Engine | Live; **LLM part dead** | Yes (mock hides the bug) | #6 |
| AI Coach | Live | Yes | Unbounded `engine_data` goes into the prompt |
| User Dashboard | Live | Backend only | — |
| Admin Dashboard | Live, RBAC strong | Strong | Plan pricing open to plain `admin` |
| Payment/Razorpay | Live | Good, with gaps | #3, #4, #11 |
| Academy/LMS | Live | Yes | #12 |
| Shop | Live | Yes | Duplicate cart lines under a race |
| TKF Knowledge Factory | **Not wired** (1 of 5 promised parts exists) | None | #8 |

## 7. Test execution report
Environment: Python 3.11, Postgres 16 (`trikala_test`), Redis 7, web-app built. Runtime 21 min.
**2773 passed · 57 failed · 14 skipped.** GitHub CI on `main` is also failing.

The failures fall into 5 groups:
1. **KB hash pins (4)**: `face_kb_v2.json` and the crystals/palm manifests changed without their pins being updated (latest change: commit `2f7d99d`). *The TKF/KB area, so this needs a founder decision.*
2. **Golden snapshots (49)**: `test_brain_golden` (8), `test_products_on_profile` (40), `test_report_honesty_blocks` (1). Engine output changed after the KB change, and the snapshots are now stale.
3. `test_ui`: routes `my-highlights` and `notifications` are not on the app-path list.
4. `test_api_admin_users_router`: the avatar functions (`get/set/delete_avatar`) are read from the wrong module.
5. `test_photo_quality`: 3 calls instead of the expected 2. A commit on 21 Nov already noted this test was failing.

## 8. Security report
See findings #1, #5, #9, #10, #13 and #14. Secrets scan: no real key found in the code or the git history. `render.yaml:128` says the Anthropic key "was plaintext in .env", so **rotate it** if that hasn't been done yet.

## 9. Next phase plan (needs your approval)
1. **You:** decide on #1 (is the demo instance public, with real users?) and on #9 (retention).
2. **You:** turn on branch protection for `main`, and on Render set auto-deploy to wait for checks to pass.
3. **You:** install OpenHands on your Windows PC using the commands above, enter your LLM key in the UI, and connect GitHub with a scoped PAT.
4. **Me/agents (via PRs):** copy `AGENTS.md` + `.agents/` into Trikala.
5. Fix in this order: get CI green (groups 3–5 first; groups 1–2 only after your KB decision) → #3 → #4 → #6 → #7 → #5 → #10 → the rest.
   Each fix will be a separate PR with a test, and none will be merged without your approval.
6. Dashboard (Phase 6): build it after the workflow is running, from GitHub issues/PR/CI data.

### Not verified yet (honest list)
LLM connectivity, an OpenHands agent completing a task, OpenHands creating a PR, and the Windows install. All of these need an LLM key and/or your machine.
