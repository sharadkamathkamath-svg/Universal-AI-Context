---
name: testing-patterns
description: Testing patterns and principles. Unit, integration, mocking strategies.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# Testing Patterns

> Principles for reliable test suites.

---

## 1. Testing Pyramid

```
        /\          E2E (Few)
       /  \         Critical flows
      /----\
     /      \       Integration (Some)
    /--------\      API, DB queries
   /          \
  /------------\    Unit (Many)
                    Functions, classes
```

---

## 2. AAA Pattern

| Step | Purpose |
|------|---------|
| **Arrange** | Set up test data |
| **Act** | Execute code under test |
| **Assert** | Verify outcome |

---

## 3. Test Type Selection

### When to Use Each

| Type | Best For | Speed |
|------|----------|-------|
| **Unit** | Pure functions, logic | Fast (<50ms) |
| **Integration** | API, DB, services | Medium |
| **E2E** | Critical user flows | Slow |

---

## 4. Unit Test Principles

### Good Unit Tests

| Principle | Meaning |
|-----------|---------|
| Fast | < 100ms each |
| Isolated | No external deps |
| Repeatable | Same result always |
| Self-checking | No manual verification |
| Timely | Written with code |

### What to Unit Test

| Test | Don't Test |
|------|------------|
| Business logic | Framework code |
| Edge cases | Third-party libs |
| Error handling | Simple getters |

---

## 5. Integration Test Principles

### What to Test

| Area | Focus |
|------|-------|
| API endpoints | Request/response |
| Database | Queries, transactions |
| External services | Contracts |

### Setup/Teardown

| Phase | Action |
|-------|--------|
| Before All | Connect resources |
| Before Each | Reset state |
| After Each | Clean up |
| After All | Disconnect |

---

## 6. Mocking Principles

### When to Mock

| Mock | Don't Mock |
|------|------------|
| External APIs | The code under test |
| Database (unit) | Simple dependencies |
| Time/random | Pure functions |
| Network | In-memory stores |

### Mock Types

| Type | Use |
|------|-----|
| Stub | Return fixed values |
| Spy | Track calls |
| Mock | Set expectations |
| Fake | Simplified implementation |

---

## 7. Test Organization

### Naming

| Pattern | Example |
|---------|---------|
| Should behavior | "should return error when..." |
| When condition | "when user not found..." |
| Given-when-then | "given X, when Y, then Z" |

### Grouping

| Level | Use |
|-------|-----|
| describe | Group related tests |
| it/test | Individual case |
| beforeEach | Common setup |

---

## 8. Test Data

### Strategies

| Approach | Use |
|----------|-----|
| Factories | Generate test data |
| Fixtures | Predefined datasets |
| Builders | Fluent object creation |

### Principles

- Use realistic data
- Randomize non-essential values (faker)
- Share common fixtures
- Keep data minimal

---

## 9. Best Practices

| Practice | Why |
|----------|-----|
| One assert per test | Clear failure reason |
| Independent tests | No order dependency |
| Fast tests | Run frequently |
| Descriptive names | Self-documenting |
| Clean up | Avoid side effects |

---

## 10. Anti-Patterns

| ❌ Don't | ✅ Do |
|----------|-------|
| Test implementation | Test behavior |
| Duplicate test code | Use factories |
| Complex test setup | Simplify or split |
| Ignore flaky tests | Fix root cause |
| Skip cleanup | Reset state |

---

## 11. Mandatory Test Categories (ANTIGRAVITY v4.2)

> **Rule:** These test categories are MANDATORY for production code.

### Required Test Categories

| Category | What to Test | Why |
|----------|-------------|-----|
| **Business Invariants** | Core rules that must NEVER break | Money calculations, permissions |
| **AuthZ Policies** | Resource access control | Security boundary |
| **Migration Safety** | DB migrations don't lose data | Data integrity |
| **Idempotency** | Repeated calls produce same result | API reliability |

### Business Invariants (MANDATORY)

```typescript
describe('Order Calculations', () => {
  // These must NEVER break
  it('total equals sum of line items', () => {
    const order = createOrder([
      { price: 100, qty: 2 },
      { price: 50, qty: 1 },
    ]);
    expect(order.total).toBe(250);
  });

  it('discount never exceeds order total', () => {
    const order = createOrder([{ price: 100, qty: 1 }]);
    order.applyDiscount(200); // Try to apply more than total
    expect(order.discount).toBeLessThanOrEqual(order.subtotal);
  });

  it('inventory never goes negative', () => {
    const item = { stock: 5 };
    expect(() => reduceStock(item, 10)).toThrow('Insufficient stock');
  });
});
```

