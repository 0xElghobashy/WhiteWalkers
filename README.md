# Web Application & API Penetration Test

## Project Overview
Authorized security testing of the selected training application(s), covering:
- Week 1: Web Fundamentals & Burp Setup
- Week 2: Input-Based Vulnerabilities
- Week 3: Auth, Session, Access Control & API
- Week 4: Chaining, Reporting & Retest

> Only test applications/labs that the team owns or has explicit permission to test. Keep credentials, tokens, and sensitive data out of shared evidence.

## Team
- Mohamed Elghobashy (Elghobashy): Week 1 / coordination / final report
- Amer: SQL Injection, XSS, input-based testing
- Abslam: file upload, path traversal, LFI/RFI, server-side file testing
- Mujahid: authentication, sessions, access control, API testing

## Suggested workflow
1. Create one `Labs/<lab-name>/` folder per target lab/application.
2. Keep one Burp project per application and testing session (not per vulnerability).
3. Create one folder per distinct confirmed finding under `Findings/`.
4. Use the finding template and naming convention: `WEB-001-SQLi`, `API-001-BOLA`.
5. Save sanitized evidence; redact passwords, cookies, tokens, and personal data.
6. Update the team tracker and daily log.
7. At the end, consolidate findings into `Final-Report/`.

## Finding status
`New` → `Testing` → `Confirmed` or `False Positive` → `Documented` → `Retested` → `Closed`

## Severity
Record CVSS version/vector and score, but explain the practical impact. Do not assign a score without a defensible rationale.
