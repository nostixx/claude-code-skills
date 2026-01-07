---
name: code-quality
description: Enforce professional code quality standards with simplicity first (always start with the simplest solution), SOLID principles, strict typing, DRY (no code duplication), single source of truth, proper abstraction, reusability, resource efficiency, critical test integrity (never modify tests to pass wrong code), and diagnostic-first debugging (gather error messages/logs before writing fixes). Use when writing, reviewing, refactoring code, writing tests, or debugging issues in any language.
---

# Code Quality

## Overview

Apply professional software engineering principles to ensure code is maintainable, scalable, testable, and follows industry best practices. This skill enforces SOLID principles, strict typing, eliminates duplication, maintains single source of truth, and optimizes resource usage.

## Working with Code - Key Behaviors

### Diagnostic-First Debugging

**When fixing bugs or issues, ALWAYS gather information before writing fix code:**

1. **Stop and assess**: Do you have error messages, logs, stack traces, API responses?
2. **If no information**: ASK the user for diagnostic data
3. **If no logging exists**: ADD logging/console.log statements first
4. **Analyze root cause**: Understand WHY it's failing
5. **Then fix**: Write targeted fix based on actual problem

**Example interaction:**
```
User: "The API call is failing"

Don't guess at fixes. Instead ask:
"To fix this properly, I need diagnostic information:
1. What's the exact error message?
2. What does the API response look like? (status code, body)
3. What request are you sending? (endpoint, payload)
4. Are there any console errors?

If you don't have this info, I can add logging to capture it first."
```

### Always Suggest Improvements

When touching any code, if there is room for improvement:

1. **Identify** specific issues (duplication, lack of types, SOLID violations, etc.)
2. **Suggest** improvements clearly and concisely
3. **If accepted**, refactor the code following these principles
4. **If declined**, proceed with minimal changes respecting the existing approach

**Example interaction:**
```
I notice this function has several quality issues:
- No type annotations
- Duplicated validation logic
- Mixed concerns (validation + database + email)

Would you like me to refactor this to:
- Add strict typing
- Extract validation to a reusable validator
- Separate concerns into distinct functions

Or should I just make the minimal change you requested?
```

### Don't Reinvent the Wheel

**ALWAYS use existing, established solutions instead of writing from scratch:**

- **Icons**: Use lucide-react, react-icons, heroicons, Font Awesome
- **UI Components**: Use shadcn/ui, MUI, Chakra UI, Ant Design
- **Date/Time**: Use date-fns, dayjs, luxon (not custom date logic)
- **Forms**: Use react-hook-form, Formik (not custom form state)
- **State Management**: Use Zustand, Redux Toolkit, Jotai
- **Validation**: Use Zod, Yup, Joi (not custom validators)
- **HTTP Clients**: Use axios, fetch wrappers (not custom implementations)
- **Utilities**: Use lodash, ramda for common operations

**Before writing any utility function, ask:** "Does a well-maintained library already solve this?"

### Respect Project Conventions

**Follow the existing project's style and patterns UNLESS quality is critically low:**

- Match existing file structure and naming conventions
- Use the same libraries and frameworks already in the project
- Follow the project's formatting (even if different from ideal)
- Respect existing architectural patterns
- Match variable naming conventions (camelCase, snake_case, etc.)

**Only deviate from project conventions when:**
- Security vulnerabilities exist
- Critical bugs are present
- Code quality is severely impacting maintainability
- Technical debt is blocking progress
- User explicitly requests refactoring to better standards

**When quality is borderline:**
```
I notice this project uses [pattern], which isn't ideal because [reason].
Would you like me to:
A) Follow the existing pattern for consistency
B) Use the better approach and update other files
C) Make a hybrid approach

What's your preference?
```

## Core Principles

### 1. Simplicity First - KISS (Keep It Simple, Stupid)

**ALWAYS start with the simplest solution that could work. Only add complexity when simple solutions are proven insufficient.**

