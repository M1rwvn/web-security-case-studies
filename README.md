# Web Application Security — Case Studies

Hands-on vulnerability assessment and penetration testing case studies, conducted in controlled lab environments to demonstrate practical offensive security skills and professional reporting.

Each case study follows a consistent, reproducible methodology: **discovery → proof-of-concept exploitation → evidence → impact analysis → remediation**, mirroring the structure used in professional penetration test and vulnerability assessment reports.

> **Note:** All work was performed in isolated, purpose-built lab environments (PortSwigger Web Security Academy). No production systems, third-party applications, or real user data were accessed at any point. Target identifiers have been redacted or generalized as `[TARGET]`.

---

## 📂 Case Studies

| # | Vulnerability | Class | Severity |
|---|---|---|---|
| 01 | [SQL Injection — UNION-Based Attack](./01-sql-injection/README.md) | CWE-89 | Critical |
| 02 | [Cross-Site Request Forgery via Cookie Injection](./02-csrf/README.md) | CWE-352 / CWE-113 | High |
| 03 | [CORS Misconfiguration — Trusted Null Origin](./03-cors-misconfiguration/README.md) | CWE-942 | High |
| 04 | [Broken Access Control — Privilege Escalation](./04-broken-access-control/README.md) | CWE-915 | Critical |
| 05 | [DOM-Based Cross-Site Scripting (XSS)](./05-dom-xss/README.md) | CWE-79 | High |
| 06 | [Insecure Direct Object Reference (IDOR)](./06-idor/README.md) | CWE-639 | Medium |

---

## 🛠️ Methodology & Tools

- **Recon & Analysis:** Burp Suite, manual parameter fuzzing
- **Exploitation:** Manual payload crafting, UNION-based injection, header/cookie manipulation
- **Reporting:** Structured vulnerability reports (Description → PoC → Impact → Remediation), aligned with OWASP Top 10

## 📜 About Me

**Marwan Soliman** | Cybersecurity student, Vulnerability Analyst & Penetration Tester in training
Computer Engineering student specializing in cybersecurity, with hands-on lab practice in vulnerability assessment and penetration testing.

- LinkedIn: [linkedin.com/in/marwansoliman1](https://www.linkedin.com/in/marwansoliman1)
- Email: solimanmarwan121@gmail.com

## License

MIT, see `LICENSE`. The lab environments belong to PortSwigger; this repository contains only my own write-ups.

## Evidence sample

Real screenshots from the SQL injection case study live in [`01-sql-injection/evidence/`](01-sql-injection/evidence/). One example - fingerprinting the database version through a UNION SELECT:

![The injected UNION SELECT returns the PostgreSQL version string in the product-name column, proving the injection point reaches the database](01-sql-injection/evidence/sqli-fingerprint.png)
