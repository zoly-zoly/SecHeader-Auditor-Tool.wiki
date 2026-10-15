# Welcome to SecHeader-Auditor Wiki 🛡️

**SecHeader-Auditor** is a high-performance, asynchronous Python auditing utility designed to evaluate HTTP response security headers, inspect `Set-Cookie` protection attributes, detect permissive CORS policies, and enforce OWASP security benchmarks at scale.

---

## 📚 Table of Contents

1. [Architecture & Design](#1-architecture--design)
2. [Deep Dive into Security Rules](#2-deep-dive-into-security-rules)
3. [Integrating with CI/CD Pipelines](#3-integrating-with-cicd-pipelines)
4. [Advanced CLI Options & Automation](#4-advanced-cli-options--automation)

---

## 1. Architecture & Design

SecHeader-Auditor is built with performance and extensibility in mind:
* **Asynchronous Execution:** Leverages Python’s `asyncio` and `httpx` to handle connection pooling and concurrent HTTP requests without blocking.
* **Separation of Concerns:**
  * `rules.py`: Centralized configuration for OWASP headers, weights, scoring thresholds, and remediation advice.
  * `auditor.py`: Non-blocking engine responsible for fetching URLs, evaluating HTTP headers, parsing raw `Set-Cookie` strings, and computing final grades.
  * `cli.py`: User-facing terminal interface powered by `Typer` and `Rich` for color-coded visual presentation and JSON generation.

---

## 2. Deep Dive into Security Rules

The scanner evaluates targets against core security controls divided into three main vectors:

### A. HTTP Security Headers
Headers are weighted based on their direct impact on client-side and transport security:
* **Content-Security-Policy (CSP):** 25 pts (Mitigates XSS and injection flaws).
* **Strict-Transport-Security (HSTS):** 20 pts (Enforces HTTPS).
* **X-Frame-Options / X-Content-Type-Options:** 15 pts each (Prevents Clickjacking and MIME-sniffing).
* **Referrer-Policy, Permissions-Policy, COOP:** 10 to 5 pts.

### B. Cookie Security Attributes (`Set-Cookie`)
The scanner parses raw `Set-Cookie` headers and applies penalties if critical security flags are absent:
* `Secure`: Ensures transmission exclusively over encrypted channels.
* `HttpOnly`: Blocks client-side script access (`document.cookie`), mitigating session-hijacking via XSS.
* `SameSite=Strict` / `Lax`: Protects against Cross-Site Request Forgery (CSRF).
* **Cookie Prefixes:** Enforces strict structural rules for `__Host-` and `__Secure-` prefixed cookies.

### C. CORS & Information Disclosure
* Flags dangerous wildcard combinations (`Access-Control-Allow-Origin: *` with credentials enabled).
* Detects verbose backend disclosure headers (`Server`, `X-Powered-By`).

---

## 3. Integrating with CI/CD Pipelines

You can easily embed **SecHeader-Auditor** into your continuous integration workflows (e.g., GitHub Actions, GitLab CI) to enforce compliance on staging or production deployments:

```yaml
- name: Run Security Header Audit
  run: |
    pip install .
    secheader --file production_urls.txt --output audit_result.json