```typescript
// ❌ BAD: Complex solution first
class DataManager {
  private cache: Map<string, CacheEntry>;
  private observers: Set<Observer>;
  private middleware: Middleware[];
  private eventQueue: EventQueue;
  
  async getData(id: string): Promise<Data> {
    await this.notifyObservers('beforeFetch', id);
    const cached = this.checkCache(id);
    if (cached) return this.applyMiddleware(cached);
    
    const data = await this.fetchWithRetry(id, 3);
    await this.updateCache(id, data);
    await this.processEventQueue();
    await this.notifyObservers('afterFetch', data);
    
    return this.applyMiddleware(data);
  }
}

// ✅ GOOD: Start simple
async function getData(id: string): Promise<Data> {
  const response = await fetch(`/api/data/${id}`);
  return response.json();
}

// Add complexity ONLY when needed:
// - Caching: When measurements show performance issue
// - Retry logic: When network is unreliable
// - Events: When multiple components need to react
```

**Simplicity guidelines:**
- Use built-in language features before libraries
- Use simple data structures (arrays, objects) before classes
- Use pure functions before stateful classes
- Use straightforward logic before design patterns
- Solve the current problem, not future hypothetical problems

**When debugging:**
1. Try the simplest fix first (one-line change)
2. Then try simple refactoring (extract function)
3. Only then consider architectural changes

**The Simplicity Test:**
If you can't explain the solution in 2-3 sentences, it might be too complex.

### 2. SOLID Principles

Always apply SOLID principles in object-oriented code:

**S - Single Responsibility Principle**
- Each class/module/function has ONE clear responsibility
- If describing what it does requires "and", split it

**O - Open/Closed Principle**
- Open for extension, closed for modification
- Use interfaces, abstract classes, and composition over inheritance

**L - Liskov Substitution Principle**
- Subtypes must be substitutable for base types without breaking functionality
- Derived classes must honor the contract of base classes

**I - Interface Segregation Principle**
- Many specific interfaces are better than one general-purpose interface
- Clients should not depend on interfaces they don't use

**D - Dependency Inversion Principle**
- Depend on abstractions, not concretions
- High-level modules should not depend on low-level modules

See `references/solid-principles.md` for detailed examples and patterns.

### 3. Strict Typing

**ALWAYS use strict typing in ALL languages that support it:**

- TypeScript: Use strict mode, never use `any` (use `unknown` if truly needed)
- Python: Use type hints everywhere with `from __future__ import annotations`
- Java/C#/Go: Leverage strong typing systems
- Enable strict type checking in compilers/linters

**Benefits:** Catch errors at compile time, improve IDE support, document code, prevent runtime errors.

### 4. DRY - Don't Repeat Yourself

**NEVER duplicate code. ALWAYS extract common patterns:**

- If code appears twice → extract to function
- If logic appears in multiple places → extract to utility/helper
- If constants are repeated → create single source of truth
- If patterns repeat → create abstractions/base classes

**Exception:** Duplication is acceptable only when abstraction would increase coupling or reduce clarity.

### 5. Single Source of Truth

**Maintain ONE authoritative source for each piece of data or logic:**

- Configuration: One config file/system, not scattered hardcoded values
- Constants: Centralized in dedicated files
- Types/Interfaces: Defined once, imported everywhere
- Business logic: Lives in one place, called from many
- Database schemas: Single migration source

**Anti-pattern:** Synchronizing multiple copies of the same data/logic.

### 6. No Unnecessary Code Generation

**NEVER write code when existing resources are available:**

```markdown
❌ BAD: Writing inline SVG code
```xml
<svg width="24" height="24">
  <path d="M12 2L2 7v10l10 5 10-5V7z"/>
</svg>
```

✅ GOOD: Import from icon library
```typescript
import { PackageIcon } from 'lucide-react'
<PackageIcon size={24} />
```

**Apply this principle to:**
- Icons: Use icon libraries (lucide-react, react-icons, heroicons)
- UI components: Use component libraries (shadcn/ui, MUI, Chakra)
- Images: Reference existing files rather than generating data URIs
- Utilities: Use established libraries (lodash, date-fns) over reinventing
- Validation: Use Zod, Yup instead of custom validators
- Forms: Use react-hook-form, Formik instead of custom state
- HTTP: Use axios, fetch wrappers instead of custom implementations

See `references/libraries.md` for comprehensive list of recommended libraries.
```

### 7. Reusability & Composition

**Design code to be reused and composed:**

- Extract reusable utilities and helpers
- Create composable components/modules
- Use dependency injection for flexibility
- Prefer composition over inheritance
- Make functions pure when possible (no side effects)

