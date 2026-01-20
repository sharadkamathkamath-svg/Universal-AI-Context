---
name: react
description: Comprehensive React and Next.js patterns and performance optimization. Combines AG Kit design patterns with Vercel Engineering performance guidelines. Use when writing, reviewing, or refactoring React/Next.js code. Triggers on React components, hooks, state management, performance optimization, Next.js pages, data fetching, or bundle optimization.
license: MIT
allowed-tools: Read, Write, Edit, Glob, Grep
metadata:
  author: consolidated
  version: "1.0.0"
  sources:
    - antigravity-kit/react-patterns
    - vercel/react-best-practices
---

# React Patterns & Best Practices

> Comprehensive guide combining design patterns with performance optimization for production-ready React applications.

---

## When to Apply

Reference these guidelines when:
- Writing new React components or Next.js pages
- Implementing data fetching (client or server-side)
- Reviewing code for performance issues
- Refactoring existing React/Next.js code
- Optimizing bundle size or load times
- Designing component architecture and state management

---

## Part 1: Component Design Principles (AG Kit)

### Component Types

| Type | Use | State |
|------|-----|-------|
| **Server** | Data fetching, static | None |
| **Client** | Interactivity | useState, effects |
| **Presentational** | UI display | Props only |
| **Container** | Logic/state | Heavy state |

### Design Rules

- One responsibility per component
- Props down, events up
- Composition over inheritance
- Prefer small, focused components

---

## Part 2: Hook Patterns

### When to Extract Hooks

| Pattern | Extract When |
|---------|-------------|
| **useLocalStorage** | Same storage logic needed |
| **useDebounce** | Multiple debounced values |
| **useFetch** | Repeated fetch patterns |
| **useForm** | Complex form state |

### Hook Rules

- Hooks at top level only
- Same order every render
- Custom hooks start with "use"
- Clean up effects on unmount

---

## Part 3: State Management Selection

| Complexity | Solution |
|------------|----------|
| Simple | useState, useReducer |
| Shared local | Context |
| Server state | React Query, SWR |
| Complex global | Zustand, Redux Toolkit |

### State Placement

| Scope | Where |
|-------|-------|
| Single component | useState |
| Parent-child | Lift state up |
| Subtree | Context |
| App-wide | Global store |

---

## Part 4: React 19 Patterns

### New Hooks

| Hook | Purpose |
|------|---------|
| **useActionState** | Form submission state |
| **useOptimistic** | Optimistic UI updates |
| **use** | Read resources in render |

### Compiler Benefits

- Automatic memoization
- Less manual useMemo/useCallback
- Focus on pure components

---

## Part 5: Composition Patterns

### Compound Components

- Parent provides context
- Children consume context
- Flexible slot-based composition
- Example: Tabs, Accordion, Dropdown

### Render Props vs Hooks

| Use Case | Prefer |
|----------|--------|
| Reusable logic | Custom hook |
| Render flexibility | Render props |
| Cross-cutting | Higher-order component |

---

## Part 6: Performance Rules by Priority (Vercel Engineering)

### Priority System

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Eliminating Waterfalls | CRITICAL | `async-` |
| 2 | Bundle Size Optimization | CRITICAL | `bundle-` |
| 3 | Server-Side Performance | HIGH | `server-` |
| 4 | Client-Side Data Fetching | MEDIUM-HIGH | `client-` |
| 5 | Re-render Optimization | MEDIUM | `rerender-` |
| 6 | Rendering Performance | MEDIUM | `rendering-` |
| 7 | JavaScript Performance | LOW-MEDIUM | `js-` |
| 8 | Advanced Patterns | LOW | `advanced-` |

### 1. Eliminating Waterfalls (CRITICAL)

- `async-defer-await` - Move await into branches where actually used
- `async-parallel` - Use Promise.all() for independent operations
- `async-dependencies` - Use better-all for partial dependencies
- `async-api-routes` - Start promises early, await late in API routes
- `async-suspense-boundaries` - Use Suspense to stream content

### 2. Bundle Size Optimization (CRITICAL)

- `bundle-barrel-imports` - Import directly, avoid barrel files
- `bundle-dynamic-imports` - Use next/dynamic for heavy components
- `bundle-defer-third-party` - Load analytics/logging after hydration
- `bundle-conditional` - Load modules only when feature is activated
- `bundle-preload` - Preload on hover/focus for perceived speed

### 3. Server-Side Performance (HIGH)

- `server-cache-react` - Use React.cache() for per-request deduplication
- `server-cache-lru` - Use LRU cache for cross-request caching
- `server-serialization` - Minimize data passed to client components
- `server-parallel-fetching` - Restructure components to parallelize fetches
- `server-after-nonblocking` - Use after() for non-blocking operations

