# Copilot Instructions — Makasib-Tech

These instructions apply to every repository in the **Makasib-Tech** organisation.
Copilot (and all contributors) must follow these conventions unless a repository
explicitly overrides them in its own `copilot-instructions.md`.

---

## Tech Stack

| Layer       | Default                              |
|-------------|--------------------------------------|
| Runtime     | Node.js 20 LTS                       |
| Language    | TypeScript (strict mode)             |
| Frontend    | React with functional components     |
| API style   | RESTful JSON over HTTPS              |
| Testing     | Jest / Vitest + React Testing Library|
| Linting     | ESLint + Prettier                    |

---

## Code Style & Naming

- **Variables & functions** — `camelCase`
- **React components & classes** — `PascalCase`
- **File names** — `kebab-case.ts` for utilities, `PascalCase.tsx` for components
- **Constants** — `UPPER_SNAKE_CASE`
- **Enums** — `PascalCase` for the enum, `PascalCase` for its members

---

## Async / Await

- Always use `async`/`await`. Never use raw callbacks or `.then()` chains.
- Wrap every `await` call in a `try`/`catch` block with a meaningful error
  message that includes context about which operation failed.

```typescript
/** Fetch a user by ID from the database. */
async function getUserById(id: string): Promise<User> {
  try {
    const user = await db.users.findUnique({ where: { id } });
    if (!user) {
      throw new Error(`User not found: ${id}`);
    }
    return user;
  } catch (error) {
    throw new Error(`Failed to fetch user ${id}: ${(error as Error).message}`);
  }
}
```

---

## Input Validation

- **Never trust user data.** Validate and sanitise every input at the boundary
  (API route handler, form submission, CLI argument).
- Use a schema validation library (e.g. Zod, Joi) for request bodies.
- Return `400 Bad Request` with a clear message when validation fails.

---

## Secrets & Configuration

- **Never hardcode secrets, API keys, or credentials.**
- Always read sensitive values from `process.env`.
- Document every required environment variable in a `.env.example` file.
- Use a config module that fails fast on startup if a required variable is
  missing.

---

## Documentation — JSDoc

Every exported function, class, and type must have a JSDoc comment describing:

1. What it does (one-line summary).
2. `@param` for each parameter.
3. `@returns` what the function returns.
4. `@throws` if it can throw.

```typescript
/**
 * Calculate the total price including tax.
 *
 * @param subtotal - The pre-tax amount in cents.
 * @param taxRate  - The tax rate as a decimal (e.g. 0.05 for 5%).
 * @returns The total amount in cents, rounded to the nearest integer.
 * @throws {RangeError} If subtotal is negative.
 */
function calculateTotal(subtotal: number, taxRate: number): number {
  if (subtotal < 0) {
    throw new RangeError('Subtotal must not be negative');
  }
  return Math.round(subtotal * (1 + taxRate));
}
```

---

## Error Handling

- Always use `try`/`catch`; never silently swallow errors.
- Log the full error (including stack trace) at the point of capture.
- Return user-facing error messages that are helpful but do **not** leak
  internal details (file paths, SQL queries, stack traces).
- Use custom error classes when different callers need to distinguish error
  types.

---

## Function Size

- Keep functions under **30 lines** of logic (excluding JSDoc and blank lines).
- If a function grows beyond 30 lines, extract helper functions with clear
  names.
- Prefer pure functions where possible.

---

## Testing

- **Every new function must ship with at least one unit test.**
- Co-locate tests: `user-service.ts` → `user-service.test.ts`.
- Follow the **Arrange → Act → Assert** pattern.
- Name tests descriptively: `it('returns 404 when the user does not exist')`.
- Mock external I/O (database, HTTP, file system) at the boundary.
- Aim for ≥ 80 % line coverage on new code.

---

## Security Defaults

- Sanitise output to prevent XSS when rendering user-generated content.
- Use parameterised queries or an ORM to prevent SQL injection.
- Set `HttpOnly`, `Secure`, and `SameSite=Strict` on authentication cookies.
- Enable CORS only for explicitly allowed origins.
- Never log secrets, tokens, or PII.

---

## Git & PR Conventions

- Follow [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `ci:`.
- One logical change per commit.
- PRs must pass CI and receive at least one approval before merge.

---

## Summary Checklist (quick reference)

| Rule                                 | Enforced |
|--------------------------------------|----------|
| async/await only                     | ✅       |
| Input validation at boundaries       | ✅       |
| Secrets via process.env              | ✅       |
| JSDoc on every export                | ✅       |
| try/catch with context               | ✅       |
| camelCase vars, PascalCase components| ✅       |
| Unit test with every new function    | ✅       |
| Functions ≤ 30 lines                 | ✅       |
