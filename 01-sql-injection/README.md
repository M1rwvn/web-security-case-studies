# SQL Injection — UNION-Based Attack

**Severity:** 🔴 Critical
**Vulnerability Class:** SQL Injection (CWE-89) — UNION-based data exfiltration
**Target Endpoint:** `[TARGET]/filter?category=...` (product search/filter parameter)

## Description

The application's product category filter concatenates user-supplied input directly into a backend SQL query without sanitization or parameterization. This allows an attacker to append a `UNION SELECT` clause and retrieve arbitrary data from the database — including data from unrelated tables such as user credentials — by aligning the number and data types of the injected columns with the original query.

## Proof of Concept — Steps

1. Identify the injectable parameter by submitting a single quote and observing a database error, confirming unsanitized input reaches the SQL layer.
2. Determine the number of columns returned by the original query using an incrementing `ORDER BY` clause until an error is thrown.
3. Fingerprint the database engine and version using a `UNION SELECT` injection against known system variables (e.g. `@@version` for MySQL/MSSQL, banner tables for Oracle).
4. Enumerate accessible tables and columns via the database's information schema, then craft a `UNION SELECT` payload to pull data from unrelated tables (e.g. a users table) into the visible product listing.
5. Confirm exploitation by observing the exfiltrated data (e.g. usernames and password hashes) rendered directly on the front-end page.

## Payload / Evidence

```sql
Corporate gifts' UNION SELECT @@version, null -- -
```

![Database version fingerprinted via UNION SELECT](./evidence/sqli-fingerprint.png)
*Fig. 1 — Database engine and version fingerprinted via UNION SELECT and reflected on the front end.*

![UNION-based extraction from unrelated table](./evidence/sqli-extraction.png)
*Fig. 2 — UNION-based extraction pulling data from an unrelated back-end table into the product listing.*

## Impact

A successful UNION-based SQL injection can lead to full disclosure of the application's database, including sensitive user data, authentication credentials, and — depending on database privileges — could be escalated toward write access or remote code execution.

## Remediation Recommendations

- Use parameterized queries / prepared statements for all database access; never concatenate user input into SQL strings.
- Apply the principle of least privilege to the database account used by the application (no access to unrelated tables or schemas).
- Deploy a Web Application Firewall (WAF) as a defense-in-depth measure, not a substitute for secure code.
- Validate and constrain input types (e.g. expected enum values) at the application layer before it reaches the query.

---
*Reference class: OWASP Top 10 — A03:2021 Injection*
