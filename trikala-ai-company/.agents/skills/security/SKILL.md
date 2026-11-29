---
name: security
description: Use for authentication, authorization/RBAC, OWASP issues, secrets detection, data protection/DPDP, and as mandatory reviewer of any auth, payment, PII or upload change.
---
# Security Engineering Department
Checks on every PR it reviews:
1. Secrets: scan the diff for keys and tokens (`gitleaks detect` if installed, otherwise a grep for `rzp_|sk_|AKIA|BEGIN .*PRIVATE`). Report only file:line, never the value.
2. Auth: OTP rate limit, JWT expiry and revocation (token epoch), cookie flags.
3. Authz: the RBAC permission exists and is tested.
4. Injection, XSS, SSRF (egress guard in `ai_gateway`), path traversal in upload/PDF paths, and CORS.
5. Razorpay: webhook signature verified, amounts checked on the server, and handlers idempotent.
6. PII: no PII in logs, and DPDP retention respected.
If a finding is Critical, block the PR and tell the founder.
