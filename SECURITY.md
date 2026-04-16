# Security Policy — Makasib-Tech

We take the security of our software seriously. If you believe you have found a
security vulnerability in any Makasib-Tech repository, please report it
responsibly as described below.

---

## Reporting a Vulnerability

**Do NOT open a public GitHub issue for security vulnerabilities.**

Instead, please report them privately using one of the following methods:

1. **GitHub Private Vulnerability Reporting**
   Navigate to the affected repository → **Security** tab → **Report a
   vulnerability** and fill in the form. This keeps the report confidential
   between you and the maintainers.

2. **Email**
   Send an email to **security@makasib.tech** with:
   - A description of the vulnerability.
   - Steps to reproduce (proof of concept if possible).
   - The affected repository and version/branch.
   - Your assessment of the severity (Critical / High / Medium / Low).
   - Your contact information so we can follow up.

Encrypt sensitive emails using our PGP key if available (published on our
website).

---

## What Counts as a Security Issue

Please report any of the following:

- Remote code execution (RCE)
- SQL injection, NoSQL injection, or command injection
- Cross-site scripting (XSS) or cross-site request forgery (CSRF)
- Authentication or authorisation bypass
- Sensitive data exposure (API keys, tokens, PII leaks)
- Server-side request forgery (SSRF)
- Insecure direct object reference (IDOR)
- Dependency vulnerabilities with a known exploit
- Misconfigured infrastructure that could lead to data loss

**Not in scope:**

- Denial-of-service (DoS) attacks without a realistic exploit
- Social engineering or phishing
- Vulnerabilities in third-party services we do not control
- Issues that require physical access to a device
- Automated scanner output without a confirmed, reproducible exploit

---

## Our Response Commitment

| Action                             | Time Frame       |
|------------------------------------|------------------|
| Acknowledge your report            | Within **24 hours** |
| Provide an initial assessment      | Within **72 hours** |
| Publish a fix (critical severity)  | Within **7 days**   |
| Publish a fix (high severity)      | Within **14 days**  |
| Publish a fix (medium/low)         | Within **30 days**  |

We will keep you informed of our progress and credit you in the advisory
(unless you prefer to remain anonymous).

---

## Disclosure Policy

- We follow **coordinated disclosure**: we ask that you give us a reasonable
  window (up to 90 days) to fix the issue before any public disclosure.
- Once a fix is released, we will publish a GitHub Security Advisory and, where
  applicable, request a CVE.
- We will publicly credit reporters who follow this policy unless they request
  otherwise.

---

## Supported Versions

| Version       | Supported          |
|---------------|--------------------|
| Latest release| ✅ Yes             |
| Previous minor| ✅ Security fixes  |
| Older versions| ❌ No              |

If you are unsure whether a version is supported, contact us and we will
clarify.

---

## Safe Harbour

We will not take legal action against researchers who:

- Act in good faith and follow this policy.
- Avoid accessing or modifying other users' data.
- Do not degrade or disrupt our services.
- Report vulnerabilities promptly and do not disclose them publicly before a fix
  is available.

## Our Security Practices

- All dependencies are audited on every CI run (`npm audit`)
- CodeQL static analysis runs on every push to `main`
- Secrets are never hardcoded — managed through environment variables
- All API inputs are validated and sanitized
- Regular dependency updates via automated tools
- Branch protection rules enforce code review before merge

---

Thank you for helping keep Makasib-Tech and our users safe. 🙏
