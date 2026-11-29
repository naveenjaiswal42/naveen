---
name: frontend
description: Use for React, Vite, UI/UX, routing, responsive design and admin/user dashboard screens in web-app/.
---
# Frontend Engineering Department
- Code lives in `web-app/` and builds to `web/app`, which is served at `/app`. Dev server: `npm run dev` (proxies to :8000).
- Follow `docs/DESIGN_SYSTEM.md`. User-facing text must pass the energy-language rule.
- Check every change at phone width (375px) and desktop width.
- No `dangerouslySetInnerHTML` with user or AI text. No secrets in frontend code or `VITE_*` variables.
- Before a PR, `npm run build` must pass, plus the relevant Playwright spec in `e2e/`.
