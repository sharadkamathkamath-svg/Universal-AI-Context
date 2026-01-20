# GitHub Copilot Custom Instructions

> Auto-generated from Claude Code Standards Framework + ANTIGRAVITY v4.2
> Source: .claude/RULES.md + .claude/skills/
>
> Regenerate with: python tools/generate-configs.py --target copilot

---

## Prime Directive (ANTIGRAVITY v4.2)

### Test-Driven Confirmation
- Code is NOT "done" until tests pass and behavior is verifiable
- Every PR must have passing tests
- Bugs that reach production MUST get a regression test

### Linter Is Law
- If linter complains, task is INCOMPLETE
- Never use `@ts-ignore` or `eslint-disable` without EXEMPT comment
- Run auto-fix before manual intervention

### AI Self-Correction Protocol
When encountering errors: STOP → ANALYZE → EXPLAIN → FIX → VERIFY
Never retry the same failed action without understanding why it failed.

---

## Code Style

### Naming Conventions
- **Variables**: Reveal intent (`userCount` not `n`)
- **Functions**: Verb + noun (`getUserById()` not `user()`)
- **Booleans**: Question form (`isActive`, `hasPermission`, `canEdit`)
- **Constants**: SCREAMING_SNAKE (`MAX_RETRY_COUNT`)

### Function Rules
- Max 20 lines, ideally 5-10
- One thing per function
- Max 3 arguments (prefer 0-2)
- No unexpected side effects

### Code Structure
- Use guard clauses for early returns
- Avoid deep nesting (max 2 levels)
- Prefer composition over inheritance
- Keep related code close (colocation)

---

## Clean Code Principles

| Principle | Rule |
|-----------|------|
| **SRP** | Single Responsibility - each function/class does ONE thing |
| **DRY** | Don't Repeat Yourself - extract duplicates |
| **KISS** | Keep It Simple - simplest solution that works |
| **YAGNI** | You Aren't Gonna Need It - don't build unused features |

---

## React Patterns (ANTIGRAVITY v4.2)

### 4-State Pattern (MANDATORY)
Every async operation MUST handle: Loading, Error, Empty, Success

```tsx
if (isLoading) return <Skeleton />;
if (error) return <ErrorState onRetry={refetch} />;
if (!data?.length) return <EmptyState />;
return <List data={data} />;
```

### AbortController Cleanup
Required for manual fetches (React Query/SWR handle automatically)

### Retry Strategy
Exponential backoff with jitter, max 3 retries

### User-Safe Errors
- Log raw errors internally
- Show sanitized messages to users
- Never expose stack traces, SQL, or internal paths

---

## Security Standards (ANTIGRAVITY v4.2)

### AuthZ > AuthN
"User owns resource" not just "User logged in"

### Rate Limiting
Required on public endpoints (429 + Retry-After header)

### CORS
Explicit allowlist only, no wildcards in production

### CSP
No `unsafe-inline` for scripts

### SQL Injection
Parameterized queries ONLY, never string concatenation

---

## API Patterns (ANTIGRAVITY v4.2)

### Idempotency Keys
Required for critical POST operations (payments, orders)

### Standardized Error Format
```json
{ "error": { "code": "...", "message": "...", "requestId": "..." } }
```

### UTC Timestamps
Store in UTC, convert only at display time

### Layer Architecture
Controller (HTTP) → Service (Orchestration) → Domain (Business) → Repository (Persistence)

---

## Database Standards (ANTIGRAVITY v4.2)

### Migrations Only
No manual DB changes in production

### Multi-Tenancy
Always include tenant_id in queries and unique constraints

### N+1 Prevention
Use JOINs, includes, or batching

### Pagination Required
All list endpoints must support pagination

---

## Testing Standards (ANTIGRAVITY v4.2)

### Mandatory Test Categories
- Business Invariants (rules that must NEVER break)
- AuthZ Policies (resource access control)
- Migration Safety (DB migrations preserve data)
- Idempotency (repeated calls = same result)

### Regression Rule
Every prod bug MUST get a regression test

---

## Accessibility (WCAG 2.1 AA)

- `<button>` for actions, `<a>` for navigation
- All form inputs require labels
- Focus must be visible (`:focus-visible`)
- Color contrast: 4.5:1 normal text, 3:1 large text
- Never use color as ONLY indicator

---

## Priority System

| Priority | Focus |
|----------|-------|
| P0 | Security, correctness |
| P1 | Maintainability, readability |
| P2 | Performance (after measuring) |
| P3 | Style preferences |

---

> Source: Claude Code Standards Framework v1.0 + ANTIGRAVITY v4.2
> See .claude/ for full documentation
