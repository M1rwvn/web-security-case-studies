# DOM-Based Cross-Site Scripting (XSS)

**Severity:** 🟠 High
**Vulnerability Class:** DOM-based XSS (CWE-79) via unsafe `document.write` sink
**Target Endpoint:** `GET /product?productId=...&storeId=...` (stock-checker widget)

## Description

A client-side stock-checker feature reads the `storeId` URL parameter via `location.search` and writes it directly into the page using `document.write()` inside a `<select>` element, without any encoding or context-aware escaping. Because `document.write()` parses its input as raw HTML, an attacker-controlled value can break out of the intended `<select>` context and inject an arbitrary HTML element with a JavaScript event handler, achieving script execution in the victim's browser.

## Proof of Concept — Steps

1. Append a unique marker string to the `storeId` parameter and reload the page to locate where it is reflected in the DOM.
2. Use browser developer tools to confirm the marker is written unescaped inside a `<select>` tag, and that the source is `document.write()` consuming `location.search`.
3. Craft a payload that first closes the current `<select>` tag, then injects a new HTML element carrying an `onerror` event handler to execute arbitrary JavaScript.
4. Deliver the crafted URL to a victim (or open it directly) and confirm script execution via a proof-of-concept alert / cookie read.

## Payload / Evidence

```html
"></select><img src=1 onerror=alert(document.domain)>
```

## Impact

Arbitrary JavaScript execution in the context of the victim's session enables session hijacking, credential theft, and full account takeover if chained with further exploitation.

## Remediation Recommendations

- Avoid `document.write()` and other HTML-parsing sinks; use safe DOM APIs such as `createElement()` and `textContent` instead.
- Apply context-aware output encoding for any user-controlled data rendered into HTML, attributes, or scripts.
- Deploy a strict `Content-Security-Policy` that disallows inline script execution to limit the impact of any residual XSS.

---
*Reference class: OWASP Top 10 — A03:2021 Injection (XSS)*
