---
name: state-machines
description: State machine patterns from ANTIGRAVITY v4.2. Explicit states, transitions, invariants. Use when modeling workflows, order processing, document lifecycle, or any entity with distinct states.
allowed-tools: Read, Write, Edit
version: 1.0
priority: P2-HIGH
source: ANTIGRAVITY Engineering Standards v4.2
---

# State Machine Patterns

> **ANTIGRAVITY v4.2** - Model state explicitly. Eliminate impossible states.

---

## 1. Explicit States Over Booleans

> **Rule:** Use explicit state enums, not boolean flags.

### The Problem with Booleans

```typescript
// ❌ Boolean flags - CONFUSING
interface Document {
  isDraft: boolean;
  isPublished: boolean;
  isArchived: boolean;
}

// What does isDraft: false, isPublished: false, isArchived: false mean?
// What if isDraft: true AND isPublished: true? Invalid state!
```

### Explicit State Enum

```typescript
// ✅ Explicit states - REQUIRED
enum DocumentStatus {
  DRAFT = 'DRAFT',
  UNDER_REVIEW = 'UNDER_REVIEW',
  APPROVED = 'APPROVED',
  PUBLISHED = 'PUBLISHED',
  ARCHIVED = 'ARCHIVED',
}

interface Document {
  id: string;
  status: DocumentStatus;
  // ...
}
```

### Benefits

| Boolean Approach | Enum Approach |
|-----------------|---------------|
| Impossible states possible | Only valid states exist |
| Complex conditionals | Simple switch statements |
| Hard to add new states | Easy to extend |
| Unclear transitions | Explicit transition rules |

---

## 2. State Transition Rules

### Define Allowed Transitions

```typescript
// ✅ Explicit transition map - REQUIRED
const ALLOWED_TRANSITIONS: Record<DocumentStatus, DocumentStatus[]> = {
  [DocumentStatus.DRAFT]: [DocumentStatus.UNDER_REVIEW, DocumentStatus.ARCHIVED],
  [DocumentStatus.UNDER_REVIEW]: [DocumentStatus.DRAFT, DocumentStatus.APPROVED],
  [DocumentStatus.APPROVED]: [DocumentStatus.PUBLISHED, DocumentStatus.DRAFT],
  [DocumentStatus.PUBLISHED]: [DocumentStatus.ARCHIVED],
  [DocumentStatus.ARCHIVED]: [], // Terminal state
};

function canTransition(from: DocumentStatus, to: DocumentStatus): boolean {
  return ALLOWED_TRANSITIONS[from].includes(to);
}

function transition(document: Document, newStatus: DocumentStatus): Document {
  if (!canTransition(document.status, newStatus)) {
    throw new InvalidTransitionError(
      `Cannot transition from ${document.status} to ${newStatus}`
    );
  }

  return {
    ...document,
    status: newStatus,
    updatedAt: new Date(),
  };
}
```

### Visualize Transitions

```
┌─────────┐     ┌──────────────┐     ┌──────────┐
│  DRAFT  │────▶│ UNDER_REVIEW │────▶│ APPROVED │
└─────────┘     └──────────────┘     └──────────┘
     ▲                 │                   │
     │                 ▼                   ▼
     └─────────────────┴───────────┬───────┘
                                   │
                                   ▼
                            ┌───────────┐
                            │ PUBLISHED │
                            └───────────┘
                                   │
                                   ▼
                            ┌──────────┐
                            │ ARCHIVED │
                            └──────────┘
```

---

## 3. Single Source of Truth

> **Rule:** Every concept has ONE authoritative model.

### Anti-Pattern: Derived States

```typescript
// ❌ Derived state - DANGEROUS
interface Order {
  status: OrderStatus;
  items: OrderItem[];
}

// Elsewhere in code...
function isOrderComplete(order: Order): boolean {
  return order.items.every(item => item.shipped);
}

// Problem: isOrderComplete() can disagree with order.status!
```

### Single Source Pattern

```typescript
// ✅ Single source - REQUIRED
interface Order {
  status: OrderStatus;  // THIS is the truth
  items: OrderItem[];
}

// Status is the ONLY authority
// Items.shipped is just detail - doesn't determine order state

function markOrderComplete(order: Order): Order {
  // Validate business rules
  if (!order.items.every(item => item.shipped)) {
    throw new BusinessRuleViolation('All items must be shipped');
  }

  // Single place where state changes
  return transition(order, OrderStatus.COMPLETED);
}
```

---

## 4. Domain Invariant Enforcement

> **Rule:** Business rules belong in the Domain layer.

### Invariants in Domain Objects

```typescript
class Order {
  private _status: OrderStatus;
  private _items: OrderItem[];

  // Invariant: Order total must be positive
  get total(): Decimal {
    const sum = this._items.reduce(
      (acc, item) => acc.plus(item.total),
      new Decimal(0)
    );
    if (sum.lessThanOrEqualTo(0)) {
      throw new InvariantViolation('Order total must be positive');
    }
    return sum;
  }

  // Invariant: Cannot ship empty order
  ship(): void {
    if (this._items.length === 0) {
      throw new InvariantViolation('Cannot ship empty order');
    }
    if (this._status !== OrderStatus.PAID) {
      throw new InvariantViolation('Can only ship paid orders');
    }
    this._status = OrderStatus.SHIPPED;
  }

  // Invariant: Cannot add items to shipped order
  addItem(item: OrderItem): void {
    if (this._status !== OrderStatus.DRAFT) {
      throw new InvariantViolation('Can only add items to draft orders');
    }
    this._items.push(item);
  }
}
```

