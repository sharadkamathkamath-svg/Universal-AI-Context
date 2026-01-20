---
name: money-handling
description: Financial data handling standards from ANTIGRAVITY v4.2. Decimal precision, currency operations, immutable records, period locking. Use when implementing payment systems, invoicing, or any monetary calculations.
allowed-tools: Read, Write, Edit
version: 1.0
priority: P2-CRITICAL
source: ANTIGRAVITY Engineering Standards v4.2
---

# Money Handling Standards

> **ANTIGRAVITY v4.2** - Financial data handling is critical. These rules prevent costly errors.

---

## 1. The Money Model (MANDATORY)

> **Rule:** Never represent money as a floating-point number.

### Required Structure

```typescript
interface Money {
  amount: Decimal;    // Use decimal.js, Prisma Decimal, or similar
  currency: string;   // ISO 4217: 'USD', 'EUR', 'GBP'
}

// ❌ FORBIDDEN - Floating point
const price = 19.99;  // Will cause rounding errors!

// ✅ REQUIRED - Decimal precision
import Decimal from 'decimal.js';
const price = new Decimal('19.99');

// ✅ REQUIRED - Money object
const orderTotal: Money = {
  amount: new Decimal('149.97'),
  currency: 'USD',
};
```

### Why Decimals?

```typescript
// Floating point failure example
0.1 + 0.2 === 0.3  // false! (0.30000000000000004)

// Decimal.js works correctly
new Decimal('0.1').plus('0.2').equals('0.3')  // true
```

---

## 2. Currency Rules

### Never Mix Currencies Implicitly

```typescript
// ❌ Implicit conversion - FORBIDDEN
function addAmounts(a: Money, b: Money): Decimal {
  return a.amount.plus(b.amount);  // What if currencies differ?
}

// ✅ Explicit validation - REQUIRED
function addAmounts(a: Money, b: Money): Money {
  if (a.currency !== b.currency) {
    throw new CurrencyMismatchError(
      `Cannot add ${a.currency} and ${b.currency}`
    );
  }
  return {
    amount: a.amount.plus(b.amount),
    currency: a.currency,
  };
}
```

### Currency Conversion

```typescript
// ✅ Explicit conversion with rate
function convertCurrency(
  money: Money,
  targetCurrency: string,
  exchangeRate: Decimal
): Money {
  return {
    amount: money.amount.times(exchangeRate),
    currency: targetCurrency,
  };
}

// Always log conversion details for audit
logger.info('Currency conversion', {
  from: { amount: money.amount.toString(), currency: money.currency },
  to: { amount: result.amount.toString(), currency: targetCurrency },
  rate: exchangeRate.toString(),
  timestamp: new Date().toISOString(),
});
```

---

## 3. Rounding Rules

### Explicit Rounding Strategy

| Context | Rounding | Why |
|---------|----------|-----|
| **Pricing** | ROUND_HALF_UP | Standard commercial |
| **Tax calculation** | ROUND_HALF_UP | Standard commercial |
| **Financial reporting** | ROUND_HALF_EVEN | Banker's rounding |
| **Division** | Document precision | Prevent accumulation |

```typescript
import Decimal from 'decimal.js';

// Configure globally for financial operations
Decimal.set({
  precision: 20,
  rounding: Decimal.ROUND_HALF_UP,
});

// ✅ Explicit rounding - REQUIRED
const tax = subtotal
  .times('0.0825')
  .toDecimalPlaces(2, Decimal.ROUND_HALF_UP);

// ✅ Document when precision matters
const unitPrice = total
  .dividedBy(quantity)
  .toDecimalPlaces(4);  // Keep 4 decimal places for unit prices
```

### Rounding at Display, Not Calculation

```typescript
// ❌ Round during calculation - WRONG
const item1 = new Decimal('10.00').times('0.0825').toDecimalPlaces(2); // 0.83
const item2 = new Decimal('10.00').times('0.0825').toDecimalPlaces(2); // 0.83
const total = item1.plus(item2); // 1.66

// ✅ Round at the end - CORRECT
const item1Tax = new Decimal('10.00').times('0.0825'); // 0.825
const item2Tax = new Decimal('10.00').times('0.0825'); // 0.825
const totalTax = item1Tax.plus(item2Tax).toDecimalPlaces(2); // 1.65
```

---

## 4. Immutable Financial Records

> **Rule:** Posted financial entries are NEVER mutated. Ever.

### Immutability Pattern

```typescript
// ❌ Mutating financial record - FORBIDDEN
async function updateInvoice(id: string, newAmount: Decimal) {
  await db.invoices.update({
    where: { id },
    data: { amount: newAmount },  // NO! Never mutate posted entries
  });
}

// ✅ Create adjusting entry - REQUIRED
async function adjustInvoice(
  originalId: string,
  adjustmentAmount: Decimal,
  reason: string
) {
  return db.journalEntries.create({
    data: {
      type: 'ADJUSTMENT',
      referenceId: originalId,
      amount: adjustmentAmount,
      reason,
      createdBy: ctx.userId,
      createdAt: new Date(),
    },
  });
}
```

### Voiding vs Deleting

