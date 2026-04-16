<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Makasib-Tech&fontSize=60&fontColor=fff&animation=twinkling&fontAlignY=38&desc=Vib%20Coders%20%7C%20Building%20the%20Future%2C%20One%20Line%20at%20a%20Time&descAlignY=60&descSize=18" width="100%"/>

---

<!-- Badges -->
![GitHub Org Stars](https://img.shields.io/github/stars/Makasib-Tech?style=for-the-badge&logo=github&color=FFD700&labelColor=0D1117)
![GitHub Followers](https://img.shields.io/github/followers/Makasib-Tech?style=for-the-badge&logo=github&color=00C9FF&labelColor=0D1117)
![DevSecOps](https://img.shields.io/badge/DevSecOps-Driven-00C853?style=for-the-badge&logo=shieldsdotio&logoColor=white&labelColor=0D1117)
![Vib Coders](https://img.shields.io/badge/Vib%20Coders-Powered-FF6B6B?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=0D1117)

</div>

---

## 🏠 What Is This Repo?

> This is the **organization-wide `.github` repository** for **Makasib-Tech** — the single source of truth for how every repo in the org operates.

It contains shared configurations, templates, policies, and coding standards that automatically apply across **all repositories** in the Makasib-Tech organization.

---

## 🚀 About Makasib-Tech

**Makasib-Tech** is a startup powered by **Vib Coders** and a **DevSecOps Lead** — a team of creative, passionate, and security-conscious builders who ship fast without cutting corners.

We believe in:
- 💡 **Innovation** — pushing boundaries with every commit
- 🔒 **Security First** — DevSecOps baked in from day one, not bolted on later
- 🤝 **Collaboration** — open source at heart, community by nature
- ⚡ **Speed & Quality** — ship fast, stay safe, break nothing
- 🤖 **AI-Assisted Development** — Copilot-driven with org-wide coding standards

---

## 🛠️ Our Tech Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_20-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![REST APIs](https://img.shields.io/badge/REST_APIs-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![CodeQL](https://img.shields.io/badge/CodeQL-1F2328?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📁 Repository Structure

This repo follows the [GitHub community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions) standard:

```
.github/
├── copilot-instructions.md          # 🤖 Org-wide AI coding standards for Copilot
├── PULL_REQUEST_TEMPLATE.md         # 📋 Standardized PR template for every repo
├── CONTRIBUTING.md                  # 🤝 How to contribute (branches, commits, PRs)
├── SECURITY.md                      # 🔒 Vulnerability reporting policy
│
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml               # 🐛 Structured bug report form
│   ├── feature_request.yml          # ✨ Structured feature request form
│   └── config.yml                   # ⚙️ Issue template settings & contact links
│
└── workflow-templates/
    ├── ci.yml                       # 🚀 Reusable CI pipeline (lint, test, audit)
    ├── ci.properties.json           # 📄 CI template metadata
    ├── security-scan.yml            # 🛡️ CodeQL security analysis workflow
    └── security-scan.properties.json # 📄 Security scan template metadata

profile/
└── README.md                        # 🏠 Public organization profile displayed on the org page
```

---

## 📖 What Each File Does

| File | Purpose |
|------|---------|
| [`copilot-instructions.md`](./.github/copilot-instructions.md) | Enforces coding standards on every Copilot AI suggestion org-wide |
| [`PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) | Every PR across the org follows the same structured format |
| [`CONTRIBUTING.md`](./.github/CONTRIBUTING.md) | Vib coders know the rules before they push — branches, commits, PR flow |
| [`SECURITY.md`](./.github/SECURITY.md) | How to report vulnerabilities privately with response time guarantees |
| [`ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) | Structured bug reports & feature requests — no random issues |
| [`workflow-templates/`](./.github/workflow-templates/) | Reusable CI/CD and security pipelines available to all org repos |
| [`profile/README.md`](./profile/README.md) | Public organization profile displayed on the GitHub org page |

---

## 🤖 Copilot Coding Standards

Our [`copilot-instructions.md`](./.github/copilot-instructions.md) enforces these rules on every AI suggestion:

- ✅ Always `async/await` — never callbacks or `.then()` chains
- ✅ Validate all inputs — never trust user data
- ✅ Never hardcode secrets — always `process.env`
- ✅ JSDoc on every exported function
- ✅ `try/catch` with meaningful error messages
- ✅ `camelCase` variables, `PascalCase` components/classes
- ✅ Functions under 30 lines, focused and testable
- ✅ Co-located unit tests for every new function

> **To inherit these instructions in any org repo**, add this to the repo's `.github/copilot-instructions.md`:
> ```markdown
> <!-- Inherits from org -->
> @Makasib-Tech/.github/copilot-instructions.md
> ```

---

## 🔄 Reusable Workflow Templates

These workflow templates are available under **Actions → New workflow** in every org repository:

### 🚀 CI Pipeline (`ci.yml`)
- **Triggers:** Pull requests to `main` and `staging`
- **Steps:** Checkout → Node.js 20 setup → `npm ci` → Lint → Test → `npm audit`

### 🛡️ Security Scan (`security-scan.yml`)
- **Triggers:** Push to `main` + weekly schedule (Monday 06:00 UTC)
- **Steps:** Checkout → CodeQL init → Autobuild → CodeQL analysis (JavaScript/TypeScript)

---

## 🤝 Contributing

We ❤️ contributions! Whether you're fixing a typo or building a feature, every contribution matters.

1. 🍴 **Fork** the repo you want to contribute to
2. 🌿 **Create** a branch: `feature/`, `fix/`, `chore/`, `docs/`
3. 💾 **Commit** with [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `chore:`, `docs:`
4. 📤 **Push** and open a Pull Request
5. ✅ **Pass CI** and get **1 approval** — then merge!

👉 Read the full guide: [`CONTRIBUTING.md`](./.github/CONTRIBUTING.md)

---

## 🔒 Security

Found a vulnerability? **Do not open a public issue.**

Report it privately via:
- 🔐 [GitHub Private Vulnerability Reporting](https://github.com/Makasib-Tech/.github/security/advisories/new)
- 📧 **security@makasib.tech**

We acknowledge reports within **48 hours**, assess severity within **5 business days**, and aim to fix confirmed critical issues within **72 hours**.

👉 Full details: [`SECURITY.md`](./.github/SECURITY.md)

---

## 🎯 Our Values

```
  V  —  Visionary   · We code with purpose and a clear picture of the future
  I  —  Innovative  · We challenge the status quo and embrace new ideas
  B  —  Bold        · We take on hard problems without hesitation
```

---

## 🏗️ Setting Up a New Project Repo

When you create a new repo under Makasib-Tech, use this Copilot prompt to bootstrap it:

```
This repo is part of the Makasib-Tech GitHub organization.
Apply the team coding standards from the org .github/copilot-instructions.md.
The stack is [Node/React / or whatever the project uses].
Set up:
- .gitignore for this stack
- .env.example with all required env variable names, no values
- README.md with: project purpose, how to install, how to run, how to test
- Basic folder structure for the stack
```

---

## 📬 Get In Touch

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Makasib--Tech-181717?style=for-the-badge&logo=github)](https://github.com/Makasib-Tech)
[![Email](https://img.shields.io/badge/Email-Contact%20Us-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@makasib.tech)
[![Security](https://img.shields.io/badge/Security-Report-00C853?style=for-the-badge&logo=shieldsdotio&logoColor=white)](https://github.com/Makasib-Tech/.github/security/advisories/new)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

**Made with ❤️ by the Makasib-Tech Vib Coders**

*"Code is poetry — we write epics."*

</div>