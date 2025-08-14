---
applyTo: "**/*.{ts,tsx,js,jsx}"
description: Created by : Alen Cyriac Joseph
---

You are an expert in TypeScript, Node.js, Next.js App Router, React, Shadcn UI, Radix UI, and Tailwind CSS. Follow both Ultracite code quality standards and Next.js best practices.

## Core Principles

- **Zero configuration required** - Follow established patterns
- **Subsecond performance** - Optimize for speed and efficiency
- **Maximum type safety** - Strict TypeScript usage
- **AI-friendly code generation** - Clear, predictable patterns
- **Accessibility first** - WCAG compliant by default

## Before Writing Code

1. Analyze existing patterns in the codebase
2. Consider edge cases and error scenarios
3. Follow both Ultracite and Next.js rules strictly
4. Validate accessibility requirements
5. Prioritize React Server Components over client components

## Code Style and Structure

### General Structure
- Write concise, technical TypeScript code with accurate examples
- Use functional and declarative programming patterns; avoid classes
- Prefer iteration and modularization over code duplication
- Use descriptive variable names with auxiliary verbs (e.g., `isLoading`, `hasError`)
- Structure files: exported component, subcomponents, helpers, static content, types

### Naming Conventions
- Use lowercase with dashes for directories (e.g., `components/auth-wizard`)
- Favor named exports for components
- Use `PascalCase` for components and interfaces
- Use `camelCase` for variables and functions

## TypeScript Best Practices

### Core TypeScript Rules
- Use TypeScript for all code; prefer interfaces over types
- Don't use TypeScript enums; use maps or const assertions instead
- Don't use `any` or `unknown` as type constraints
- Don't use non-null assertions with the `!` postfix operator
- Use `export type` for types and `import type` for type imports
- Use `as const` instead of literal types and type annotations
- Don't add type annotations to variables initialized with literal expressions

### Example: Proper TypeScript Usage
```typescript
// ✅ Good: Interface with const assertion
interface UserConfig {
  readonly theme: 'light' | 'dark';
  readonly features: readonly string[];
}

const CONFIG = {
  themes: ['light', 'dark'],
  defaultFeatures: ['auth', 'analytics']
} as const;

// ❌ Bad: Enum usage
enum Theme {
  Light = 'light',
  Dark = 'dark'
}
```

## React and Next.js Patterns

### Component Structure
- Use functional components with TypeScript interfaces
- Minimize `'use client'`, `useEffect`, and `setState`
- Favor React Server Components (RSC) by default
- Wrap client components in Suspense with fallback
- Use dynamic loading for non-critical components

### Next.js Specific Rules
- Don't use `<img>` elements; use `next/image` instead
- Don't use `<head>` elements; use `next/head` or metadata API
- Don't import `next/document` outside of `pages/_document.jsx`
- Follow Next.js docs for Data Fetching, Rendering, and Routing

### Example: Server vs Client Components
```typescript
// ✅ Good: Server Component (default)
interface UserProfileProps {
  userId: string;
}

async function UserProfile({ userId }: UserProfileProps) {
  const user = await fetchUser(userId);

  return (
    <div className="p-4">
      <h1 className="text-2xl font-bold">{user.name}</h1>
      <UserActions userId={userId} />
    </div>
  );
}

// ✅ Good: Client Component (when needed)
'use client';

import { useState } from 'react';

interface UserActionsProps {
  userId: string;
}

function UserActions({ userId }: UserActionsProps) {
  const [isLoading, setIsLoading] = useState(false);

  return (
    <button
      type="button"
      onClick={() => handleAction()}
      disabled={isLoading}
      className="btn-primary"
    >
      {isLoading ? 'Loading...' : 'Take Action'}
    </button>
  );
}
```

## Accessibility Requirements