```typescript
// ❌ Deleting financial records - FORBIDDEN
await db.payments.delete({ where: { id: paymentId } });

// ✅ Voiding with audit trail - REQUIRED
await db.payments.update({
  where: { id: paymentId },
  data: {
    status: 'VOIDED',
    voidedAt: new Date(),
    voidedBy: ctx.userId,
    voidReason: reason,
  },
});
```

---

## 5. Period Locking

> **Rule:** Closed accounting periods are immutable.

### Implementation

```typescript
// Check period before any financial operation
async function ensurePeriodOpen(date: Date): Promise<void> {
  const period = await db.accountingPeriods.findFirst({
    where: {
      startDate: { lte: date },
      endDate: { gte: date },
    },
  });

  if (period?.status === 'CLOSED') {
    throw new PeriodClosedError(
      `Cannot modify transactions in closed period: ${period.name}`
    );
  }
}

// Use in financial operations
async function createJournalEntry(data: JournalEntryData) {
  await ensurePeriodOpen(data.transactionDate);

  return db.journalEntries.create({ data });
}
```

### Period States

| State | Allowed Operations |
|-------|-------------------|
| `OPEN` | Create, adjust entries |
| `PENDING_CLOSE` | Review only, no new entries |
| `CLOSED` | Read only |
| `LOCKED` | Archived, no access |

---

## 6. Storage Patterns

### Database Storage

```sql
-- Use DECIMAL with appropriate precision
CREATE TABLE transactions (
  id UUID PRIMARY KEY,
  amount DECIMAL(19, 4) NOT NULL,  -- 19 digits, 4 decimal places
  currency CHAR(3) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- For Prisma
model Transaction {
  id       String   @id @default(uuid())
  amount   Decimal  @db.Decimal(19, 4)
  currency String   @db.Char(3)
}
```

### API Transport

```typescript
// ✅ String representation in API - REQUIRED
interface MoneyDTO {
  amount: string;   // "149.97" - string to preserve precision
  currency: string; // "USD"
}

// JSON serialization
const response = {
  total: {
    amount: money.amount.toString(),
    currency: money.currency,
  },
};
```

---

## 7. Audit Trail Requirements

### Required Audit Fields

| Field | Purpose |
|-------|---------|
| `createdAt` | When entry was created |
| `createdBy` | Who created it |
| `modifiedAt` | Last modification (metadata only) |
| `modifiedBy` | Who modified |
| `version` | Optimistic locking |

```typescript
interface FinancialRecord {
  // Core data
  id: string;
  amount: Decimal;
  currency: string;

  // Audit fields - REQUIRED
  createdAt: Date;
  createdBy: string;
  version: number;  // Increment on any change

  // For voided records
  status: 'ACTIVE' | 'VOIDED';
  voidedAt?: Date;
  voidedBy?: string;
  voidReason?: string;
}
```

---

## 8. Testing Financial Code

### Required Test Cases

```typescript
describe('Money calculations', () => {
  // Precision tests
  it('maintains precision through calculations', () => {
    const a = new Decimal('0.1');
    const b = new Decimal('0.2');
    expect(a.plus(b).toString()).toBe('0.3');
  });

  // Rounding tests
  it('rounds correctly at 2 decimal places', () => {
    const amount = new Decimal('10.005');
    expect(amount.toDecimalPlaces(2, Decimal.ROUND_HALF_UP).toString()).toBe('10.01');
  });

  // Currency validation
  it('rejects mismatched currencies', () => {
    const usd: Money = { amount: new Decimal('100'), currency: 'USD' };
    const eur: Money = { amount: new Decimal('100'), currency: 'EUR' };
    expect(() => addAmounts(usd, eur)).toThrow('Currency mismatch');
  });

  // Immutability tests
  it('never modifies posted entries', async () => {
    const invoice = await createInvoice({ status: 'POSTED' });
    await expect(updateInvoice(invoice.id, new Decimal('999')))
      .rejects.toThrow('Cannot modify posted invoice');
  });

  // Period tests
  it('rejects entries in closed periods', async () => {
    await closePeriod('2024-01');
    await expect(createEntry({ date: new Date('2024-01-15') }))
      .rejects.toThrow('Period closed');
  });
});
```

---

## 9. Money Anti-Patterns

| ❌ Don't | ✅ Do |
|---------|-------|
| Use `float` or `number` for money | Use `Decimal` type |
| Mix currencies silently | Validate currency match |
| Round during calculations | Round only at display |
| Mutate posted entries | Create adjusting entries |
| Delete financial records | Void with audit trail |
| Modify closed periods | Lock periods, create in open |
| Store money as cents (int) | Use Decimal for precision |

---

## Quick Reference

### Money Checklist

- [ ] Using Decimal type (not float/number)
- [ ] Currency always paired with amount
- [ ] Currency validation before operations
- [ ] Explicit rounding strategy documented
- [ ] Posted entries are immutable
- [ ] Voids instead of deletes
- [ ] Period locking implemented
- [ ] Full audit trail on all records
- [ ] API uses string representation

---

> **Remember:** Financial code has real-world consequences. A rounding error can cost millions. Test thoroughly.
