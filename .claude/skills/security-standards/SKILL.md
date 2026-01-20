---
name: security-standards
description: Security standards and best practices from ANTIGRAVITY v4.2. AuthZ patterns, rate limiting, CORS, CSP, input validation. Use for security reviews, implementing auth, or hardening applications.
allowed-tools: Read, Write, Edit, Grep, Glob
version: 1.0
priority: P2-CRITICAL
source: ANTIGRAVITY Engineering Standards v4.2
---

# Security Standards

> **ANTIGRAVITY v4.2** - Security is non-negotiable. These rules are mandatory for production code.

---

## 1. AuthZ > AuthN (Authorization Over Authentication)

### The Principle

| Concept | Description |
|---------|-------------|
| **AuthN** (Authentication) | "User is logged in" |
| **AuthZ** (Authorization) | "User owns/can access this resource" |

**AuthN is NOT enough.** Every protected resource must verify ownership, not just authentication.

```typescript
// ❌ AuthN only - INSECURE
async function getDocument(req) {
  if (!req.user) throw new Unauthorized();
  return db.documents.findById(req.params.id); // Any logged-in user can access ANY doc!
}

// ✅ AuthZ - REQUIRED
async function getDocument(req) {
  if (!req.user) throw new Unauthorized();
  const doc = await db.documents.findById(req.params.id);
  if (doc.ownerId !== req.user.id) throw new Forbidden(); // Ownership check
  return doc;
}
```

### AuthZ Checklist

| Check | Implementation |
|-------|---------------|
| **Resource Ownership** | `resource.ownerId === user.id` |
| **Role-Based Access** | `user.role in resource.allowedRoles` |
| **Tenant Isolation** | `resource.tenantId === user.tenantId` |
| **Permission Scopes** | `user.permissions.includes(requiredScope)` |

---

## 2. Rate Limiting (MANDATORY)

### Where Required

| Endpoint Type | Requirement |
|---------------|------------|
| **Public APIs** | REQUIRED |
| **Auth endpoints** | REQUIRED (stricter) |
| **File uploads** | REQUIRED |
| **Internal APIs** | Recommended |

### Implementation

```typescript
// Required response for rate-limited requests
// HTTP 429 Too Many Requests
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later.",
    "retryAfter": 60 // seconds
  }
}

// Required headers
Retry-After: 60
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640000000
```

### Rate Limit Tiers

| Endpoint | Limit | Window |
|----------|-------|--------|
| Auth (login/register) | 5 attempts | 15 min |
| Password reset | 3 attempts | 1 hour |
| API (authenticated) | 100 requests | 1 min |
| API (public) | 20 requests | 1 min |

---

## 3. CORS Configuration

### Rules

| Rule | Requirement |
|------|-------------|
| **Explicit Allowlist** | List specific origins |
| **No Wildcards in Prod** | Never `Access-Control-Allow-Origin: *` |
| **Credentials Require Origin** | If credentials, must specify origin |

```typescript
// ❌ Wildcard - FORBIDDEN in production
cors({ origin: '*' })

// ❌ Reflecting origin - INSECURE
cors({ origin: req.headers.origin })

// ✅ Explicit allowlist - REQUIRED
const ALLOWED_ORIGINS = [
  'https://app.example.com',
  'https://admin.example.com',
];

cors({
  origin: (origin, callback) => {
    if (!origin || ALLOWED_ORIGINS.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('CORS not allowed'));
    }
  },
  credentials: true,
});
```

---

## 4. Content Security Policy (CSP)

### Rules

| Rule | Requirement |
|------|-------------|
| **No unsafe-inline** | Scripts must be external or nonce-based |
| **No unsafe-eval** | No dynamic code execution |
| **Strict Sources** | Whitelist script sources |

```typescript
// ✅ Strict CSP - RECOMMENDED
const cspHeader = {
  'Content-Security-Policy': [
    "default-src 'self'",
    "script-src 'self' 'nonce-{RANDOM}'", // Nonce for inline scripts
    "style-src 'self' 'unsafe-inline'",   // Inline styles often needed
    "img-src 'self' data: https:",
    "font-src 'self'",
    "connect-src 'self' https://api.example.com",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'",
  ].join('; ')
};
```

### For Next.js

