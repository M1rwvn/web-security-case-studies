# Insecure Direct Object Reference (IDOR)

**Severity:** 🟡 Medium
**Vulnerability Class:** Insecure Direct Object Reference (CWE-639) — Information Disclosure
**Target Endpoint:** `GET /download-transcript/{id}.txt`

## Description

A live-chat transcript download feature references files using small, sequential, predictable integer identifiers, and the server performs no authorization check to confirm the requesting user actually owns the requested transcript. An attacker can simply decrement or increment the identifier to retrieve other users' private chat logs — in this case, exposing a password shared in a support conversation.

## Proof of Concept — Steps

1. Use the legitimate chat-transcript download feature and observe the resulting file naming convention (a small sequential integer, e.g. `2.txt`).
2. Manually request a neighboring identifier (e.g. `1.txt`) that was never issued to the current session.
3. Confirm the server returns another user's transcript with no ownership or session check.
4. Review the leaked transcript for sensitive data — in this case a password disclosed during a support conversation — and use it to demonstrate account compromise.

## Impact

Predictable object references allow any authenticated (or in some cases unauthenticated) user to enumerate and read other users' private data, which in this case directly led to credential exposure and account compromise.

## Remediation Recommendations

- Enforce server-side ownership/authorization checks on every object reference, not just at the UI layer.
- Replace sequential integer identifiers with unpredictable, non-enumerable identifiers (e.g. UUIDv4).
- Log and rate-limit sequential access patterns to detect enumeration attempts.

---
*Reference class: OWASP Top 10 — A01:2021 Broken Access Control (IDOR)*