### 4. Client-Side Data Fetching (MEDIUM-HIGH)

- `client-swr-dedup` - Use SWR for automatic request deduplication
- `client-event-listeners` - Deduplicate global event listeners

### 5. Re-render Optimization (MEDIUM)

- `rerender-defer-reads` - Don't subscribe to state only used in callbacks
- `rerender-memo` - Extract expensive work into memoized components
- `rerender-dependencies` - Use primitive dependencies in effects
- `rerender-derived-state` - Subscribe to derived booleans, not raw values
- `rerender-functional-setstate` - Use functional setState for stable callbacks
- `rerender-lazy-state-init` - Pass function to useState for expensive values
- `rerender-transitions` - Use startTransition for non-urgent updates

### 6. Rendering Performance (MEDIUM)

- `rendering-animate-svg-wrapper` - Animate div wrapper, not SVG element
- `rendering-content-visibility` - Use content-visibility for long lists
- `rendering-hoist-jsx` - Extract static JSX outside components
- `rendering-svg-precision` - Reduce SVG coordinate precision
- `rendering-hydration-no-flicker` - Use inline script for client-only data
- `rendering-activity` - Use Activity component for show/hide
- `rendering-conditional-render` - Use ternary, not && for conditionals

### 7. JavaScript Performance (LOW-MEDIUM)

- `js-batch-dom-css` - Group CSS changes via classes or cssText
- `js-index-maps` - Build Map for repeated lookups
- `js-cache-property-access` - Cache object properties in loops
- `js-cache-function-results` - Cache function results in module-level Map
- `js-cache-storage` - Cache localStorage/sessionStorage reads
- `js-combine-iterations` - Combine multiple filter/map into one loop
- `js-length-check-first` - Check array length before expensive comparison
- `js-early-exit` - Return early from functions
- `js-hoist-regexp` - Hoist RegExp creation outside loops
- `js-min-max-loop` - Use loop for min/max instead of sort
- `js-set-map-lookups` - Use Set/Map for O(1) lookups
- `js-tosorted-immutable` - Use toSorted() for immutability

### 8. Advanced Patterns (LOW)

- `advanced-event-handler-refs` - Store event handlers in refs
- `advanced-use-latest` - useLatest for stable callback refs

---

## Part 7: Async/UX Patterns (ANTIGRAVITY v4.2)

### The 4-State Pattern (MANDATORY)

Every async operation MUST handle these 4 states explicitly:

| State | UI Pattern | Example |
|-------|------------|---------|
| **Loading** | Skeleton/Spinner | `{isLoading && <Skeleton />}` |
| **Error** | Error message + retry | `{error && <ErrorMessage retry={refetch} />}` |
| **Empty** | Empty state | `{data?.length === 0 && <EmptyState />}` |
| **Success** | Content | `{data?.length > 0 && <List data={data} />}` |

```tsx
// ✅ 4-State Pattern - REQUIRED
function UserList() {
  const { data, isLoading, error, refetch } = useQuery(['users'], fetchUsers);

  if (isLoading) return <UsersSkeleton />;
  if (error) return <ErrorState message={error.message} onRetry={refetch} />;
  if (!data?.length) return <EmptyState title="No users found" />;

  return <List items={data} />;
}

// ❌ Missing states - FORBIDDEN
function UserList() {
  const { data } = useQuery(['users'], fetchUsers);
  return <List items={data} />; // What about loading? Error? Empty?
}
```

### AbortController Cleanup

**Required** unless using React Query/SWR (which handle this automatically).

```tsx
// ✅ Manual fetch with cleanup - REQUIRED
useEffect(() => {
  const controller = new AbortController();

  fetch('/api/data', { signal: controller.signal })
    .then(res => res.json())
    .then(setData)
    .catch(err => {
      if (err.name !== 'AbortError') setError(err);
    });

  return () => controller.abort(); // Cleanup on unmount
}, []);

// ✅ With React Query - cleanup is automatic
const { data } = useQuery(['data'], fetchData); // No manual abort needed
```

### Retry Strategy

Exponential backoff with jitter, max 3 retries:

| Attempt | Base Delay | With Jitter |
|---------|------------|-------------|
| 1 | 1000ms | 1000-1500ms |
| 2 | 2000ms | 2000-3000ms |
| 3 | 4000ms | 4000-6000ms |

```typescript
// Retry configuration for React Query
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 3,
      retryDelay: (attemptIndex) => {
        const baseDelay = Math.min(1000 * 2 ** attemptIndex, 30000);
        const jitter = Math.random() * baseDelay * 0.5;
        return baseDelay + jitter;
      },
    },
  },
});
```

