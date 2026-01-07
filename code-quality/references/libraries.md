# Recommended Libraries - Don't Reinvent the Wheel

Before writing custom implementations, always check if a well-maintained library exists. This document lists battle-tested libraries for common tasks.

## JavaScript/TypeScript

### UI Components & Icons

**Icons**
- `lucide-react` - Modern, consistent icon set (recommended for React)
- `react-icons` - Large collection including Font Awesome, Material, etc.
- `heroicons` - Tailwind's official icons
- `@mui/icons-material` - Material Design icons

**Component Libraries**
- `shadcn/ui` - Copy-paste components, highly customizable
- `@mui/material` - Material Design, comprehensive
- `@chakra-ui/react` - Accessible, composable components
- `antd` - Enterprise-grade, feature-rich
- `@radix-ui/react` - Headless, accessible primitives

### Forms & Validation

**Form Management**
- `react-hook-form` - Performant, flexible (recommended)
- `formik` - Popular, feature-rich
- `@tanstack/react-form` - Type-safe, framework-agnostic

**Validation**
- `zod` - TypeScript-first schema validation (recommended)
- `yup` - Popular, chainable validation
- `joi` - Node.js validation
- `ajv` - JSON Schema validator

### State Management

**Global State**
- `zustand` - Simple, modern (recommended for most projects)
- `@reduxjs/toolkit` - Redux with less boilerplate
- `jotai` - Atomic state management
- `recoil` - Experimental but powerful

**Server State**
- `@tanstack/react-query` - Server state, caching, synchronization (recommended)
- `swr` - React Hooks for data fetching
- `rtk-query` - Redux Toolkit's data fetching

### Date & Time

**NEVER write custom date logic. Use:**
- `date-fns` - Modern, modular, tree-shakeable (recommended)
- `dayjs` - Lightweight, Moment.js API compatible
- `luxon` - DateTime for modern browsers

### HTTP & API

**HTTP Clients**
- `axios` - Feature-rich, widely used
- `ky` - Modern fetch wrapper
- Native `fetch` with helper wrappers

**API Integration**
- `@trpc/client` - End-to-end type-safe APIs
- `openapi-typescript` - Generate types from OpenAPI specs

### Utilities

**General Utilities**
- `lodash` - Comprehensive utility library
- `lodash-es` - ES module version (better tree-shaking)
- `ramda` - Functional programming utilities

**String Manipulation**
- `validator` - String validators and sanitizers
- `slugify` - Convert strings to URL-friendly slugs

**Number/Math**
- `big.js` - Arbitrary precision decimals
- `mathjs` - Advanced mathematics

**File Handling**
- `papaparse` - CSV parsing
- `xlsx` - Excel file handling
- `pdf-lib` - PDF manipulation

### Testing

**Test Frameworks**
- `vitest` - Fast, Vite-powered (recommended for new projects)
- `jest` - Comprehensive, widely used
- `@testing-library/react` - User-centric component testing

**Test Utilities**
- `msw` - Mock Service Worker for API mocking
- `faker` - Generate fake data for testing

### Build & Development

**Build Tools**
- `vite` - Fast, modern (recommended)
- `webpack` - Powerful, configurable
- `esbuild` - Extremely fast bundler

**Code Quality**
- `eslint` - Linting
- `prettier` - Code formatting
- `typescript` - Type checking
- `husky` - Git hooks

## Python

### Web Frameworks

**API/Web**
- `fastapi` - Modern, fast, type-hinted (recommended)
- `flask` - Lightweight, flexible
- `django` - Full-featured, batteries included

### Data Validation

**NEVER write custom validators:**
- `pydantic` - Type-hinted data validation (recommended)
- `marshmallow` - Object serialization/deserialization
- `cerberus` - Lightweight validation

### Database

**ORMs**
- `sqlalchemy` - Comprehensive, mature (recommended)
- `django-orm` - Django's built-in ORM
- `tortoise-orm` - Async ORM

**Database Tools**
- `alembic` - Database migrations
- `asyncpg` - Fast PostgreSQL driver

### Date & Time

- `arrow` - Better dates and times (recommended)
- `pendulum` - Drop-in replacement for datetime
- `python-dateutil` - Extensions to datetime

### HTTP & API

- `httpx` - Modern, async HTTP client (recommended)
- `requests` - Simple, popular HTTP library
- `aiohttp` - Async HTTP client/server

### Utilities

**General**
- `more-itertools` - Additional iterator tools
- `toolz` - Functional utilities

**Strings**
- `python-slugify` - URL-friendly slugs
- `unidecode` - Unicode to ASCII

**File Handling**
- `pandas` - CSV, Excel, data analysis
- `openpyxl` - Excel file handling
- `PyPDF2` - PDF manipulation
- `python-docx` - Word document handling

