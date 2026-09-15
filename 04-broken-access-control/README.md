# Broken Access Control — Privilege Escalation via Parameter Pollution

**Severity:** 🔴 Critical
**Vulnerability Class:** Broken Access Control / Mass Assignment (CWE-915)
**Target Endpoint:** `POST /my-account/change-email` (JSON body)

## Description

The account update endpoint accepts a JSON body but does not restrict which object properties a client is allowed to modify. By intercepting a routine profile-update request and injecting an undocumented `roleid` property, a low-privileged user can silently self-assign administrator privileges — a classic mass-assignment / parameter-pollution flaw.

## Proof of Concept — Steps

1. Log in as a standard user and perform a benign profile action (updating the account email) while intercepting the request in a proxy.
2. Send the intercepted request to a repeater tool and inspect the JSON body structure.
3. Inject an additional, undocumented property into the JSON body — e.g. `"roleid": 2` — based on the hypothesis that the back-end model exposes more fields than the front-end form does.
4. Submit the modified request and inspect the response for confirmation that the account's role has changed.
5. Navigate to the administrative panel to confirm elevated privileges are now active, and demonstrate impact by performing an admin-only action.

## Payload / Evidence

```json
{
  "email": "user@example.com",
  "roleid": 2
}
```

## Impact

Any authenticated user can escalate to administrator without any authorization check, resulting in complete compromise of user management, configuration, and any other admin-gated functionality.

## Remediation Recommendations

- Explicitly allow-list which fields a given endpoint may update; never bind request bodies directly to internal data models.
- Enforce server-side authorization checks for privilege-sensitive fields such as role or permission identifiers.
- Apply the same access-control checks to every layer of the API, not just what the front-end form exposes.
- Log and alert on unexpected fields in incoming requests as an additional detective control.

---
*Reference class: OWASP Top 10 — A01:2021 Broken Access Control*
