# Team Task Plan

## Day 1 — Recon & Fundamentals
- Elghobashy: HTTP/HTTPS notes, Burp setup, scope, application map, request/response inventory, auth/session flow, test plan.
- Amer: identify input points, forms, parameters; prepare SQLi/XSS test locations.
- Abslam: identify upload/file endpoints, file handling, traversal/LFI/RFI test locations.
- Mujahid: enumerate API endpoints/methods, identify auth mechanism, create API collection.
- Team: agree target, scope, rules, naming, and evidence handling.

## Day 2 — Input-Based Vulnerabilities
- Amer: SQLi, XSS, input validation; validate findings and evidence.
- Abslam: file upload, path traversal, LFI/RFI.
- Mujahid: IDOR/BOLA and broken access control; compare access across authorized test accounts.
- Elghobashy: authentication/session checks and cross-review.
- Team: CSRF/SSRF ownership and coordination; avoid duplicate tests.

## Day 3 — Auth, API & Advanced Testing
- Elghobashy: session hijacking/fixation and auth/session review.
- Amer: continue SQLi/XSS; CSRF and SSRF testing in coordination.
- Abslam: finish file-related tests; support SSRF/file-related investigation.
- Mujahid: JWT, broken authentication, excessive data exposure, rate limiting, business logic, API testing.
- Everyone: complete finding records and impact statements.

## Day 4 — Chaining, Reporting & Retest
- Elghobashy: consolidate report, executive summary, application map review.
- Amer: report input-based findings.
- Abslam: report file/server-side findings.
- Mujahid: report auth/access-control/API findings.
- Team: attack-chain diagram, retest checklist, remediation plan, final review and demo.

## Daily check-in
- What did I test?
- What was confirmed?
- What remains blocked?
- What evidence/reporting is still missing?