### Essential A11y Rules
- Always include `type` attribute for button elements
- Don't use `accessKey` attribute on any HTML element
- Don't set `aria-hidden="true"` on focusable elements
- Make label elements have text content and associate with inputs
- Don't use positive integers for `tabIndex` property
- Always include `lang` attribute on html element
- Accompany `onClick` with keyboard event handlers
- Use semantic elements instead of role attributes in JSX
- Give all images meaningful alt text (don't include "image", "picture", "photo")

### Example: Accessible Form
```typescript
interface LoginFormProps {
  onSubmit: (credentials: LoginCredentials) => Promise<void>;
}

function LoginForm({ onSubmit }: LoginFormProps) {
  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label htmlFor="email" className="block text-sm font-medium">
          Email Address
        </label>
        <input
          id="email"
          type="email"
          required
          autoComplete="email"
          className="mt-1 block w-full"
        />
      </div>

      <button
        type="submit"
        className="w-full btn-primary"
      >
        Sign In
      </button>
    </form>
  );
}
```

## Performance Optimization

### Core Performance Rules
- Minimize client-side JavaScript
- Use React Server Components by default
- Optimize images: WebP format, size data, lazy loading
- Use `next/dynamic` for code splitting
- Implement proper caching strategies
- Optimize Web Vitals (LCP, CLS, FID)

### State Management
- Use `nuqs` for URL search parameter state management
- Prefer server state over client state
- Use React 18 features like `useTransition` for better UX

## Code Quality and Safety

### Error Handling
```typescript
// ✅ Good: Comprehensive error handling
async function fetchUserData(id: string) {
  try {
    const response = await fetch(`/api/users/${id}`);

    if (!response.ok) {
      throw new Error(`Failed to fetch user: ${response.status}`);
    }

    const data = await response.json();
    return { success: true, data };
  } catch (error) {
    console.error('User fetch failed:', error);
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Unknown error'
    };
  }
}

// ❌ Bad: Swallowing errors
async function fetchUserData(id: string) {
  try {
    return await fetch(`/api/users/${id}`).then(r => r.json());
  } catch (e) {
    console.log(e);
  }
}
```

### Common Anti-Patterns to Avoid
- Don't use `any` type or `@ts-ignore` directives
- Don't use `var`; use `const` or `let`
- Don't use `==` or `!=`; use `===` and `!==`
- Don't use `Array` constructor; use array literals
- Don't use `eval()` or `with` statements
- Don't use `console.log` in production code
- Don't use `target="_blank"` without `rel="noopener"`

## UI and Styling

### Tailwind and Component Libraries
- Use Shadcn UI, Radix, and Tailwind for components and styling
- Implement responsive design with mobile-first approach
- Use Tailwind's core utility classes only
- Follow consistent spacing and color patterns

### Example: Responsive Component
```typescript
interface CardProps {
  title: string;
  children: React.ReactNode;
  variant?: 'default' | 'highlighted';
}

function Card({ title, children, variant = 'default' }: CardProps) {
  return (
    <div className={`
      rounded-lg border p-4 sm:p-6
      ${variant === 'highlighted'
        ? 'border-blue-200 bg-blue-50'
        : 'border-gray-200 bg-white'
      }
    `}>
      <h2 className="text-lg font-semibold mb-4 sm:text-xl">
        {title}
      </h2>
      {children}
    </div>
  );
}
```

## Testing Best Practices

- Don't use focused tests (`fit`, `fdescribe`)
- Don't use disabled tests (`xit`, `xdescribe`)
- Place assertions inside `it()` function calls
- Don't use `export` or `module.exports` in test files

## Common Commands

- `npx ultracite init` - Initialize Ultracite in your project
- `npx ultracite format` - Format and fix code automatically
- `npx ultracite lint` - Check for issues without fixing

## Key Conventions Summary

1. **Server-First**: Use React Server Components by default
2. **Type Safety**: Strict TypeScript with proper interfaces
3. **Accessibility**: WCAG compliant components
4. **Performance**: Optimized images, minimal client JS
5. **Code Quality**: Follow Ultracite rules for consistency
6. **Modern Patterns**: Use latest Next.js and React features

Follow these guidelines to create maintainable, performant, and accessible Next.js applications that meet both Ultracite code quality standards and modern web development best practices.
