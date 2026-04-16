# Contributing to Makasib-Tech

First off — **thank you** for considering a contribution! Whether you're fixing a typo, reporting a bug, or building a feature, your work makes a difference. 🚀

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Branch Naming](#branch-naming)
- [Commit Messages](#commit-messages)
- [Pull Request Rules](#pull-request-rules)
- [Running Locally](#running-locally)
- [Running Tests](#running-tests)
- [Code Style](#code-style)
- [Reporting Issues](#reporting-issues)

---

## Code of Conduct

By participating in any Makasib-Tech repository, you agree to treat everyone with respect.
Be constructive, be kind, and focus on the work. Report unacceptable behaviour to
**security@makasib.tech**.

---

## Getting Started

1. **Fork** the repository you want to contribute to
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
3. **Install dependencies:**
   ```bash
   npm ci
   ```
4. **Create your branch** (see [Branch Naming](#branch-naming) below)
5. **Make your changes**, commit, and push
6. **Open a Pull Request** against the `main` or `staging` branch

---

## Branch Naming

All branches must follow this naming convention:

| Prefix | Use Case | Example |
|--------|----------|---------|
| `feature/` | New feature | `feature/user-authentication` |
| `fix/` | Bug fix | `fix/login-redirect-loop` |
| `chore/` | Maintenance, deps, config | `chore/update-eslint-config` |
| `docs/` | Documentation only | `docs/update-api-readme` |
| `refactor/` | Code improvement, no behavior change | `refactor/simplify-auth-middleware` |
| `test/` | Adding or updating tests | `test/add-user-service-tests` |
| `hotfix/` | Urgent production fixes | `hotfix/fix-payment-timeout` |

**Rules:**
- Use lowercase and hyphens (no spaces or underscores)
- Keep it short but descriptive
- Never commit directly to `main` or `staging`

---

## Commit Messages

We follow **[Conventional Commits](https://www.conventionalcommits.org/)**:

```
<type>(<scope>): <short description>

[optional body]
[optional footer]
```

### Types

| Type | Description |
|------|-------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `chore` | Maintenance (deps, CI, config) |
| `docs` | Documentation changes |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or correcting tests |
| `style` | Formatting, white-space (no logic change) |
| `perf` | Performance improvement |
| `ci` | CI/CD pipeline changes |

### Examples

```bash
feat(auth): add JWT refresh token rotation
fix(api): handle null response from payment gateway
chore(deps): bump express from 4.18.2 to 4.19.0
docs(readme): add deployment instructions
test(user-service): add edge case tests for email validation
```

### Breaking Changes

Add `BREAKING CHANGE:` in the commit footer or append `!` after the type:

```
feat(api)!: change /users response shape to paginated format

BREAKING CHANGE: The /users endpoint now returns { data: [], meta: {} }
instead of a flat array.
```

---

## Pull Request Rules

1. **All PRs must target `main` or `staging`** — never push directly
2. **CI must pass** — your PR will not be reviewed until all checks are green
3. **At least 1 approval required** — from a team member or DevSecOps lead
4. **No force pushes** to shared branches (`main`, `staging`, `develop`)
5. **Keep PRs small and focused** — one change per PR, aim for < 400 lines changed
6. **Fill out the PR template completely** — don't skip sections
7. **Link the related issue** — use `Closes #123` in the description
8. **Resolve all review comments** before requesting re-review

### Merge Strategy

- **Squash and merge** is the default for feature branches.
- **Merge commit** is used for release branches.
- Delete the source branch after merge.

---

## Running Locally

### Prerequisites

- **Node.js** 20 LTS (use [nvm](https://github.com/nvm-sh/nvm) to manage versions)
- **npm** 10+
- **Git** 2.40+

### Setup

```bash
# Clone the repo
git clone https://github.com/Makasib-Tech/<repo-name>.git
cd <repo-name>

# Install dependencies
npm ci

# Copy environment variables
cp .env.example .env
# Fill in the required values in .env

# Start the development server
npm run dev
```

### Common Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server with hot reload |
| `npm run build` | Build for production |
| `npm start` | Run production build |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Auto-fix lint issues |
| `npm test` | Run all tests |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:coverage` | Run tests with coverage report |

---

## Running Tests

We use **Jest** (or **Vitest**) for testing. Tests must pass before any PR is merged.

```bash
# Run all tests
npm test

# Run tests in watch mode (during development)
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run a specific test file
npx jest src/services/user-service.test.ts
```

### Testing Guidelines

- Every new function must have a co-located unit test
- Test both happy paths and error cases
- Mock external dependencies — no real API calls in unit tests
- Use descriptive test names: `it('should return 404 when user does not exist')`
- Aim for **80%+ code coverage**

---

## Code Style

- **Language:** TypeScript in strict mode
- **Formatting:** Prettier (auto-formatted on save / pre-commit hook)
- **Linting:** ESLint with the project's shared config
- **Naming:** `camelCase` for variables/functions, `PascalCase` for
  components/classes, `UPPER_SNAKE_CASE` for constants
- **Functions:** ≤ 30 lines, with JSDoc comments on every export
- **Tests:** Co-located (`*.test.ts` next to the source file)
- Use `async/await` — never callbacks
- Validate all user inputs
- Never hardcode secrets

---

## Reporting Issues

Found a bug or have a feature idea?

- **Bugs:** Use the [Bug Report](https://github.com/Makasib-Tech/.github/issues/new?template=bug_report.yml) template
- **Features:** Use the [Feature Request](https://github.com/Makasib-Tech/.github/issues/new?template=feature_request.yml) template
- **Security vulnerabilities:** See our [Security Policy](SECURITY.md) — **do not open a public issue**

---

## 🙏 Thank You

Every contribution — big or small — helps make Makasib-Tech better.
Welcome aboard, vibe coder. Let's build something great. 💻✨