### AuthZ Policy Tests (MANDATORY)

```typescript
describe('Document Access', () => {
  it('owner can read own document', async () => {
    const doc = await createDocument({ ownerId: 'user-1' });
    await expect(getDocument('user-1', doc.id)).resolves.toBeDefined();
  });

  it('non-owner cannot read document', async () => {
    const doc = await createDocument({ ownerId: 'user-1' });
    await expect(getDocument('user-2', doc.id)).rejects.toThrow('Forbidden');
  });

  it('admin can read any document', async () => {
    const doc = await createDocument({ ownerId: 'user-1' });
    await expect(getDocument('admin', doc.id)).resolves.toBeDefined();
  });
});
```

### Migration Safety Tests (MANDATORY)

```typescript
describe('Migration: Add user_status column', () => {
  it('preserves existing user data', async () => {
    // Setup: Create users before migration
    await db.users.create({ email: 'test@example.com', name: 'Test' });

    // Run migration
    await runMigration('20240115_add_user_status');

    // Verify: Data still exists
    const user = await db.users.findFirst({ where: { email: 'test@example.com' } });
    expect(user.name).toBe('Test');
    expect(user.status).toBe('active'); // Default value
  });

  it('rollback restores original schema', async () => {
    await runMigration('20240115_add_user_status');
    await rollbackMigration('20240115_add_user_status');

    // Verify status column is gone
    const columns = await getTableColumns('users');
    expect(columns).not.toContain('status');
  });
});
```

### Idempotency Tests (MANDATORY for APIs)

```typescript
describe('POST /orders (idempotent)', () => {
  it('same idempotency key returns same result', async () => {
    const key = 'test-key-123';
    const payload = { items: [{ productId: '1', qty: 1 }] };

    const res1 = await request(app)
      .post('/orders')
      .set('Idempotency-Key', key)
      .send(payload);

    const res2 = await request(app)
      .post('/orders')
      .set('Idempotency-Key', key)
      .send(payload);

    expect(res1.body.id).toBe(res2.body.id);
    expect(res1.status).toBe(201);
    expect(res2.status).toBe(200); // Second call returns cached
  });

  it('different keys create different orders', async () => {
    const payload = { items: [{ productId: '1', qty: 1 }] };

    const res1 = await request(app)
      .post('/orders')
      .set('Idempotency-Key', 'key-1')
      .send(payload);

    const res2 = await request(app)
      .post('/orders')
      .set('Idempotency-Key', 'key-2')
      .send(payload);

    expect(res1.body.id).not.toBe(res2.body.id);
  });
});
```

---

## 12. Regression Testing Rule (ANTIGRAVITY v4.2)

> **Rule:** Bugs that reach production MUST get a regression test.

### Process

```
1. Bug reported in production
2. Write failing test that reproduces the bug
3. Fix the bug
4. Verify test passes
5. PR includes: fix + test
```

### Example

```typescript
// Bug: User could checkout with empty cart
// Reported: 2024-01-15

describe('Checkout - Regression', () => {
  // Regression test for bug #123 - Empty cart checkout
  // Reported: 2024-01-15
  // Root cause: Missing validation in checkout service
  it('rejects checkout with empty cart', async () => {
    const user = await createUser();
    const cart = await createEmptyCart(user.id);

    await expect(checkoutService.process(cart.id))
      .rejects.toThrow('Cannot checkout empty cart');
  });
});
```

### Regression Test Requirements

| Requirement | Why |
|-------------|-----|
| **Reference bug number** | Traceability |
| **Document root cause** | Knowledge sharing |
| **Test exact scenario** | Prevent regression |
| **Include in CI** | Continuous protection |

---

## Testing Anti-Patterns (Updated)

| ❌ Don't | ✅ Do |
|---------|-------|
| Skip tests for "simple" code | Test business invariants |
| Test implementation details | Test behavior |
| Skip AuthZ tests | Test all permission boundaries |
| Ignore flaky tests | Fix root cause |
| No regression tests for bugs | Every prod bug gets a test |

---

> **Remember:** Tests are documentation. If someone can't understand what the code does from the tests, rewrite them.