### State-Dependent Behavior

```typescript
// ✅ Behavior varies by state
class Document {
  private status: DocumentStatus;

  canEdit(): boolean {
    return this.status === DocumentStatus.DRAFT;
  }

  canPublish(): boolean {
    return this.status === DocumentStatus.APPROVED;
  }

  canArchive(): boolean {
    return [DocumentStatus.DRAFT, DocumentStatus.PUBLISHED].includes(this.status);
  }

  // Actions enforce their own preconditions
  edit(content: string): void {
    if (!this.canEdit()) {
      throw new InvalidOperationError('Cannot edit in current state');
    }
    this.content = content;
  }
}
```

---

## 5. State Machine Libraries

### XState (Complex State Machines)

```typescript
import { createMachine, interpret } from 'xstate';

const orderMachine = createMachine({
  id: 'order',
  initial: 'draft',
  states: {
    draft: {
      on: {
        SUBMIT: 'pending',
        CANCEL: 'cancelled',
      },
    },
    pending: {
      on: {
        PAY: 'paid',
        CANCEL: 'cancelled',
      },
    },
    paid: {
      on: {
        SHIP: 'shipped',
        REFUND: 'refunded',
      },
    },
    shipped: {
      on: {
        DELIVER: 'delivered',
      },
    },
    delivered: { type: 'final' },
    cancelled: { type: 'final' },
    refunded: { type: 'final' },
  },
});

const service = interpret(orderMachine);
service.start();
service.send('SUBMIT');  // draft -> pending
service.send('PAY');     // pending -> paid
```

### When to Use Libraries

| Complexity | Approach |
|------------|----------|
| Simple (3-5 states) | Manual enum + transition map |
| Medium (5-10 states) | Consider XState |
| Complex (10+ states, nested) | XState or similar required |
| UI state | XState + React |

---

## 6. Database Modeling

### State Column

```sql
-- Use enum or constrained varchar
CREATE TYPE order_status AS ENUM (
  'DRAFT', 'PENDING', 'PAID', 'SHIPPED', 'DELIVERED', 'CANCELLED', 'REFUNDED'
);

CREATE TABLE orders (
  id UUID PRIMARY KEY,
  status order_status NOT NULL DEFAULT 'DRAFT',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Prisma equivalent
enum OrderStatus {
  DRAFT
  PENDING
  PAID
  SHIPPED
  DELIVERED
  CANCELLED
  REFUNDED
}

model Order {
  id        String      @id @default(uuid())
  status    OrderStatus @default(DRAFT)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt
}
```

### State History (Audit)

```sql
CREATE TABLE order_state_history (
  id UUID PRIMARY KEY,
  order_id UUID NOT NULL REFERENCES orders(id),
  from_status order_status,
  to_status order_status NOT NULL,
  changed_by UUID NOT NULL,
  changed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  reason TEXT
);
```

---

## 7. Testing State Machines

### Required Tests

```typescript
describe('Order state machine', () => {
  // Test each valid transition
  it('transitions DRAFT -> PENDING on submit', () => {
    const order = createOrder({ status: 'DRAFT' });
    const result = transition(order, 'PENDING');
    expect(result.status).toBe('PENDING');
  });

  // Test invalid transitions
  it('rejects DRAFT -> SHIPPED', () => {
    const order = createOrder({ status: 'DRAFT' });
    expect(() => transition(order, 'SHIPPED'))
      .toThrow('Cannot transition from DRAFT to SHIPPED');
  });

  // Test invariants
  it('enforces minimum order value', () => {
    const order = createOrder({ items: [] });
    expect(() => order.submit())
      .toThrow('Order must have at least one item');
  });

  // Test terminal states
  it('cannot transition from CANCELLED', () => {
    const order = createOrder({ status: 'CANCELLED' });
    expect(() => transition(order, 'PAID'))
      .toThrow('Cannot transition from CANCELLED');
  });
});
```

---

## 8. State Anti-Patterns

| ❌ Don't | ✅ Do |
|---------|-------|
| Boolean flags for states | Explicit enum states |
| Multiple sources of truth | Single authoritative status |
| Implicit state transitions | Explicit transition map |
| Scattered business rules | Invariants in domain layer |
| Skip invalid state tests | Test all invalid transitions |
| No state history | Audit trail for state changes |

---

## Quick Reference

### State Machine Checklist

- [ ] States defined as enum (not booleans)
- [ ] All valid transitions explicitly defined
- [ ] Invalid transitions rejected with clear error
- [ ] Single source of truth for state
- [ ] Invariants enforced in domain layer
- [ ] State history for auditing
- [ ] Tests for all valid transitions
- [ ] Tests for all invalid transitions

---

> **Remember:** If a state combination is impossible, make it unrepresentable in your type system.
