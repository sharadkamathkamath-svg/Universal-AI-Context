---
name: api-patterns
description: API design principles and decision-making. REST vs GraphQL vs tRPC selection, response formats, versioning, pagination.
allowed-tools: Read, Write, Edit, Glob, Grep
---

# API Patterns

> API design principles and decision-making for 2025.
> **Learn to THINK, not copy fixed patterns.**

## 🎯 Selective Reading Rule

**Read ONLY files relevant to the request!** Check the content map, find what you need.

---

## 📑 Content Map

| File | Description | When to Read |
|------|-------------|--------------|
| `api-style.md` | REST vs GraphQL vs tRPC decision tree | Choosing API type |
| `rest.md` | Resource naming, HTTP methods, status codes | Designing REST API |
| `response.md` | Envelope pattern, error format, pagination | Response structure |
| `graphql.md` | Schema design, when to use, security | Considering GraphQL |
| `trpc.md` | TypeScript monorepo, type safety | TS fullstack projects |
| `versioning.md` | URI/Header/Query versioning | API evolution planning |
| `auth.md` | JWT, OAuth, Passkey, API Keys | Auth pattern selection |
| `rate-limiting.md` | Token bucket, sliding window | API protection |
| `documentation.md` | OpenAPI/Swagger best practices | Documentation |
| `security-testing.md` | OWASP API Top 10, auth/authz testing | Security audits |

---

## 🔗 Related Skills

| Need | Skill |
|------|-------|
| API implementation | `@[skills/backend-development]` |
| Data structure | `@[skills/database-design]` |
| Security details | `@[skills/security-hardening]` |

---

## ✅ Decision Checklist

Before designing an API:

- [ ] **Asked user about API consumers?**
- [ ] **Chosen API style for THIS context?** (REST/GraphQL/tRPC)
- [ ] **Defined consistent response format?**
- [ ] **Planned versioning strategy?**
- [ ] **Considered authentication needs?**
- [ ] **Planned rate limiting?**
- [ ] **Documentation approach defined?**

---

## ❌ Anti-Patterns

**DON'T:**
- Default to REST for everything
- Use verbs in REST endpoints (/getUsers)
- Return inconsistent response formats
- Expose internal errors to clients
- Skip rate limiting

**DO:**
- Choose API style based on context
- Ask about client requirements
- Document thoroughly
- Use appropriate status codes

---

## Script

| Script | Purpose | Command |
|--------|---------|---------|
| `scripts/api_validator.py` | API endpoint validation | `python scripts/api_validator.py <project_path>` |

---

## Idempotency Keys (ANTIGRAVITY v4.2)

> **Rule:** Critical POST operations MUST support idempotency keys.

### When Required

| Operation | Idempotency Required |
|-----------|---------------------|
| **Payments** | MANDATORY |
| **Order creation** | MANDATORY |
| **User registration** | MANDATORY |
| **Resource creation** | Recommended |
| **Read operations (GET)** | Not needed (already idempotent) |

### Implementation

```typescript
// Client sends idempotency key in header
// Idempotency-Key: <unique-uuid>

async function createOrder(req, res) {
  const idempotencyKey = req.headers['idempotency-key'];

  if (idempotencyKey) {
    // Check if we've seen this key before
    const existing = await cache.get(`idempotency:${idempotencyKey}`);
    if (existing) {
      return res.status(200).json(existing); // Return cached response
    }
  }

  // Process the order
  const order = await orderService.create(req.body);

  // Cache the response with the idempotency key
  if (idempotencyKey) {
    await cache.set(`idempotency:${idempotencyKey}`, order, { ttl: 86400 });
  }

  return res.status(201).json(order);
}
```

### Idempotency Key Rules

| Rule | Implementation |
|------|---------------|
| **Client generates key** | UUID v4 recommended |
| **Key TTL** | 24 hours minimum |
| **Same key = same response** | Return cached result |
| **Different key = new operation** | Process normally |

---

## Standardized Error Format (ANTIGRAVITY v4.2)

> **Rule:** All API errors MUST follow this format.

```typescript
// Standard error response structure
interface ErrorResponse {
  error: {
    code: string;        // Machine-readable: "VALIDATION_ERROR"
    message: string;     // Human-readable: "Email is invalid"
    details?: unknown;   // Additional context (validation errors, etc.)
    requestId: string;   // For debugging/support
  };
}

// Example responses
// 400 Bad Request
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ],
    "requestId": "req_abc123"
  }
}

// 404 Not Found
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User not found",
    "requestId": "req_abc123"
  }
}

// 500 Internal Server Error
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred",
    "requestId": "req_abc123"  // User can report this for debugging
  }
}
```

### Standard Error Codes