### Testing

- `pytest` - Feature-rich testing framework (recommended)
- `pytest-asyncio` - Async support for pytest
- `hypothesis` - Property-based testing
- `factory-boy` - Test fixtures
- `faker` - Generate fake data

### CLI & Scripts

- `click` - Command-line interfaces (recommended)
- `typer` - Type-hinted CLI framework
- `rich` - Beautiful terminal output

## CSS & Styling

**CSS Frameworks**
- `tailwindcss` - Utility-first (recommended for modern apps)
- `bootstrap` - Component-based, widely known
- `bulma` - Modern, flexbox-based

**CSS-in-JS**
- `styled-components` - Component-scoped styles
- `emotion` - Performant, flexible
- Native CSS modules (often sufficient)

## Development Tools

### Version Control

- `git` - Version control
- `pre-commit` - Git hook framework (Python)
- `husky` - Git hooks (JavaScript)

### Code Quality

**JavaScript/TypeScript**
- `eslint` - Linting
- `prettier` - Formatting
- `typescript` - Type checking
- `@typescript-eslint/parser` - TypeScript ESLint

**Python**
- `ruff` - Fast linter & formatter (recommended)
- `black` - Opinionated formatter
- `mypy` - Static type checker
- `pylint` - Code analysis

### Documentation

- `typedoc` - TypeScript documentation
- `sphinx` - Python documentation
- `docusaurus` - Documentation websites
- `storybook` - UI component documentation

## When to Write Custom Code

Only write custom implementations when:

1. **No suitable library exists** after thorough research
2. **Performance critical** and libraries are measurably too slow
3. **Bundle size critical** and libraries add too much weight (rare with tree-shaking)
4. **Simple utility** that would add dependency for 3 lines of code
5. **Learning exercise** (but don't ship to production)

## How to Choose Libraries

Evaluate libraries using these criteria:

1. **Maintenance**: Last updated within 6 months, active issues/PRs
2. **Popularity**: Many downloads/stars (not the only factor)
3. **Type Safety**: TypeScript support or Python type hints
4. **Bundle Size**: Reasonable size, tree-shakeable
5. **Documentation**: Clear docs with examples
6. **Dependencies**: Minimal, well-maintained dependencies
7. **License**: Compatible with your project (MIT, Apache, etc.)

## Anti-Patterns

### ❌ Writing Custom Solutions When Libraries Exist

```typescript
// ❌ BAD: Custom date formatting
function formatDate(date: Date): string {
  const month = date.getMonth() + 1;
  const day = date.getDate();
  const year = date.getFullYear();
  return `${month}/${day}/${year}`;
}

// ✅ GOOD: Use date-fns
import { format } from 'date-fns';
const formatted = format(new Date(), 'MM/dd/yyyy');
```

```typescript
// ❌ BAD: Custom validation
function validateEmail(email: string): boolean {
  return email.includes('@') && email.includes('.');
}

// ✅ GOOD: Use validator or zod
import validator from 'validator';
const isValid = validator.isEmail(email);

// Or with Zod for schemas
import { z } from 'zod';
const emailSchema = z.string().email();
const result = emailSchema.safeParse(email);
```

```typescript
// ❌ BAD: Custom debounce
function debounce(fn: Function, delay: number) {
  let timeout: NodeJS.Timeout;
  return (...args: any[]) => {
    clearTimeout(timeout);
    timeout = setTimeout(() => fn(...args), delay);
  };
}

// ✅ GOOD: Use lodash
import { debounce } from 'lodash';
const debouncedFn = debounce(myFunction, 300);
```

### ❌ Using Too Many Libraries

Balance is key. Don't add a library for every tiny thing:

```typescript
// ❌ BAD: Library for simple task
import { capitalize } from 'lodash';
const name = capitalize(userName);

// ✅ GOOD: Simple enough to write
const name = userName.charAt(0).toUpperCase() + userName.slice(1);
```

## Quick Decision Tree

```
Need functionality
    ↓
Does it exist in standard library?
    Yes → Use standard library
    No → Continue
    ↓
Is it trivial (< 5 lines)?
    Yes → Write it
    No → Continue
    ↓
Does a well-maintained library exist?
    Yes → Use library
    No → Consider writing it
    ↓
Is it core to your business?
    Yes → Consider writing it
    No → Wait for library or find workaround
```

## Resources for Finding Libraries

- **npm**: https://www.npmjs.com/
- **PyPI**: https://pypi.org/
- **GitHub**: Search by topic/language
- **Awesome Lists**: https://github.com/sindresorhus/awesome
- **Best of JS**: https://bestofjs.org/
- **Libraries.io**: https://libraries.io/
