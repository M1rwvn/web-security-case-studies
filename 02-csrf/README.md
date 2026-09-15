# Cross-Site Request Forgery via Cookie Injection

**Severity:** 🟠 High
**Vulnerability Class:** CSRF (CWE-352) combined with CRLF / Header Injection (CWE-113)
**Target Endpoint:** `POST /my-account/change-email` (csrfKey / csrf token validation)

## Description

The application validates its CSRF token against a value stored in a separate `csrfKey` cookie, but never verifies that this cookie actually belongs to the current authenticated session. Separately, a CRLF injection flaw in the site's search function allows arbitrary response headers to be injected — including a `Set-Cookie` header. Chaining the two flaws lets an attacker plant their own known csrfKey/token pair in a victim's browser, then forge a valid, token-matching request on the victim's behalf.

## Proof of Concept — Steps

1. Confirm token/session binding weakness: log in as one user, then substitute another account's csrfKey cookie and CSRF token into a sensitive request (email change). The request is accepted, proving the token is bound only to the cookie value — not to the session.
2. Locate an injection vector in the search endpoint and test it with CRLF sequences (`%0d%0a`) to see whether the server reflects them as literal header breaks in the HTTP response.
3. Confirm the server can be coerced into emitting an attacker-chosen `Set-Cookie` header via the injected search parameter.
4. Build a two-stage exploit page: an `<img>` tag that triggers the cookie-injection endpoint to plant a known csrfKey in the victim's browser, followed by an auto-submitting form that performs the sensitive action (email change) using the matching token.
5. Host the exploit and confirm that, once visited by an authenticated victim, the account email is changed without their consent — completing full session takeover potential.

## Payload / Evidence

```html
<img src="https://[TARGET]/?search=test%0d%0aSet-Cookie:%20csrfKey=ATTACKER-KEY;%20SameSite=None"
     onerror="document.forms[0].submit()">
```

## Impact

An attacker can silently perform sensitive state-changing actions on behalf of an authenticated victim (e.g. changing account email), which is commonly the first step toward full account takeover via password reset.

## Remediation Recommendations

- Bind CSRF tokens strictly to the primary session identifier rather than an independent, forgeable cookie.
- Sanitize all user-supplied input used in server responses to prevent CRLF/header injection.
- Set `SameSite=Strict` or `Lax` on session and CSRF-related cookies to prevent cross-site submission.
- Re-validate authentication/session state server-side for all state-changing requests.

---
*Reference class: OWASP Top 10 — A01:2021 Broken Access Control / CSRF*
