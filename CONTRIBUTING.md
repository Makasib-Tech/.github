# Contributing to Makasib-Tech

Thank you for your interest in contributing! This guide covers everything you
need to get started.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Branch Naming](#branch-naming)
4. [Commit Messages](#commit-messages)
5. [Pull Request Process](#pull-request-process)
6. [Running Locally](#running-locally)
7. [Running Tests](#running-tests)
8. [Style Guide](#style-guide)

---

## Code of Conduct

All contributors must be respectful and professional. Harassment or
discrimination of any kind is not tolerated. Report unacceptable behaviour to
**security@makasib.tech**.

---

## Getting Started

1. **Fork** the repository (external contributors) or create a branch (team
   members).
2. Clone your fork / the repo locally.
3. Install dependencies — see [Running Locally](#running-locally).
4. Create a new branch following the [Branch Naming](#branch-naming) rules.
5. Make your changes, commit, push, and open a Pull Request.

---

## Branch Naming

Every branch must use one of these prefixes:

| Prefix      | Use case                                  |
|-------------|-------------------------------------------|
| `feature/`  | New features or enhancements              |
| `fix/`      | Bug fixes                                 |
| `chore/`    | Maintenance, refactoring, tooling updates |
| `docs/`     | Documentation-only changes                |
| `hotfix/`   | Urgent production fixes                   |

**Format:** `<prefix><short-kebab-description>`

```
feature/user-profile-page
fix/login-token-expiry
chore/upgrade-eslint-9
docs/api-rate-limits
```

---

## Commit Messages

We follow the **[Conventional Commits](https://www.conventionalcommits.org/)**
specification.

**Format:**

```
<type>(<optional-scope>): <short description>

<optional body>

<optional footer>
```

### Allowed types

| Type       | Purpose                                 |
|------------|-----------------------------------------|
| `feat`     | A new feature                           |
| `fix`      | A bug fix                               |
| `chore`    | Tooling, deps, or maintenance           |
| `docs`     | Documentation only                      |
| `refactor` | Code change that neither fixes nor adds |
| `test`     | Adding or updating tests                |
| `ci`       | CI/CD configuration changes             |
| `style`    | Formatting, white-space (no logic)      |
| `perf`     | Performance improvement                 |

### Examples

```
feat(auth): add OAuth2 login with Google
fix(api): return 404 instead of 500 for missing resources
chore: upgrade TypeScript to 5.4
docs: add API authentication section to README
```

### Breaking changes

Add `BREAKING CHANGE:` in the commit footer or append `!` after the type:

```
feat(api)!: change /users response shape to paginated format

BREAKING CHANGE: The /users endpoint now returns { data: [], meta: {} }
instead of a flat array.
```

---

## Pull Request Process

1. **CI must pass** — linting, tests, and security audit must all be green.
2. **At least 1 approval** — every PR requires a minimum of one code review
   approval before merge.
3. **No force pushes** — never force-push to a shared branch. Rebase locally
   before pushing if needed.
4. **Fill out the PR template** — describe what changed, what was tested, and
   any security considerations.
5. **Keep PRs small** — aim for < 400 lines changed. Split large changes into
   a series of smaller PRs.
6. **Link issues** — reference related issues with `Fixes #123` or
   `Closes #456`.

### Merge strategy

- **Squash and merge** is the default for feature branches.
- **Merge commit** is used for release branches.
- Delete the source branch after merge.

---

## Running Locally

### Prerequisites

- **Node.js** 20 LTS (use [nvm](https://github.com/nvm-sh/nvm) to manage
  versions)
- **npm** 10+
- **Git** 2.40+

### Setup

```bash
# Clone the repository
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

---

## Running Tests

```bash
# Run the full test suite
npm test

# Run tests in watch mode (re-runs on file changes)
npm run test:watch

# Run tests with coverage report
npm test -- --coverage

# Run linting
npm run lint

# Run linting with auto-fix
npm run lint:fix

# Run security audit
npm audit
```

---

## Style Guide

- **Language:** TypeScript in strict mode.
- **Formatting:** Prettier (auto-formatted on save / pre-commit hook).
- **Linting:** ESLint with the project's shared config.
- **Naming:** `camelCase` for variables/functions, `PascalCase` for
  components/classes, `UPPER_SNAKE_CASE` for constants.
- **Functions:** ≤ 30 lines, with JSDoc comments on every export.
- **Tests:** Co-located (`*.test.ts` next to the source file).

See our [CONTRIBUTING.md](https://github.com/Makasib-Tech/.github/blob/main/CONTRIBUTING.md) for the full contribution guidelines.

---

## Questions?

Open a [Discussion](https://github.com/orgs/Makasib-Tech/discussions) or
reach out to the maintainers. We're happy to help!