```javascript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline';"
  },
  {
    key: 'X-Frame-Options',
    value: 'DENY'
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff'
  }
];
```

---

## 5. SQL Injection Prevention

### Rules

| Rule | Implementation |
|------|---------------|
| **Parameterized Queries** | ALWAYS use placeholders |
| **ORMs Preferred** | Use Prisma, Drizzle, etc. |
| **No String Concat** | Never concatenate user input |

```typescript
// ❌ SQL Injection - VULNERABLE
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ❌ String interpolation - VULNERABLE
const query = `SELECT * FROM users WHERE name = '${userName}'`;

// ✅ Parameterized - SAFE
const result = await db.query(
  'SELECT * FROM users WHERE id = $1',
  [userId]
);

// ✅ ORM - SAFE
const user = await prisma.user.findUnique({
  where: { id: userId }
});
```

---

## 6. Input Validation

### Rules

| Rule | Where |
|------|-------|
| **Validate at Entry** | API boundaries, form submissions |
| **Type Coercion** | Parse and validate types |
| **Sanitize Output** | HTML escape before rendering |

### Schema Validation (Zod)

```typescript
import { z } from 'zod';

// Define schema at boundary
const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150).optional(),
});

// Validate in controller
async function createUser(req, res) {
  const result = CreateUserSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      error: { code: 'VALIDATION_ERROR', details: result.error.issues }
    });
  }

  // result.data is now typed and validated
  await userService.create(result.data);
}
```

---

## 7. Secret Management

### Rules

| Rule | Implementation |
|------|---------------|
| **No Hardcoded Secrets** | Use environment variables |
| **No Secrets in Git** | Use .gitignore, .env.example |
| **Rotate Regularly** | Automate secret rotation |
| **Least Privilege** | Minimal scopes per secret |

```bash
# .gitignore - REQUIRED
.env
.env.local
.env.*.local
*.pem
*.key

# .env.example - Template only, no real values
DATABASE_URL=postgresql://user:password@localhost:5432/db
API_KEY=your-api-key-here
```

### Never Log Secrets

```typescript
// ❌ Logging secrets - FORBIDDEN
console.log('Config:', { apiKey, dbPassword });

// ✅ Redact in logs - REQUIRED
console.log('Config:', {
  apiKey: '[REDACTED]',
  dbUrl: redactConnectionString(dbUrl)
});
```

---

## 8. XSS Prevention

### Rules

| Context | Protection |
|---------|-----------|
| **React/JSX** | Auto-escaped by default |
| **dangerouslySetInnerHTML** | Sanitize with DOMPurify |
| **URL parameters** | Validate and encode |
| **JSON in HTML** | JSON.stringify + escape |

```typescript
// React auto-escapes
<div>{userInput}</div> // Safe

// ❌ Dangerous - requires sanitization
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ✅ Sanitized - if HTML is required
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

---

## 9. Security Headers Checklist

| Header | Value | Purpose |
|--------|-------|---------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Force HTTPS |
| `X-Frame-Options` | `DENY` | Prevent clickjacking |
| `X-Content-Type-Options` | `nosniff` | Prevent MIME sniffing |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Control referrer |
| `Permissions-Policy` | `camera=(), microphone=()` | Disable features |

---

## 10. Security Anti-Patterns

| Don't | Do |
|-------|-----|
| Store passwords in plaintext | Use bcrypt/argon2 with salt |
| Use MD5/SHA1 for passwords | Use bcrypt (cost 12+) |
| Trust client-side validation | Always validate server-side |
| Expose stack traces | Log internally, show generic errors |
| Use sequential IDs | Use UUIDs for public-facing IDs |
| Store sessions in localStorage | Use httpOnly cookies |

---

## Quick Reference

### Security Checklist

- [ ] AuthZ checks on all protected resources
- [ ] Rate limiting on public endpoints
- [ ] CORS explicit allowlist (no wildcards)
- [ ] CSP configured (no unsafe-inline for scripts)
- [ ] Parameterized queries / ORM only
- [ ] Input validation at API boundaries
- [ ] Secrets in environment variables
- [ ] Security headers configured
- [ ] No sensitive data in logs

---

> **Remember:** Security is not a feature, it's a requirement. Every vulnerability is a potential breach.