### User-Safe Errors

| Context | Action |
|---------|--------|
| **Logging** | Log raw error with stack trace |
| **Display** | Show sanitized, user-friendly message |
| **Never Expose** | Internal paths, SQL, stack traces |

```typescript
// ❌ Exposing internal errors - DANGEROUS
catch (err) {
  setError(err.message); // "ECONNREFUSED 127.0.0.1:5432"
}

// ✅ User-safe errors - REQUIRED
catch (err) {
  console.error('[API Error]', err); // Log full error
  setError('Unable to load data. Please try again.'); // Show safe message
}
```

---

## Part 8: Error Handling

### Error Boundary Usage

| Scope | Placement |
|-------|-----------|
| App-wide | Root level |
| Feature | Route/feature level |
| Component | Around risky component |

### Error Recovery

- Show fallback UI
- Log error
- Offer retry option
- Preserve user data

---

## Part 9: UI Component Standards (ANTIGRAVITY v4.2)

### Controlled Inputs Only

| Rule | Why |
|------|-----|
| **Always Controlled** | `value` + `onChange` required |
| **No Uncontrolled** | Avoid `defaultValue` in forms |
| **Single Source of Truth** | State lives in one place |

```tsx
// ✅ Controlled - REQUIRED
<input value={email} onChange={(e) => setEmail(e.target.value)} />

// ❌ Uncontrolled - AVOID
<input defaultValue={email} ref={inputRef} />
```

### 4 Visual States (Components)

Every interactive component MUST support:

| State | Visual Indicator |
|-------|-----------------|
| **Default** | Normal appearance |
| **Focus** | Ring/border highlight |
| **Error** | Red border + error text |
| **Disabled** | Reduced opacity, cursor change |

```tsx
// ✅ All 4 states - REQUIRED
<input
  className={cn(
    'border rounded px-3 py-2',
    'focus:ring-2 focus:ring-blue-500',        // Focus
    error && 'border-red-500',                  // Error
    disabled && 'opacity-50 cursor-not-allowed' // Disabled
  )}
  disabled={disabled}
  aria-invalid={!!error}
/>
{error && <span className="text-red-500 text-sm">{error}</span>}
```

### Modal Requirements

| Requirement | Implementation |
|-------------|---------------|
| **Focus Trap** | Focus stays inside modal |
| **ESC to Close** | Keyboard escape handler |
| **Return Focus** | Focus returns to trigger element |
| **Scroll Lock** | Body scroll disabled |

```tsx
// Use a proper modal library (Radix, Headless UI) that handles these
import * as Dialog from '@radix-ui/react-dialog';

<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay />
    <Dialog.Content>
      {/* Focus trap, ESC, return focus all handled */}
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

### Tables Performance

| Record Count | Solution |
|--------------|----------|
| < 100 | Client-side sort/filter OK |
| 100-1000 | Consider virtualization |
| > 1000 | **Server-side sort/filter REQUIRED** |

```tsx
// For large datasets, use server-side operations
const { data } = useQuery(
  ['users', { page, sortBy, filter }],
  () => fetchUsers({ page, sortBy, filter }) // Server handles sort/filter
);
```

### Form Validation Stack

**Recommended: Zod + React Hook Form**

```tsx
import { z } from 'zod';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

const schema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Min 8 characters'),
});

const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
  mode: 'onBlur', // Validate on blur, not on change
});
```

---

## Part 10: TypeScript Patterns

### Props Typing

| Pattern | Use |
|---------|-----|
| Interface | Component props |
| Type | Unions, complex |
| Generic | Reusable components |

### Common Types

| Need | Type |
|------|------|
| Children | ReactNode |
| Event handler | MouseEventHandler |
| Ref | RefObject<Element> |

---

## Part 11: Testing Principles

| Level | Focus |
|-------|-------|
| Unit | Pure functions, hooks |
| Integration | Component behavior |
| E2E | User flows |

### Test Priorities

- User-visible behavior
- Edge cases
- Error states
- Accessibility

---

## Part 12: Anti-Patterns

| Don't | Do |
|----------|-------|
| Prop drilling deep | Use context |
| Giant components | Split smaller |
| useEffect for everything | Server components |
| Premature optimization | Profile first |
| Index as key | Stable unique ID |

---

## How to Use Rule Files

Read individual rule files in `rules/` for detailed explanations:

```
rules/async-parallel.md
rules/bundle-barrel-imports.md
rules/_sections.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect code example with explanation
- Correct code example with explanation
- Additional context and references

## Full Compiled Document

For the complete guide with all rules expanded: `AGENTS.md`

---

> **Remember:** React is about composition. Build small, combine thoughtfully. Profile before optimizing.
