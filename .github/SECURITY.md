# Security Policy — Makasib-Tech

We take the security of our software and infrastructure seriously. If you discover a vulnerability in any Makasib-Tech repository, we appreciate your help in disclosing it responsibly.

---

## 🔒 Reporting a Vulnerability

**Please do NOT open a public GitHub issue for security vulnerabilities.**

Instead, report it privately using one of these methods:

1. **GitHub Private Vulnerability Reporting:**
   Navigate to the affected repository → **Security** tab → **Report a vulnerability**

2. **Email:**
   Send details to **security@makasib.tech** with the subject line:
   `[SECURITY] <short description>`

---

## 📝 What to Include

To help us understand and fix the issue quickly, please include:

- **Description** of the vulnerability
- **Affected repository** and branch (if known)
- **Steps to reproduce** — clear, minimal reproduction steps
- **Impact assessment** — what an attacker could do with this
- **Proof of concept** — code snippet, screenshot, or video (if possible)
- **Suggested fix** (optional but appreciated)

---

## ⚠️ What Counts as a Security Issue

| Security Issue ✅ | Not a Security Issue ❌ |
|---|---|
| SQL injection, NoSQL injection | A feature request |
| Cross-site scripting (XSS) | A UI bug or typo |
| Authentication/authorization bypass | A performance issue |
| Remote code execution (RCE) | A dependency being outdated (unless exploitable) |
| Sensitive data exposure (secrets, PII) | A broken link |
| Server-side request forgery (SSRF) | A test failure |
| Insecure direct object reference (IDOR) | Configuration preference |
| Hardcoded credentials in source code | |
| Dependency with a known CVE being actively exploited | |

---

## ⏱️ Response Time

We commit to the following response timelines:

| Action | Timeframe |
|--------|-----------|
| **Acknowledgment** of your report | Within **48 hours** |
| **Initial assessment** and severity classification | Within **5 business days** |
| **Fix development and testing** | Within **15 business days** (critical/high) |
| **Public disclosure** (coordinated with reporter) | After fix is deployed |

For **critical** vulnerabilities (RCE, auth bypass, data exposure), we aim to ship a fix within **72 hours** of confirmation.

---

## 🏅 Recognition

We believe in giving credit where it's due:

- Reporters will be **acknowledged** in the security advisory (unless they prefer anonymity)
- We maintain a **Security Hall of Fame** for responsible disclosures
- We do not pursue legal action against researchers who follow responsible disclosure practices

---

## 📦 Supported Versions

We provide security fixes for:

| Version | Supported |
|---------|-----------|
| Latest release (`main`) | ✅ Yes |
| Previous major release | ✅ Yes (critical fixes only) |
| Older versions | ❌ No — please upgrade |

---

## 🛡️ Our Security Practices

- All dependencies are audited on every CI run (`npm audit`)
- CodeQL static analysis runs on every push to `main`
- Secrets are never hardcoded — managed through environment variables
- All API inputs are validated and sanitized
- Regular dependency updates via automated tools
- Branch protection rules enforce code review before merge

---

Thank you for helping keep Makasib-Tech and our users safe. 🙏