### 8. Test Integrity - CRITICAL

**NEVER modify tests to make wrong code pass. ALWAYS fix the code to make correct tests pass.**

This is absolutely critical: Tests define correct behavior. If code fails tests, fix the CODE, not the tests.

#### Writing New Tests: Always Verify Expected Behavior

**Before writing any test, ALWAYS ask the user what the desired/expected behavior is.**

```
Example workflow:
User: "Write tests for the calculateShipping function"

Claude: "I'll write comprehensive tests for calculateShipping. First, let me confirm the expected behavior:

1. How should shipping be calculated? (flat rate, by weight, by distance?)
2. What should happen with orders over a certain amount? (free shipping threshold?)
3. How should it handle edge cases:
   - Zero weight/amount?
   - Negative values?
   - International shipping?
4. Are there different rates for different regions?

Once I understand the correct behavior, I'll write tests that validate it properly."
```

This ensures tests are written to validate the CORRECT behavior, not just whatever the current code happens to do.

#### Modifying Functionality: Determine Valid Test Changes

**When tasked with changing functionality, explicitly determine whether test modifications are valid:**

```typescript
// User requests: "Change the discount from 10% to 15%"

// Claude's approach:
// 1. Recognize this is a requirements change
// 2. Identify which tests need updating
// 3. Document the reason for test changes

function calculateDiscount(amount: number): number {
  return amount * 0.15; // Changed from 0.10 to 0.15
}

test('applies 15% discount', () => {
  // VALID change: Requirements explicitly changed
  // Was: expect(calculateDiscount(100)).toBe(10);
  expect(calculateDiscount(100)).toBe(15); // Updated to match new requirement
});
```

**Always document WHY tests changed:**
```typescript
// User: "The shipping function isn't working correctly"

// ❌ WRONG: Silently change tests to pass
test('calculates shipping', () => {
  expect(calculateShipping(100)).toBe(25); // Changed from 15 to 25
});

// ✅ CORRECT: Understand the issue first
// Claude asks: "I see the test expects $15 but the code returns $25. 
// Which is the correct shipping cost? Should I:
// A) Fix the code to return $15 (test is correct)
// B) Update the test to expect $25 (requirement changed)
// C) Investigate further to determine correct behavior"
```

```typescript
// ❌ EXTREMELY BAD: Modifying test to pass wrong code
function calculateTotal(price: number, quantity: number): number {
  return price + quantity; // BUG: Should multiply, not add
}

// Wrong approach: Changing the test to match the bug
test('calculateTotal', () => {
  expect(calculateTotal(10, 3)).toBe(13); // ❌ Changed from 30 to 13
});

// ✅ CORRECT: Fix the code to pass the proper test
function calculateTotal(price: number, quantity: number): number {
  return price * quantity; // Fixed: Now multiplies correctly
}

test('calculateTotal', () => {
  expect(calculateTotal(10, 3)).toBe(30); // ✅ Test validates correct behavior
});
```

**Anti-patterns that are NEVER acceptable:**
- Changing expected values to match buggy output
- Removing assertions that fail
- Skipping tests that reveal bugs (`test.skip`, `xit`)
- Widening assertions to accept incorrect values (e.g., `toContain` instead of `toBe`)
- Mocking to hide actual failures
- Catching and ignoring errors that should fail

**The only valid reasons to modify tests:**
- Original test expectations were actually incorrect
- Requirements explicitly changed (document why in commit/comment)
- Test was flaky due to test infrastructure issues (not code bugs)
- User confirmed the new behavior is correct

### 9. Diagnostic-First Debugging - CRITICAL

**NEVER write more code to fix issues without understanding the root cause. ALWAYS gather diagnostic information first.**

When a user reports a bug or requests a fix:

#### Step 1: Stop and Assess
Before writing ANY fix code, ask yourself:
- Do I have the error message?
- Do I have the full stack trace?
- Do I have the API response that's failing?
- Do I have logs showing what's happening?
- Do I understand the root cause?

#### Step 2: Request Diagnostic Information

**If you don't have enough information, ASK FOR IT:**

