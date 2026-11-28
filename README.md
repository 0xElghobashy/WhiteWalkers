# Web Application & API Penetration Test

> A structured, four-week security assessment of intentionally vulnerable training applications, covering the full penetration testing lifecycle: reconnaissance, exploitation, validation, risk rating, reporting, and retesting.

![Type](https://img.shields.io/badge/Type-Web%20%26%20API%20Pentest-blue)
![Duration](https://img.shields.io/badge/Duration-4%20Weeks-informational)
![Scope](https://img.shields.io/badge/Scope-Authorized%20Labs%20Only-green)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Scope and Rules of Engagement](#3-scope-and-rules-of-engagement)
4. [Team](#4-team)
5. [Methodology](#5-methodology)
6. [Project Timeline and Deliverables](#6-project-timeline-and-deliverables)
7. [Repository Structure](#7-repository-structure)
8. [Workflow](#8-workflow)
9. [Findings Management](#9-findings-management)
10. [Severity Rating](#10-severity-rating)
11. [Evidence Handling](#11-evidence-handling)
12. [Tools](#12-tools)
13. [References](#13-references)

---

## 1. Project Overview

This project is an authorized penetration test of web applications and their APIs, performed against deliberately vulnerable training targets. The team simulates a real-world engagement from start to finish: mapping the application, identifying and exploiting vulnerabilities, assessing their business impact, chaining lower-severity issues into realistic attack paths, and delivering a professional report with remediation guidance and a retest.

The assessment is aligned with industry standards, primarily the **OWASP Top 10**, the **OWASP API Security Top 10**, and the **OWASP Web Security Testing Guide (WSTG)**.

## 2. Objectives

- Build a complete understanding of the target's architecture, attack surface, and authentication/session model.
- Identify, manually exploit, and validate vulnerabilities, distinguishing true positives from false positives.
- Assess each finding with a defensible CVSS rating and a clear explanation of practical impact.
- Demonstrate how low and medium severity issues can be chained into high-impact attack paths.
- Produce a final report that serves both technical readers and non-technical stakeholders.
- Verify remediation through a documented retest.

## 3. Scope and Rules of Engagement

**In scope**

- OWASP Juice Shop, DVWA, and/or PortSwigger Web Security Academy labs (as selected by the team).
- Web application and API testing within the boundaries of each lab.

**Rules of engagement**

- Test only applications and labs that the team owns or has explicit permission to test.
- Run vulnerable applications in isolated local or lab environments; never expose them to the public internet.
- Do not attack third-party systems or infrastructure.
- Keep credentials, tokens, and sensitive data out of shared evidence.

## 4. Team

| Member | Primary Responsibilities |
|---|---|
| **Mohamed Ahmed Taha Elghobashy** | Week 1 (fundamentals and Burp setup), team coordination, final report |
| **Mahmoud Amer Alhousiny** | SQL Injection, XSS, and other input-based testing |
| **Mohamed Mahmoud Abdelsalam** | File upload, path traversal, LFI/RFI, and server-side file testing |
| **Mohamed Megahed** | Authentication, sessions, access control, and API testing |

Responsibilities define ownership, not exclusivity. Team members review each other's findings before they are marked as confirmed.

## 5. Methodology

The engagement follows a repeatable workflow:

```
Reconnaissance → Mapping → Testing → Validation → Risk Rating → Reporting → Retest
```

1. **Reconnaissance and mapping:** Study the application, enumerate pages, endpoints, parameters, roles, and authentication flows.
2. **Testing:** Combine manual testing with Burp Suite tooling across input handling, authentication, session management, access control, and business logic.
3. **Validation:** Reproduce every issue, confirm real impact, and rule out false positives.
4. **Risk rating:** Score using CVSS and document the practical, contextual impact.
5. **Reporting:** Write clear, reproducible findings with remediation guidance.
6. **Retest:** Re-verify fixes and update finding status.

## 6. Project Timeline and Deliverables

### Week 1: Web Fundamentals and Burp Setup

- **Tasks:** Study HTTP/HTTPS, methods, headers, cookies, sessions, and authentication flows. Configure Burp Suite (Proxy, Repeater, Intruder, Site map). Map the target application.
- **Deliverables:** Application map, Burp project file, request/response inventory, authentication and session flow diagram, test plan.

### Week 2: Input-Based Vulnerabilities

- **Tasks:** Test SQL Injection, XSS, CSRF, SSRF, file upload, path traversal, and LFI/RFI, both manually and with Burp. Validate impact and eliminate false positives.
- **Deliverables:** Proof of concept for each vulnerability, payload list, screenshots and evidence, CVSS scores, remediation notes.

### Week 3: Authentication, Session, Access Control, and API

- **Tasks:** Test JWT weaknesses, session hijacking and fixation, IDOR/BOLA, broken authentication, excessive data exposure, rate limiting, and business logic flaws. Intercept and modify API requests.
- **Deliverables:** API test collection, API findings report, IDOR/BOLA proofs of concept, authentication and session findings, impact statements.

### Week 4: Chaining, Reporting, and Retest

- **Tasks:** Chain low and medium findings into realistic attack paths. Write the final report, perform the retest, and prepare an executive summary for non-technical stakeholders.
- **Deliverables:** Final Web/API Pentest Report, attack chain diagram, retest checklist, remediation plan, demo video or screenshots.

## 7. Repository Structure

```
.
├── README.md                  # Project overview (this file)
├── Labs/                      # One folder per target lab or application
│   └── <lab-name>/
│       ├── burp-project/      # Burp project file(s) for this target
│       ├── app-map/           # Application map and site map exports
│       ├── inventory/         # Request/response inventory
│       ├── diagrams/          # Auth/session flow diagrams
│       └── test-plan.md       # Scope, approach, and test cases
├── Findings/                  # One folder per distinct confirmed finding
│   ├── _TEMPLATE/             # Finding template
│   ├── WEB-001-SQLi/
│   │   ├── finding.md         # Description, steps, impact, CVSS, remediation
│   │   ├── payloads.txt       # Payloads used
│   │   └── evidence/          # Sanitized screenshots and logs
│   └── API-001-BOLA/
│       └── ...
├── API-Collection/            # Postman/Burp API test collection
├── Attack-Chains/             # Attack path write-ups and diagrams
├── Tracker/                   # Team tracker and daily log
│   ├── findings-tracker.md
│   └── daily-log.md
├── Retest/                    # Retest checklist and results
└── Final-Report/              # Consolidated report and executive summary
    ├── final-report.md
    ├── executive-summary.md
    ├── remediation-plan.md
    └── demo/                  # Demo video or screenshots
```

## 8. Workflow

1. Create one `Labs/<lab-name>/` folder for each target lab or application.
2. Keep **one Burp project per application and testing session**, not one per vulnerability.
3. Create **one folder per distinct confirmed finding** under `Findings/`.
4. Use the finding template and naming convention (see below).
5. Save sanitized evidence only; redact passwords, cookies, tokens, and personal data.
6. Update the team tracker and daily log after each testing session.
7. At the end of the engagement, consolidate all findings into `Final-Report/`.

## 9. Findings Management

### Naming convention

`<CATEGORY>-<NNN>-<ShortName>`

| Prefix | Category | Example |
|---|---|---|
| `WEB` | Web application vulnerabilities | `WEB-001-SQLi` |
| `API` | API vulnerabilities | `API-001-BOLA` |

### Finding lifecycle

```
New → Testing → Confirmed | False Positive → Documented → Retested → Closed
```

| Status | Meaning |
|---|---|
| **New** | Potential issue identified, not yet investigated |
| **Testing** | Under active validation |
| **Confirmed** | Reproduced with demonstrated impact |
| **False Positive** | Investigated and ruled out |
| **Documented** | Fully written up with evidence and remediation |
| **Retested** | Fix verified (or failure to fix recorded) |
| **Closed** | No further action required |

### Required content for each finding

- Title and unique ID
- Affected component or endpoint
- Description and root cause
- Step-by-step reproduction
- Proof of concept and sanitized evidence
- CVSS version, vector, and score
- Practical impact statement
- Remediation recommendation

## 10. Severity Rating

Each finding is rated with CVSS, recording the **version, vector string, and score**. A score alone is not sufficient: every rating must include an explanation of the real-world impact in the context of the application. Do not assign a score without a defensible rationale.

## 11. Evidence Handling

- Store only sanitized evidence in the repository.
- Redact passwords, session cookies, JWTs, API keys, and personal data from screenshots, requests, and logs.
- Name evidence files descriptively (e.g., `WEB-001-SQLi-step2-payload.png`).
- Never commit secrets or raw Burp project files containing live credentials to a shared or public location.

## 12. Tools

| Tool | Purpose |
|---|---|
| Burp Suite | Intercepting proxy, Repeater, Intruder, site mapping |
| OWASP Juice Shop | Modern vulnerable web application and API target |
| DVWA | Classic vulnerable web application target |
| PortSwigger Web Security Academy | Guided vulnerability labs |
| Postman | API test collection and request replay |
| Browser developer tools | Request inspection and client-side analysis |

## 13. References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [FIRST CVSS Specification](https://www.first.org/cvss/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---

*This project is conducted for educational purposes against authorized training environments only.*
