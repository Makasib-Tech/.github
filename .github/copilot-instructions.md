# Makasib-Tech — Copilot Coding Instructions

These instructions apply **org-wide** to every repository under the Makasib-Tech organization.
Copilot must follow these standards when generating, suggesting, or reviewing code.

---

## Default Stack

- **Backend:** Node.js with TypeScript (strict mode)
- **Frontend:** React with TypeScript
- **APIs:** RESTful APIs (Express/Fastify)
- **Runtime:** Node.js 20 LTS
- **Package Manager:** npm

---

## Code Style & Naming

- Use **camelCase** for variables, functions, and method names
- Use **PascalCase** for classes, interfaces, types, enums, and React components
- Use **UPPER_SNAKE_CASE** for constants and environment variable names
- File names: **kebab-case** for modules (`user-service.ts`), **PascalCase** for React components (`UserProfile.tsx`)
- Always use **single quotes** for strings in TypeScript/JavaScript
- Always use **strict equality** (`===` / `!==`), never loose equality
- Maximum line length: **100 characters**

---

## Async & Control Flow

- **Always** use `async/await` — never use raw callbacks or `.then()` chains
- Every async function must have a `try/catch` block with a meaningful error message
- Never swallow errors silently — always log or rethrow with context

```typescript
// ✅ Correct
async function fetchUser(id: string): Promise<User> {
  try {
    const user = await userRepository.findById(id);
    if (!user) {
      throw new Error(`User not found: ${id}`);
    }
    return user;
  } catch (error) {
    throw new Error(`Failed to fetch user ${id}: ${(error as Error).message}`);
  }
}

// ❌ Wrong — never do this
function fetchUser(id: string) {
  return userRepository.findById(id).then(user => user);
}
```

---

## Input Validation & Security

- **Never trust user input** — validate and sanitize all inputs at API boundaries
- Use a validation library (e.g., `zod`, `joi`) for request body/params validation
- **Never hardcode secrets** — always read from `process.env`
- Always use parameterized queries — never concatenate SQL strings
- Escape HTML output to prevent XSS
- Validate content types and reject unexpected payloads

---

## Documentation

- Every exported function, class, and method **must** have a JSDoc comment
- JSDoc must include `@param`, `@returns`, and `@throws` where applicable
- Keep comments meaningful — don't restate what the code already says

```typescript
/**
 * Retrieves a user by their unique identifier.
 *
 * @param id - The unique user ID
 * @returns The user object if found
 * @throws Error if the user does not exist
 */
async function getUser(id: string): Promise<User> {
  // ...
}
```

---

## Functions & Modularity

- Prefer **small, focused functions** — aim for under 30 lines per function
- Each function should do **one thing** and do it well
- Extract reusable logic into shared utility modules
- Avoid deeply nested code — use early returns to flatten control flow

---

## Error Handling

- Always use `try/catch` around async operations
- Include context in error messages: what failed, which resource, and why
- Use custom error classes for domain-specific errors
- Never expose internal stack traces in API responses — return user-friendly messages

```typescript
class NotFoundError extends Error {
  constructor(resource: string, id: string) {
    super(`${resource} with id '${id}' was not found`);
    this.name = 'NotFoundError';
  }
}
```

---

## Testing

- **Every new function must have a co-located unit test**
- Test files live next to source files: `user-service.ts` → `user-service.test.ts`
- Use descriptive test names: `it('should return 404 when user does not exist')`
- Test both happy paths and error cases
- Mock external dependencies — never call real APIs in unit tests
- Aim for **80%+ code coverage** on all modules

---

## Project Structure (Default)

```
src/
├── controllers/    # Route handlers
├── services/       # Business logic
├── repositories/   # Data access layer
├── middlewares/     # Express/Fastify middleware
├── utils/          # Shared helpers
├── types/          # TypeScript type definitions
├── config/         # Configuration loaders
└── __tests__/      # Integration tests (unit tests are co-located)
```

---

## Dependencies & Environment

- Keep dependencies minimal — justify every new package
- Pin exact versions in `package.json` (no `^` or `~` unless intentional)
- Use `.env` files for local development; never commit `.env` files
- Always provide a `.env.example` with all required variable names (no values)

---

## Git & CI

- Follow **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- All code must pass linting and tests before merge
- Do not disable ESLint rules without a code-review-approved comment
- Keep PRs small and focused — one feature or fix per PR
