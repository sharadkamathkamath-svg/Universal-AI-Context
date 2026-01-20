# React Patterns Quick Reference

## Component Template

```tsx
interface Props {
  title: string;
  onClick?: () => void;
}

export function ComponentName({ title, onClick }: Props) {
  // Guard clause for edge cases
  if (!title) return null;

  return (
    <div onClick={onClick}>
      <h2>{title}</h2>
    </div>
  );
}
```

## Custom Hook Template

```tsx
function useCustomHook(initialValue: string) {
  const [value, setValue] = useState(initialValue);

  const reset = useCallback(() => {
    setValue(initialValue);
  }, [initialValue]);

  return { value, setValue, reset };
}
```

## Server Component (Next.js)

```tsx
// app/users/page.tsx
async function UsersPage() {
  const users = await getUsers(); // Direct async in component

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

## Client Component

```tsx
'use client';

import { useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}
```

## Data Fetching (React Query)

```tsx
function UsersList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });

  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;

  return <UserList users={data} />;
}
```

## Form with Server Action

```tsx
async function submitForm(formData: FormData) {
  'use server';
  const name = formData.get('name');
  await createUser({ name });
}

export function UserForm() {
  return (
    <form action={submitForm}>
      <input name="name" required />
      <button type="submit">Create</button>
    </form>
  );
}
```

## Error Boundary

```tsx
'use client';

export function ErrorBoundary({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

## Loading State

```tsx
// app/users/loading.tsx
export default function Loading() {
  return <div aria-busy="true">Loading...</div>;
}
```