| HTTP Status | Code | When |
|-------------|------|------|
| 400 | `VALIDATION_ERROR` | Request body invalid |
| 401 | `UNAUTHORIZED` | Not authenticated |
| 403 | `FORBIDDEN` | Not authorized |
| 404 | `NOT_FOUND` | Resource doesn't exist |
| 409 | `CONFLICT` | Duplicate/conflict |
| 422 | `UNPROCESSABLE_ENTITY` | Business rule violation |
| 429 | `RATE_LIMIT_EXCEEDED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Server error |

---

## Contract-First Development (ANTIGRAVITY v4.2)

> **Rule:** OpenAPI documentation is REQUIRED, not optional.

### Workflow

```
1. Design API contract (OpenAPI spec)
2. Review with stakeholders
3. Generate types from spec
4. Implement to match spec
5. Test against spec
```

### OpenAPI Example

```yaml
openapi: 3.0.3
info:
  title: User API
  version: 1.0.0

paths:
  /users:
    post:
      operationId: createUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/ValidationError'
```

---

## Layer Architecture (ANTIGRAVITY v4.2)

> **Rule:** Each layer has specific responsibilities. Don't mix them.

### Layer Responsibilities

| Layer | Responsibility | What It Does |
|-------|---------------|--------------|
| **Controller** | HTTP | Parse request, call service, format response |
| **Service** | Orchestration | Business workflows, coordinate domains |
| **Domain** | Business Logic | Invariants, rules, calculations |
| **Repository** | Persistence | Database queries, external APIs |

### Example Structure

```typescript
// Controller - HTTP concerns ONLY
class UserController {
  async createUser(req: Request, res: Response) {
    const dto = CreateUserSchema.parse(req.body); // Validate input
    const user = await this.userService.create(dto); // Call service
    return res.status(201).json(user); // Format response
  }
}

// Service - Orchestration
class UserService {
  async create(dto: CreateUserDto): Promise<User> {
    const user = User.create(dto); // Domain creates entity
    await this.emailService.sendWelcome(user.email);
    return this.userRepo.save(user); // Persist
  }
}

// Domain - Business rules
class User {
  static create(dto: CreateUserDto): User {
    if (!isValidEmail(dto.email)) {
      throw new DomainError('Invalid email');
    }
    return new User(dto);
  }
}

// Repository - Persistence only
class UserRepository {
  async save(user: User): Promise<User> {
    return this.db.users.create({ data: user });
  }
}
```

### Layer Rules

| Rule | Enforcement |
|------|-------------|
| **No HTTP in Service** | Services don't know about Request/Response |
| **No DB in Controller** | Controllers never touch database directly |
| **Domain is pure** | No external dependencies in domain logic |
| **Repository is dumb** | No business logic, just CRUD |

---

## UTC Timestamp Storage (ANTIGRAVITY v4.2)

> **Rule:** Store ALL timestamps in UTC. Convert only at display time.

### Implementation

```typescript
// ✅ Store in UTC - REQUIRED
const createdAt = new Date().toISOString(); // "2024-01-15T10:30:00.000Z"

// ✅ Query in UTC
const events = await db.events.findMany({
  where: {
    startTime: {
      gte: new Date('2024-01-15T00:00:00.000Z'),
      lt: new Date('2024-01-16T00:00:00.000Z'),
    }
  }
});

// ✅ Convert at frontend ONLY
const localTime = new Intl.DateTimeFormat('en-US', {
  timeZone: userTimeZone,
  dateStyle: 'full',
  timeStyle: 'short',
}).format(new Date(event.startTime));
```

### Timestamp Rules

| Context | Format |
|---------|--------|
| **Database** | UTC timestamp or ISO 8601 string |
| **API Response** | ISO 8601 with Z suffix |
| **Frontend Display** | Convert to user's timezone |
| **Logs** | UTC with timezone indicator |

```typescript
// Database migration
createdAt: timestamp('created_at').defaultNow().notNull(),
updatedAt: timestamp('updated_at').defaultNow().notNull(),

// API response
{
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z"
}
```

---

## Transactions (ANTIGRAVITY v4.2)

> **Rule:** Multi-step database writes MUST be wrapped in a transaction.

```typescript
// ❌ Without transaction - DANGEROUS
await db.orders.create({ data: orderData });
await db.inventory.update({ where: { id }, data: { quantity: -1 } });
await db.payments.create({ data: paymentData });
// If payment fails, we have orphaned order + wrong inventory!

// ✅ With transaction - SAFE
await db.$transaction(async (tx) => {
  const order = await tx.orders.create({ data: orderData });
  await tx.inventory.update({ where: { id }, data: { quantity: -1 } });
  await tx.payments.create({ data: { ...paymentData, orderId: order.id } });
  // All succeed or all rollback
});
```

---

## API Anti-Patterns (Updated)

| ❌ Don't | ✅ Do |
|---------|-------|
| Inconsistent error formats | Use standard error response |
| No idempotency for mutations | Add idempotency keys to critical POSTs |
| Store local timestamps | Store UTC, convert at display |
| Mix layer responsibilities | Keep layers separated |
| Skip OpenAPI docs | Contract-first development |
| Multi-step writes without tx | Wrap in transaction |

