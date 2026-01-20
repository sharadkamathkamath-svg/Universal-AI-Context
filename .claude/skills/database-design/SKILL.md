---
name: database-design
description: Database design principles and decision-making. Schema design, indexing strategy, ORM selection, serverless databases.
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Database Design

> **Learn to THINK, not copy SQL patterns.**

## 🎯 Selective Reading Rule

**Read ONLY files relevant to the request!** Check the content map, find what you need.

| File | Description | When to Read |
|------|-------------|--------------|
| `database-selection.md` | PostgreSQL vs Neon vs Turso vs SQLite | Choosing database |
| `orm-selection.md` | Drizzle vs Prisma vs Kysely | Choosing ORM |
| `schema-design.md` | Normalization, PKs, relationships | Designing schema |
| `indexing.md` | Index types, composite indexes | Performance tuning |
| `optimization.md` | N+1, EXPLAIN ANALYZE | Query optimization |
| `migrations.md` | Safe migrations, serverless DBs | Schema changes |

---

## ⚠️ Core Principle

- ASK user for database preferences when unclear
- Choose database/ORM based on CONTEXT
- Don't default to PostgreSQL for everything

---

## Decision Checklist

Before designing schema:

- [ ] Asked user about database preference?
- [ ] Chosen database for THIS context?
- [ ] Considered deployment environment?
- [ ] Planned index strategy?
- [ ] Defined relationship types?

---

## Anti-Patterns

❌ Default to PostgreSQL for simple apps (SQLite may suffice)
❌ Skip indexing
❌ Use SELECT * in production
❌ Store JSON when structured data is better
❌ Ignore N+1 queries

---

## Migration Safety (ANTIGRAVITY v4.2)

> **Rule:** No manual database changes in production. Ever.

### Migration Principles

| Principle | Rule |
|-----------|------|
| **Migrations Only** | All schema changes via versioned migrations |
| **Rollback Required** | Every migration needs a down-migration |
| **Test Migrations** | Run against prod-like data before deploy |
| **One Change Per Migration** | Atomic, reversible changes |

### Safe Backfill Pattern

When adding columns that need data:

```sql
-- Step 1: Add column as NULLABLE (safe, no lock)
ALTER TABLE users ADD COLUMN full_name VARCHAR(200);

-- Step 2: Backfill data (can be done in batches)
UPDATE users SET full_name = first_name || ' ' || last_name
WHERE full_name IS NULL;

-- Step 3: Add NOT NULL constraint (after backfill complete)
ALTER TABLE users ALTER COLUMN full_name SET NOT NULL;
```

**Never do this:**
```sql
-- ❌ Adding NOT NULL column with default locks entire table
ALTER TABLE users ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';
```

### Zero-Downtime Migrations (Expand-Contract)

For breaking schema changes:

```
Phase 1: EXPAND
├── Add new column/table alongside old
├── Write to BOTH old and new
└── Read from old

Phase 2: MIGRATE
├── Backfill new from old
└── Verify data consistency

Phase 3: CONTRACT
├── Switch reads to new
├── Stop writing to old
└── Remove old column/table (later migration)
```

### Rollback Strategy

```typescript
// Every migration file
export const up = async (db) => {
  await db.schema.alterTable('users', (t) => {
    t.addColumn('status', 'varchar(20)');
  });
};

export const down = async (db) => {
  await db.schema.alterTable('users', (t) => {
    t.dropColumn('status');
  });
};
```

---

## Multi-Tenancy (ANTIGRAVITY v4.2)

> **Rule:** Tenant data isolation is non-negotiable.

### Scoping Strategies

| Strategy | Use Case | Implementation |
|----------|----------|----------------|
| **Column-based** | Simple multi-tenancy | `tenant_id` on every table |
| **Schema-based** | Strong isolation | Separate schema per tenant |
| **Database-based** | Maximum isolation | Separate DB per tenant |

### Column-Based (Most Common)

```typescript
// ❌ Leaking data - DANGEROUS
const users = await db.users.findMany({
  where: { role: 'admin' }
});

// ✅ Tenant-scoped - REQUIRED
const users = await db.users.findMany({
  where: {
    tenantId: ctx.tenantId, // ALWAYS include
    role: 'admin'
  }
});
```

### Repository Pattern for Enforcement

```typescript
// Wrap all DB access with tenant scoping
class TenantRepository<T> {
  constructor(
    private db: Database,
    private tenantId: string
  ) {}

  async findMany(where: Partial<T>) {
    return this.db.findMany({
      ...where,
      tenantId: this.tenantId // Automatically injected
    });
  }

  async create(data: T) {
    return this.db.create({
      ...data,
      tenantId: this.tenantId // Automatically injected
    });
  }
}
```

### Row-Level Security (RLS) - PostgreSQL

```sql
-- Enable RLS
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Create policy
CREATE POLICY tenant_isolation ON documents
  USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- Set tenant context per request
SET app.current_tenant = 'tenant-uuid-here';
```

### Multi-Tenant Rules

| Rule | Implementation |
|------|---------------|
| **Include tenant_id in unique indexes** | `UNIQUE(tenant_id, email)` not `UNIQUE(email)` |
| **No cross-tenant JOINs** | Forbidden - each tenant is isolated |
| **Background jobs need tenant context** | Explicit `tenantId` parameter required |
| **Audit tenant access** | Log tenant context for debugging |

```sql
-- ✅ Tenant-aware unique constraint
CREATE UNIQUE INDEX idx_users_email_tenant
ON users (tenant_id, email);

-- ❌ Global unique - allows email collision across tenants
CREATE UNIQUE INDEX idx_users_email ON users (email);
```

### Tenant Context in Background Jobs

```typescript
// ❌ Missing tenant context - BROKEN
queue.add('sendEmail', { userId: '123' });

// ✅ Explicit tenant context - REQUIRED
queue.add('sendEmail', {
  tenantId: ctx.tenantId, // Always pass tenant
  userId: '123'
});

// In job processor
async function processJob(job) {
  const { tenantId, userId } = job.data;
  const repo = new TenantRepository(db, tenantId);
  // Now safely scoped to tenant
}
```

---

## Database Anti-Patterns (Updated)

| ❌ Don't | ✅ Do |
|---------|-------|
| Manual prod DB changes | Use versioned migrations |
| Add NOT NULL without backfill | Add nullable → backfill → constrain |
| Global unique constraints | Include tenant_id in unique indexes |
| Query without tenant scope | Always include tenant context |
| Background jobs without tenant | Explicit tenantId in job data |
| Cross-tenant JOINs | Strictly forbidden |
