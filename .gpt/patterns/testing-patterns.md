# Testing Patterns Quick Reference

## Unit Test Template

```tsx
import { describe, it, expect, vi } from 'vitest';
import { calculateTotal } from './utils';

describe('calculateTotal', () => {
  it('should calculate sum of prices', () => {
    // Arrange
    const items = [
      { price: 10 },
      { price: 20 },
    ];

    // Act
    const result = calculateTotal(items);

    // Assert
    expect(result).toBe(30);
  });

  it('should return 0 for empty array', () => {
    expect(calculateTotal([])).toBe(0);
  });

  it('should handle negative prices', () => {
    const items = [{ price: 10 }, { price: -5 }];
    expect(calculateTotal(items)).toBe(5);
  });
});
```

## React Component Test

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Counter } from './Counter';

describe('Counter', () => {
  it('should increment count on click', async () => {
    const user = userEvent.setup();
    render(<Counter />);

    const button = screen.getByRole('button');
    expect(button).toHaveTextContent('Count: 0');

    await user.click(button);
    expect(button).toHaveTextContent('Count: 1');
  });
});
```

## Mocking

```tsx
import { vi, describe, it, expect, beforeEach } from 'vitest';
import { fetchUser } from './api';

vi.mock('./api', () => ({
  fetchUser: vi.fn(),
}));

describe('UserProfile', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('should display user name', async () => {
    vi.mocked(fetchUser).mockResolvedValue({
      id: 1,
      name: 'John',
    });

    render(<UserProfile userId={1} />);

    expect(await screen.findByText('John')).toBeInTheDocument();
  });
});
```

## API Route Test

```tsx
import { GET } from './route';

describe('GET /api/users', () => {
  it('should return users list', async () => {
    const response = await GET();
    const data = await response.json();

    expect(response.status).toBe(200);
    expect(data.success).toBe(true);
    expect(Array.isArray(data.data)).toBe(true);
  });
});
```

## E2E Test (Playwright)

```tsx
import { test, expect } from '@playwright/test';

test.describe('Login Flow', () => {
  test('should login successfully', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[name="email"]', 'user@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByText('Welcome')).toBeVisible();
  });
});
```

## Test Utilities

```tsx
// test-utils.tsx
import { render } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

export function renderWithProviders(ui: React.ReactElement) {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
    },
  });

  return render(
    <QueryClientProvider client={queryClient}>
      {ui}
    </QueryClientProvider>
  );
}
```

## Common Assertions

```tsx
// Visibility
expect(element).toBeVisible();
expect(element).toBeInTheDocument();

// Content
expect(element).toHaveTextContent('text');
expect(element).toHaveValue('value');

// Attributes
expect(element).toHaveAttribute('href', '/path');
expect(element).toBeDisabled();

// Async
await expect(promise).resolves.toBe(value);
await expect(promise).rejects.toThrow('error');
```
