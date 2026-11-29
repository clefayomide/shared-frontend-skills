---
name: frontend-code-organisation
description: Defines conventions for import organization and code layout, using consistent grouping and deliberate whitespace to improve readability and reduce cognitive load.
---

# Code Organization

Apply consistent import ordering and deliberate whitespace to make code easier to read, scan, and maintain.

The objective is to organize code visually according to logical relationships, allowing developers to understand the flow of execution without having to mentally separate unrelated operations.

## Import Organization

Organize imports into the following groups, in order:

1. **Styles:** Stylesheet imports, including CSS, SCSS, and other styling files.
2. **External packages:** Third-party dependencies and framework imports.
3. **Internal packages:** Imports from shared libraries, workspace packages, and application-level aliases.
4. **Module-local imports:** Relative imports belonging to the current module, including components, hooks, utilities, types, and assets.

### Import Rules

- Separate each import group with exactly one blank line.
- Do not introduce blank lines between imports within the same group.
- Sort imports alphabetically by module path within each group.
- Group imports from the same module into a single import statement where practical.
- Keep type imports alongside their corresponding import group.
- Preserve side-effect imports and their execution order where order is significant.
- Do not introduce unnecessary import groups.

### Example

```ts
import './styles.css';

import { useState } from 'react';
import { useForm } from 'react-hook-form';

import { Button } from '@shared/ui';
import { useAuth } from '@shared/auth';

import { LoginForm } from './components/login-form';
import { loginSchema } from './login-schema';
```

## Code Layout

Use blank lines to visually separate logically distinct statements and code blocks.

Code should be organized into meaningful visual sections that reflect its logical flow and responsibilities.

### Spacing Rules

- Separate independent operations with a single blank line.
- Group closely related statements together without unnecessary spacing.
- Separate distinct computations, transformations, and data preparation steps.
- Separate control-flow blocks, such as loops and conditionals, from surrounding operations where appropriate.
- Apply logical grouping consistently at every nesting level, including callbacks, loops, conditionals, and nested functions.
- Do not introduce blank lines at the beginning or end of function bodies.
- Avoid consecutive blank lines.
- Do not add whitespace mechanically; spacing should reflect the relationship between statements.

### Non-compliant

```ts
const user = await getUser();
const permissions = await getPermissions(user.id);
const isAdmin = permissions.includes('admin');
if (isAdmin) {
  grantAccess();
}
return user;
```

### Compliant

```ts
const user = await getUser();

const permissions = await getPermissions(user.id);
const isAdmin = permissions.includes('admin');

if (isAdmin) {
  grantAccess();
}

return user;
```

### Nested Code Example

Logical grouping should also be applied within nested code blocks.

**Non-compliant:**

```ts
const results = items.map((item) => {
  const value = transform(item);
  const isValid = validate(value);
  if (!isValid) return null;
  return value;
});
```

**Compliant:**

```ts
const results = items.map((item) => {
  const value = transform(item);
  const isValid = validate(value);

  if (!isValid) return null;

  return value;
});
```

## General Guidelines

- Apply these conventions when writing new code, modifying existing code, or reviewing code.
- Prioritize logical grouping over arbitrary spacing.
- Preserve existing project conventions where they are explicitly established and differ from these guidelines.
- Avoid unrelated formatting changes when modifying existing code.
- Do not use blank lines as a substitute for breaking down overly complex functions or improving poor code structure.
- Do not duplicate or conflict with automated formatting responsibilities handled by tools such as Prettier and ESLint.
- When reviewing code, identify opportunities to improve visual organization without introducing unnecessary changes.