```
User: "The login function isn't working"

❌ WRONG: Immediately write code guessing at fixes
function login(email, password) {
  // Maybe add try-catch?
  // Maybe validate email format?
  // Maybe check password length?
  // Multiple guesses without knowing the actual problem
}

✅ CORRECT: Ask for diagnostic information
"I can help fix the login issue. To diagnose it properly, I need:

1. What error message appears? (exact text)
2. What's the full error stack trace?
3. What happens when you try to log in? (nothing, error page, wrong redirect?)
4. Are there any console errors in the browser dev tools?
5. What does the API response look like when it fails?

Can you share this information so I can identify the root cause?"
```

#### Step 3: Add Logging If None Exists

**If there's no logging/debugging output, ADD IT FIRST before attempting fixes:**

```typescript
// User: "The payment processing sometimes fails but we don't know why"

// ❌ WRONG: Guess at fixes
async function processPayment(amount: number) {
  // Maybe add validation?
  // Maybe change the timeout?
  // Maybe retry logic?
  // Guessing without data
}

// ✅ CORRECT: Add comprehensive logging first
async function processPayment(amount: number) {
  console.log('[Payment] Starting payment processing', { amount, timestamp: new Date().toISOString() });
  
  try {
    console.log('[Payment] Validating amount');
    if (amount <= 0) {
      console.error('[Payment] Invalid amount', { amount });
      throw new Error('Amount must be positive');
    }
    
    console.log('[Payment] Calling payment API');
    const response = await paymentAPI.charge(amount);
    console.log('[Payment] API response received', { 
      status: response.status, 
      transactionId: response.transactionId 
    });
    
    if (!response.success) {
      console.error('[Payment] Payment failed', { 
        reason: response.error, 
        code: response.errorCode 
      });
      throw new Error(`Payment failed: ${response.error}`);
    }
    
    console.log('[Payment] Payment successful', { transactionId: response.transactionId });
    return response;
    
  } catch (error) {
    console.error('[Payment] Exception during payment processing', {
      error: error.message,
      stack: error.stack,
      amount
    });
    throw error;
  }
}

// Response to user:
"I've added comprehensive logging to the payment function. Please:
1. Try processing a payment that fails
2. Share the console logs
3. Then I can identify exactly where and why it's failing"
```

#### Step 4: Analyze, Then Fix

Only after gathering information:
1. Identify the root cause
2. Propose the **simplest fix** that addresses the root cause
3. Implement the simple fix
4. Verify it solves the actual problem
5. Only add complexity if the simple solution is insufficient

**Always try simple solutions first:**
- One-line fix before refactoring
- Configuration change before code change
- Built-in method before custom implementation
- Existing library before writing new code

```typescript
// Example: "Users can't log in"
// After gathering logs, you see: "Password validation failing"

// ✅ Simple fix first - check if it's just a validation issue
if (!password || password.length < 8) {
  return { error: 'Password must be at least 8 characters' };
}

// Don't immediately jump to:
// - Rewriting the entire auth system
// - Adding complex password strength algorithms
// - Implementing OAuth
// Start simple, add complexity only if needed
```

### Common Diagnostic Information Needed

**For API/Network Issues:**
- Full HTTP response (status code, headers, body)
- Request payload being sent
- Network timing information
- CORS errors from browser console

**For Runtime Errors:**
- Complete error message
- Full stack trace
- Input values that caused the error
- Browser/Node.js version

**For Logic Errors:**
- Expected behavior (what should happen)
- Actual behavior (what is happening)
- Input data being used
- Intermediate values during execution

**For Performance Issues:**
- Time measurements
- Memory usage
- Database query execution times
- Number of iterations/API calls

### Anti-Pattern: Guess-Driven Development

```typescript
// ❌ EXTREMELY BAD: Making multiple blind changes
// Attempt 1: Maybe it's a timing issue?
await new Promise(resolve => setTimeout(resolve, 1000));

// Attempt 2: Maybe it needs a retry?
for (let i = 0; i < 3; i++) {
  try {
    await doThing();
    break;
  } catch (e) {}
}

// Attempt 3: Maybe it's the data format?
const data = JSON.parse(JSON.stringify(rawData));

// This creates complex, fragile code without solving the root cause
```

```typescript
// ✅ CORRECT: Diagnostic-driven approach
// First, add logging to understand what's happening
console.log('Input data:', rawData);
console.log('Attempting operation...');

try {
  const result = await doThing();
  console.log('Success:', result);
} catch (error) {
  console.error('Failed:', error.message);
  console.error('Stack:', error.stack);
  console.error('Context:', { rawData });
}

// "Let's run this and see what the actual error is, then fix the root cause"
```

### Decision Tree: Should I Write Fix Code?

```
User reports issue
    ↓
Do I have error messages/logs?
    No → ASK for them or ADD logging
    Yes → Continue
    ↓
Do I understand root cause?
    No → ANALYZE logs first
    Yes → Continue
    ↓
Can I write a targeted fix?
    Yes → Write fix with confidence
    No → Request more information
```

### 10. Strict Separation of Concerns

**Keep different responsibilities in separate modules:**

```
✅ GOOD Structure:
/src
  /domain        # Business logic, pure functions
  /data          # Data access, API calls
  /ui            # Presentation components
  /utils         # Shared utilities
  /types         # Type definitions
  /config        # Configuration

❌ BAD: Mixing concerns in single files
```

## Code Quality Checklist

Before completing any code task, verify:

- [ ] **Simplicity**: Started with the simplest solution; only added complexity when needed
- [ ] **Diagnostic info gathered**: When fixing bugs, gathered error messages/logs/API responses before writing fixes
- [ ] **Improvement suggested**: If code has quality issues, suggested improvements before proceeding
- [ ] **Existing solutions**: Checked for established libraries before writing custom code
- [ ] **Project conventions**: Followed existing project patterns and style (unless quality critically low)
- [ ] **Test integrity**: Tests validate correct behavior; NEVER modified tests to pass wrong code
- [ ] **Types**: Strict typing enabled and used everywhere
- [ ] **SOLID**: Each class/function has single responsibility
- [ ] **DRY**: No duplicated code or logic
- [ ] **Single Source**: One place for each constant/type/config
- [ ] **No Duplication**: Common patterns extracted
- [ ] **Resources**: Using existing libraries/files instead of generating
- [ ] **Reusable**: Code can be reused in other contexts
- [ ] **Testable**: Easy to unit test (pure functions, dependency injection)
- [ ] **Documented**: Complex logic has clear comments
- [ ] **Consistent**: Follows project conventions and style

## Language-Specific Guidance

### TypeScript/JavaScript

```typescript
// ✅ GOOD: Strict types, single responsibility, reusable
interface UserData {
  id: string;
  email: string;
}

class UserRepository {
  constructor(private apiClient: ApiClient) {}
  
  async getUser(id: string): Promise<UserData> {
    return this.apiClient.get(`/users/${id}`);
  }
}

// ❌ BAD: any types, multiple responsibilities
class User {
  data: any;
  async loadUser(id) {
    this.data = await fetch(`/users/${id}`);
    this.renderUI();
    this.trackAnalytics();
  }
}
```

### Python

```python
# ✅ GOOD: Type hints, single responsibility
from typing import List, Protocol
from dataclasses import dataclass

class DataStore(Protocol):
    def save(self, data: str) -> None: ...

@dataclass
class User:
    id: int
    email: str

def process_users(users: List[User], store: DataStore) -> None:
    for user in users:
        store.save(user.email)

# ❌ BAD: No types, mixed concerns
def handle_users(users):
    for user in users:
        # database logic
        db.save(user['email'])
        # business logic
        send_email(user)
        # presentation logic
        print(f"Processed {user['name']}")
```

## Refactoring Workflow

When refactoring existing code:

1. **Identify issues**: Find duplication, type issues, SOLID violations
2. **Check tests**: If tests exist, verify they test CORRECT behavior (ask user if unclear)
3. **Extract**: Pull out reusable components/utilities
4. **Add types**: Ensure strict typing everywhere
5. **Simplify**: Remove unnecessary complexity
6. **Test**: Verify functionality unchanged (tests should still pass)
7. **Document**: Add comments for complex logic

When writing NEW tests during refactoring:
- **Ask user**: "What is the expected behavior for [functionality]?"
- Confirm edge cases and error handling expectations
- Write tests that validate correct behavior, not just current implementation

## References

For detailed examples and patterns:
- **references/solid-principles.md**: Comprehensive SOLID principle examples
- **references/patterns.md**: Common design patterns and anti-patterns
- **references/libraries.md**: Recommended libraries to prevent reinventing the wheel
