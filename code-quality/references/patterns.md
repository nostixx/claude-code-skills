# Design Patterns and Anti-Patterns

## Simplicity First - KISS Principle

**Keep It Simple, Stupid: The simplest solution that works is usually the best solution.**

### Why Simplicity Matters

- **Easier to understand** - Other developers (including future you) can comprehend it
- **Easier to maintain** - Fewer places for bugs to hide
- **Easier to test** - Simpler code has fewer edge cases
- **Easier to debug** - Fewer moving parts to investigate
- **Faster to write** - Don't over-engineer

### The Complexity Ladder

**Always start at the bottom and climb only when necessary:**

```
Level 1: Built-in language features
   ↓ (only if insufficient)
Level 2: Simple data structures (arrays, objects)
   ↓ (only if insufficient)
Level 3: Pure functions
   ↓ (only if insufficient)
Level 4: Classes with clear responsibilities
   ↓ (only if insufficient)
Level 5: Design patterns
   ↓ (only if insufficient)
Level 6: Architectural patterns
```

### Anti-Pattern: Premature Optimization/Abstraction

```typescript
// ❌ BAD: Over-engineered solution for a simple problem
// Task: Display user's full name

interface INameFormatter {
  format(name: Name): string;
}

interface Name {
  firstName: string;
  middleName?: string;
  lastName: string;
  suffix?: string;
}

class NameFormatterFactory {
  static create(locale: string): INameFormatter {
    switch (locale) {
      case 'en-US':
        return new USNameFormatter();
      case 'ja-JP':
        return new JapaneseNameFormatter();
      default:
        return new DefaultNameFormatter();
    }
  }
}

class USNameFormatter implements INameFormatter {
  format(name: Name): string {
    const parts = [name.firstName, name.middleName, name.lastName, name.suffix]
      .filter(Boolean);
    return parts.join(' ');
  }
}

// ✅ GOOD: Simple solution
function formatName(firstName: string, lastName: string): string {
  return `${firstName} ${lastName}`;
}

// Add complexity ONLY when requirements demand it:
// - Need middle name? Add a parameter
// - Need internationalization? Add it when you actually have international users
// - Don't solve problems you don't have yet
```

### Pattern: Start Simple, Evolve as Needed

```typescript
// Iteration 1: Simplest possible solution
function getUsers() {
  return fetch('/api/users').then(r => r.json());
}

// Iteration 2: Add error handling (when errors occur in production)
async function getUsers() {
  try {
    const response = await fetch('/api/users');
    if (!response.ok) throw new Error('Failed to fetch users');
    return response.json();
  } catch (error) {
    console.error('Error fetching users:', error);
    throw error;
  }
}

// Iteration 3: Add caching (when performance is measured as an issue)
const userCache = new Map();

async function getUsers() {
  if (userCache.has('users')) {
    return userCache.get('users');
  }
  
  const response = await fetch('/api/users');
  if (!response.ok) throw new Error('Failed to fetch users');
  const users = await response.json();
  
  userCache.set('users', users);
  return users;
}

// Each iteration adds complexity only when proven necessary
```

### Simple vs. Simplistic

**Simple** = Easy to understand, appropriate for the problem
**Simplistic** = Too basic, ignores important requirements

```typescript
// ❌ Simplistic: Ignores real requirements
function validateEmail(email: string): boolean {
  return email.includes('@');
}

// ✅ Simple: Handles requirements appropriately
function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

// ❌ Over-engineered: Unnecessary complexity
class EmailValidator {
  private readonly patterns: RegExp[];
  private readonly blacklist: Set<string>;
  
  constructor() {
    this.patterns = [/* complex patterns */];
    this.blacklist = new Set([/* domains */]);
  }
  
  validate(email: Email): ValidationResult {
    // 50 lines of validation logic
  }
}
```

### Choosing Simplicity

**Use this decision process:**

1. **What's the requirement?** Understand the actual need
2. **What's the simplest solution?** Think of the most straightforward approach
3. **Does it meet the requirement?** If yes, use it
4. **Does it create problems?** If no, you're done
5. **Is more complexity justified?** Only if the simple solution fails

### Examples of Simplicity

#### Example 1: Data Storage

```typescript
// ❌ Over-engineered
class DataStore {
  private cache: LRUCache;
  private persistence: PersistenceLayer;
  private strategy: StorageStrategy;
  
  async set(key: string, value: any): Promise<void> {
    await this.strategy.execute(
      () => this.cache.set(key, value),
      () => this.persistence.save(key, value)
    );
  }
}

// ✅ Simple - use built-in features
const data = new Map();
data.set('key', 'value');

// Need persistence? Start simple:
localStorage.setItem('key', JSON.stringify(value));

// Need more? Add incrementally
```

#### Example 2: State Management

```typescript
// ❌ Over-engineered for simple state
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import logger from 'redux-logger';

const reducer = (state = initialState, action) => {
  switch (action.type) {
    case 'SET_USER':
      return { ...state, user: action.payload };
    // ... more cases
  }
};

const store = createStore(reducer, applyMiddleware(thunk, logger));

// ✅ Simple - start with useState
const [user, setUser] = useState(null);

// Need to share across components? Use Context
const UserContext = createContext();

// Need complex state logic? Consider useReducer
const [state, dispatch] = useReducer(reducer, initialState);

// Only use Redux when you have proven you need it
```

#### Example 3: API Calls

```typescript
// ❌ Over-abstracted
class APIService {
  private client: HTTPClient;
  private interceptors: Interceptor[];
  private cache: Cache;
  
  async request<T>(config: RequestConfig): Promise<APIResponse<T>> {
    const cacheKey = this.generateCacheKey(config);
    if (this.cache.has(cacheKey)) return this.cache.get(cacheKey);
    
    config = this.applyInterceptors(config);
    const response = await this.client.execute(config);
    
    this.cache.set(cacheKey, response);
    return response;
  }
}

// ✅ Simple - start with fetch
async function getUser(id: string) {
  const response = await fetch(`/api/users/${id}`);
  return response.json();
}

// Need error handling? Add it
async function getUser(id: string) {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error('Failed to fetch user');
  return response.json();
}

// Need auth? Add it
async function getUser(id: string) {
  const response = await fetch(`/api/users/${id}`, {
    headers: { Authorization: `Bearer ${token}` }
  });
  if (!response.ok) throw new Error('Failed to fetch user');
  return response.json();
}

// Extract when you have 5+ similar functions, not before
```

### Refactoring: When to Add Complexity

**Add complexity when you have evidence of need:**

```
✅ Add caching when:
- Performance profiling shows slow repeated requests
- Users complain about speed
- Analytics show high API costs

✅ Add abstraction when:
- Same pattern duplicated 3+ times
- Requirements clearly indicate future variations
- Testing is difficult without it

✅ Add design pattern when:
- Problem clearly matches pattern's purpose
- Simple approach is proven insufficient
- Team understands the pattern

❌ Don't add complexity for:
- "What if we need to..." (YAGNI - You Aren't Gonna Need It)
- "It's more professional"
- "I want to try this pattern"
- Future-proofing hypothetical scenarios
```

### The Simplicity Test

**Ask these questions:**

1. **Can I explain this in one sentence?**
   - Yes → Good sign of simplicity
   - No → Might be too complex

2. **Could a junior developer understand this?**
   - Yes → Appropriately simple
   - No → Consider simplifying

3. **Am I solving a problem I actually have?**
   - Yes → Appropriate complexity
   - No → Probably over-engineering

4. **Can I delete any code without breaking requirements?**
   - Yes → Do it
   - No → Code is appropriately minimal

### Key Principles

1. **YAGNI** - You Aren't Gonna Need It (don't add features for hypothetical futures)
2. **KISS** - Keep It Simple, Stupid (prefer simple over clever)
3. **Do the simplest thing that could possibly work** (then iterate if needed)
4. **Avoid premature optimization** (make it work, then make it fast if needed)
5. **Delete more than you add** (remove unnecessary complexity)

## Common Design Patterns

### 1. Repository Pattern (Data Access)

**Purpose:** Separate data access logic from business logic.

```typescript
interface User {
  id: string;
  email: string;
  name: string;
}

interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
  delete(id: string): Promise<void>;
}

class DatabaseUserRepository implements UserRepository {
  async findById(id: string): Promise<User | null> {
    return await db.query('SELECT * FROM users WHERE id = ?', [id]);
  }
  
  async save(user: User): Promise<void> {
    await db.query('INSERT INTO users VALUES (?, ?, ?)', [user.id, user.email, user.name]);
  }
  
  // ... other methods
}

// Business logic depends on interface, not implementation
class UserService {
  constructor(private repo: UserRepository) {}
  
  async getUserProfile(id: string): Promise<User> {
    const user = await this.repo.findById(id);
    if (!user) throw new Error('User not found');
    return user;
  }
}
```

### 2. Factory Pattern

**Purpose:** Create objects without specifying exact classes.

```typescript
interface Logger {
  log(message: string): void;
}

class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(message);
  }
}

class FileLogger implements Logger {
  log(message: string): void {
    fs.appendFileSync('log.txt', message + '\n');
  }
}

class LoggerFactory {
  static create(type: 'console' | 'file'): Logger {
    switch (type) {
      case 'console':
        return new ConsoleLogger();
      case 'file':
        return new FileLogger();
    }
  }
}

// Usage
const logger = LoggerFactory.create('console');
logger.log('Hello');
```

### 3. Strategy Pattern

**Purpose:** Define a family of algorithms and make them interchangeable.

```typescript
interface ValidationStrategy {
  validate(value: string): boolean;
}

class EmailValidation implements ValidationStrategy {
  validate(value: string): boolean {
    return value.includes('@');
  }
}

class PhoneValidation implements ValidationStrategy {
  validate(value: string): boolean {
    return /^\d{10}$/.test(value);
  }
}

class Validator {
  constructor(private strategy: ValidationStrategy) {}
  
  validate(value: string): boolean {
    return this.strategy.validate(value);
  }
  
  setStrategy(strategy: ValidationStrategy): void {
    this.strategy = strategy;
  }
}

// Usage
const validator = new Validator(new EmailValidation());
console.log(validator.validate('test@email.com')); // true

validator.setStrategy(new PhoneValidation());
console.log(validator.validate('1234567890')); // true
```

### 4. Composition Over Inheritance

**Purpose:** Favor object composition over class inheritance.

```typescript
// ❌ BAD: Deep inheritance hierarchy
class Animal {
  eat() { console.log('eating'); }
}

class Mammal extends Animal {
  breathe() { console.log('breathing'); }
}

class Dog extends Mammal {
  bark() { console.log('barking'); }
}

// ✅ GOOD: Composition
interface Eater {
  eat(): void;
}

interface Breather {
  breathe(): void;
}

interface Barker {
  bark(): void;
}

class EatingBehavior implements Eater {
  eat(): void { console.log('eating'); }
}

class BreathingBehavior implements Breather {
  breathe(): void { console.log('breathing'); }
}

class BarkingBehavior implements Barker {
  bark(): void { console.log('barking'); }
}

class Dog {
  private eater: Eater;
  private breather: Breather;
  private barker: Barker;
  
  constructor() {
    this.eater = new EatingBehavior();
    this.breather = new BreathingBehavior();
    this.barker = new BarkingBehavior();
  }
  
  eat(): void { this.eater.eat(); }
  breathe(): void { this.breather.breathe(); }
  bark(): void { this.barker.bark(); }
}
```

### 5. Dependency Injection

**Purpose:** Provide dependencies from outside rather than creating them inside.

```typescript
// ❌ BAD: Hard-coded dependency
class UserController {
  private service: UserService;
  
  constructor() {
    this.service = new UserService(); // Hard-coded
  }
}

// ✅ GOOD: Injected dependency
class UserController {
  constructor(private service: UserService) {}
  
  async getUser(id: string) {
    return await this.service.getUser(id);
  }
}

// Dependency injection container
const container = {
  userRepository: new DatabaseUserRepository(),
  userService: new UserService(container.userRepository),
  userController: new UserController(container.userService),
};
```

## Anti-Patterns to Avoid

### 1. God Object

**Problem:** Single class that knows/does too much.

```typescript
// ❌ BAD: God object
class Application {
  private database: Database;
  private users: User[];
  private products: Product[];
  
  connectDatabase() { /* ... */ }
  authenticateUser(email: string, password: string) { /* ... */ }
  authorizeUser(userId: string, resource: string) { /* ... */ }
  createProduct(data: ProductData) { /* ... */ }
  processPayment(amount: number) { /* ... */ }
  sendEmail(to: string, subject: string) { /* ... */ }
  generateReport() { /* ... */ }
  // ... 50 more methods
}

// ✅ GOOD: Separated responsibilities
class DatabaseConnection { /* ... */ }
class AuthenticationService { /* ... */ }
class AuthorizationService { /* ... */ }
class ProductService { /* ... */ }
class PaymentService { /* ... */ }
class EmailService { /* ... */ }
class ReportGenerator { /* ... */ }
```

### 2. Primitive Obsession

**Problem:** Using primitives instead of small objects for simple tasks.

```typescript
// ❌ BAD: Primitives everywhere
function sendEmail(
  to: string,
  from: string,
  subject: string,
  body: string,
  cc: string[],
  bcc: string[],
  priority: number
) {
  // Validation repeated everywhere
  if (!to.includes('@')) throw new Error('Invalid email');
  if (!from.includes('@')) throw new Error('Invalid email');
  // ...
}

// ✅ GOOD: Value objects
class EmailAddress {
  private constructor(private readonly value: string) {
    if (!value.includes('@')) {
      throw new Error('Invalid email address');
    }
  }
  
  static create(email: string): EmailAddress {
    return new EmailAddress(email);
  }
  
  toString(): string {
    return this.value;
  }
}

interface EmailMessage {
  to: EmailAddress;
  from: EmailAddress;
  subject: string;
  body: string;
  cc?: EmailAddress[];
  bcc?: EmailAddress[];
  priority: EmailPriority;
}

enum EmailPriority {
  Low = 1,
  Normal = 2,
  High = 3,
}

function sendEmail(message: EmailMessage) {
  // Validation already done in EmailAddress
  // Strong typing prevents errors
}
```

### 3. Magic Numbers/Strings

**Problem:** Hard-coded values without context.

```typescript
// ❌ BAD: Magic values
function calculatePrice(quantity: number): number {
  if (quantity > 100) {
    return quantity * 9.99 * 0.85; // What do these numbers mean?
  }
  return quantity * 9.99;
}

function getUserStatus(status: number): string {
  if (status === 1) return 'Active';
  if (status === 2) return 'Pending';
  if (status === 3) return 'Inactive';
  return 'Unknown';
}

// ✅ GOOD: Named constants
const UNIT_PRICE = 9.99;
const BULK_DISCOUNT = 0.85;
const BULK_THRESHOLD = 100;

function calculatePrice(quantity: number): number {
  const basePrice = quantity * UNIT_PRICE;
  
  if (quantity > BULK_THRESHOLD) {
    return basePrice * BULK_DISCOUNT;
  }
  
  return basePrice;
}

enum UserStatus {
  Active = 1,
  Pending = 2,
  Inactive = 3,
}

function getUserStatusName(status: UserStatus): string {
  const statusNames = {
    [UserStatus.Active]: 'Active',
    [UserStatus.Pending]: 'Pending',
    [UserStatus.Inactive]: 'Inactive',
  };
  
  return statusNames[status] ?? 'Unknown';
}
```

### 4. Shotgun Surgery

**Problem:** Single change requires modifications across many classes.

```typescript
// ❌ BAD: Scattered logic
class UserController {
  createUser(data: any) {
    if (!data.email.includes('@')) throw new Error('Invalid email');
    // ...
  }
}

class ProfileController {
  updateProfile(data: any) {
    if (!data.email.includes('@')) throw new Error('Invalid email');
    // ...
  }
}

class RegistrationService {
  register(data: any) {
    if (!data.email.includes('@')) throw new Error('Invalid email');
    // ...
  }
}

// ✅ GOOD: Centralized logic
class EmailValidator {
  static validate(email: string): boolean {
    return email.includes('@');
  }
  
  static validateOrThrow(email: string): void {
    if (!this.validate(email)) {
      throw new Error('Invalid email address');
    }
  }
}

class UserController {
  createUser(data: any) {
    EmailValidator.validateOrThrow(data.email);
    // ...
  }
}

class ProfileController {
  updateProfile(data: any) {
    EmailValidator.validateOrThrow(data.email);
    // ...
  }
}
```

### 5. Long Parameter List

**Problem:** Functions with too many parameters.

```typescript
// ❌ BAD: Too many parameters
function createUser(
  firstName: string,
  lastName: string,
  email: string,
  phone: string,
  address: string,
  city: string,
  state: string,
  zip: string,
  country: string,
  birthDate: Date,
  notifications: boolean
) {
  // ...
}

// ✅ GOOD: Object parameter
interface CreateUserParams {
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
  address: {
    street: string;
    city: string;
    state: string;
    zip: string;
    country: string;
  };
  birthDate: Date;
  preferences: {
    notifications: boolean;
  };
}

function createUser(params: CreateUserParams) {
  // ...
}

// Even better: Separate concerns
interface PersonalInfo {
  firstName: string;
  lastName: string;
  birthDate: Date;
}

interface ContactInfo {
  email: string;
  phone: string;
}

interface Address {
  street: string;
  city: string;
  state: string;
  zip: string;
  country: string;
}

interface UserPreferences {
  notifications: boolean;
}

interface CreateUserData {
  personal: PersonalInfo;
  contact: ContactInfo;
  address: Address;
  preferences: UserPreferences;
}
```

## Code Smell Detection

### 1. Large Classes/Functions

**Symptoms:**
- Class has more than 7-10 responsibilities
- Function is longer than 20-30 lines
- Difficult to name clearly

**Solution:** Extract classes/functions

### 2. Duplicate Code

**Symptoms:**
- Same code in multiple places
- Similar logic with small variations

**Solution:** Extract to reusable functions/classes

### 3. Feature Envy

**Symptoms:**
- Method is more interested in other class's data
- Lots of getter calls to another object

**Solution:** Move method to the class it envies

### 4. Data Clumps

**Symptoms:**
- Same group of data items together in many places
- Parameters that always travel together

**Solution:** Create a class/type to group them

## Best Practice Patterns

### Error Handling

```typescript
// ✅ GOOD: Result type pattern
type Result<T, E = Error> = 
  | { success: true; value: T }
  | { success: false; error: E };

async function getUserEmail(id: string): Promise<Result<string>> {
  try {
    const user = await userRepository.findById(id);
    
    if (!user) {
      return { success: false, error: new Error('User not found') };
    }
    
    return { success: true, value: user.email };
  } catch (error) {
    return { success: false, error: error as Error };
  }
}

// Usage
const result = await getUserEmail('123');
if (result.success) {
  console.log(result.value);
} else {
  console.error(result.error.message);
}
```

### Configuration Management

```typescript
// ✅ GOOD: Centralized, typed configuration
interface DatabaseConfig {
  host: string;
  port: number;
  database: string;
  username: string;
  password: string;
}

interface AppConfig {
  database: DatabaseConfig;
  apiUrl: string;
  environment: 'development' | 'staging' | 'production';
  features: {
    enableAuth: boolean;
    enableAnalytics: boolean;
  };
}

const config: AppConfig = {
  database: {
    host: process.env.DB_HOST || 'localhost',
    port: parseInt(process.env.DB_PORT || '5432'),
    database: process.env.DB_NAME || 'myapp',
    username: process.env.DB_USER || 'user',
    password: process.env.DB_PASS || 'password',
  },
  apiUrl: process.env.API_URL || 'http://localhost:3000',
  environment: (process.env.NODE_ENV as any) || 'development',
  features: {
    enableAuth: process.env.ENABLE_AUTH === 'true',
    enableAnalytics: process.env.ENABLE_ANALYTICS === 'true',
  },
};

export default config;
```

## Testing Best Practices

### CRITICAL: Test Integrity

**The #1 Rule: NEVER modify tests to make wrong code pass.**

Tests define the contract of correct behavior. When tests fail:
1. Understand WHY they fail
2. Fix the CODE to meet the contract
3. Only change tests if the contract itself was wrong

#### Workflow: Writing New Tests

**ALWAYS ask the user about expected behavior before writing tests:**

```
User: "Write tests for the user authentication function"

Your response should be:
"I'll write comprehensive tests for authentication. First, let me understand the expected behavior:

1. What should happen with valid credentials? (return token, user object, etc.)
2. What should happen with invalid credentials? (throw error, return null, specific error message?)
3. How should these cases be handled:
   - Empty email/password?
   - Malformed email?
   - User doesn't exist vs. wrong password?
   - Account locked/disabled?
4. Should there be rate limiting? Logging?
5. Any specific error messages or status codes required?

Once I understand the correct behavior, I'll write tests that validate it properly."
```

**Why this matters:**
- Ensures tests validate CORRECT behavior, not just current implementation
- Prevents writing tests that pass buggy code
- Documents expected behavior clearly
- Catches requirement misunderstandings early

#### Workflow: Modifying Functionality

**When changing functionality, determine if test changes are VALID:**

**Scenario 1: Explicit Requirements Change**
```typescript
// User: "Change free shipping threshold from $50 to $75"

// ✅ VALID: Requirements explicitly changed
function qualifiesForFreeShipping(amount: number): boolean {
  return amount >= 75; // Changed from 50
}

test('qualifies for free shipping at $75', () => {
  // VALID change - document the reason
  expect(qualifiesForFreeShipping(75)).toBe(true); // Updated from $50
  expect(qualifiesForFreeShipping(74.99)).toBe(false);
});

// Add comment in commit: "Updated free shipping threshold from $50 to $75 per business requirement"
```

**Scenario 2: Bug Fix - Tests Reveal the Issue**
```typescript
// User: "The discount calculation isn't working"

// Existing test (correct):
test('applies 20% discount', () => {
  expect(calculateDiscount(100, 20)).toBe(80); // Expects $80 after 20% off
});

// Code is wrong (returns 20 instead of 80):
function calculateDiscount(price: number, percent: number): number {
  return price * (percent / 100); // BUG: Returns discount amount, not final price
}

// ❌ WRONG: Change test to expect 20
test('applies 20% discount', () => {
  expect(calculateDiscount(100, 20)).toBe(20); // ❌ Hiding the bug
});

// ✅ CORRECT: Fix the code
function calculateDiscount(price: number, percent: number): number {
  return price * (1 - percent / 100); // ✅ Returns final price
}
```

**Scenario 3: Ambiguous Situation - ASK**
```typescript
// User: "Fix the tax calculation"
// Test expects 10, code returns 8

Your response should be:
"I see a discrepancy in the tax calculation:
- The test expects: $10
- The code returns: $8

Which is correct? 
A) $10 is correct (I'll fix the code to match the test)
B) $8 is correct (requirement changed - I'll update the test and document why)
C) Neither is correct (please specify the correct tax calculation)

This helps ensure I make the right change."
```

#### ❌ Anti-Pattern: Modifying Tests to Pass Bugs

```typescript
// Implementation has a bug
function processOrder(items: Item[], discount: number): number {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0);
  return subtotal - discount; // BUG: Should apply discount as percentage
}

// WRONG: Changing test to match buggy behavior
test('applies discount', () => {
  const items = [{ price: 100 }, { price: 50 }];
  expect(processOrder(items, 10)).toBe(140); // ❌ Changed from 135 to 140
});

// CORRECT: Fix the code
function processOrder(items: Item[], discountPercent: number): number {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0);
  return subtotal * (1 - discountPercent / 100); // ✅ Fixed
}

test('applies discount', () => {
  const items = [{ price: 100 }, { price: 50 }];
  expect(processOrder(items, 10)).toBe(135); // ✅ Validates correct behavior
});
```

#### Common Test Integrity Violations

```typescript
// ❌ BAD: Removing assertions that fail
test('user validation', () => {
  const user = { email: 'invalid' };
  validateUser(user);
  // expect(user.email).toContain('@'); // ❌ Commented out because it fails
});

// ❌ BAD: Skipping failing tests
test.skip('calculates tax correctly', () => { // ❌ Using skip to hide bugs
  expect(calculateTax(100)).toBe(10);
});

// ❌ BAD: Widening assertions to hide failures
test('returns user email', () => {
  const result = getUser('123');
  // expect(result.email).toBe('user@example.com'); // Original assertion
  expect(result).toHaveProperty('email'); // ❌ Weakened to pass
});

// ❌ BAD: Mocking to hide actual bugs
test('processes payment', () => {
  const mockPayment = jest.fn().mockResolvedValue({ success: true });
  // ❌ Mocking the broken function instead of fixing it
  expect(await mockPayment()).toEqual({ success: true });
});

// ✅ GOOD: Proper test that will fail if code is wrong
test('processes payment', async () => {
  const result = await processPayment({ amount: 100, method: 'card' });
  expect(result.success).toBe(true);
  expect(result.transactionId).toBeDefined();
  expect(result.amount).toBe(100);
});
```

### Test Structure Best Practices

#### Arrange-Act-Assert Pattern

```typescript
test('adds item to cart', () => {
  // Arrange: Set up test data
  const cart = new ShoppingCart();
  const item = { id: '1', name: 'Widget', price: 9.99 };
  
  // Act: Perform the action
  cart.addItem(item);
  
  // Assert: Verify the result
  expect(cart.items).toHaveLength(1);
  expect(cart.items[0]).toEqual(item);
  expect(cart.total).toBe(9.99);
});
```

#### Test Descriptions Should Be Clear

```typescript
// ❌ BAD: Vague descriptions
test('works', () => { /* ... */ });
test('test1', () => { /* ... */ });

// ✅ GOOD: Clear, descriptive names
test('adds item to empty cart', () => { /* ... */ });
test('throws error when adding item with negative price', () => { /* ... */ });
test('applies bulk discount when quantity exceeds 10', () => { /* ... */ });
```

#### Test One Thing at a Time

```typescript
// ❌ BAD: Testing multiple behaviors
test('user operations', () => {
  const user = createUser({ name: 'John' });
  expect(user.name).toBe('John');
  
  updateUser(user, { email: 'john@example.com' });
  expect(user.email).toBe('john@example.com');
  
  deleteUser(user);
  expect(getUser(user.id)).toBeNull();
});

// ✅ GOOD: Separate tests for separate behaviors
test('creates user with name', () => {
  const user = createUser({ name: 'John' });
  expect(user.name).toBe('John');
});

test('updates user email', () => {
  const user = createUser({ name: 'John' });
  updateUser(user, { email: 'john@example.com' });
  expect(user.email).toBe('john@example.com');
});

test('deletes user', () => {
  const user = createUser({ name: 'John' });
  deleteUser(user);
  expect(getUser(user.id)).toBeNull();
});
```

#### Test Edge Cases and Error Conditions

```typescript
// ✅ GOOD: Comprehensive test coverage
describe('calculateDiscount', () => {
  test('applies 10% discount for orders over $100', () => {
    expect(calculateDiscount(150)).toBe(15);
  });
  
  test('returns 0 for orders under $100', () => {
    expect(calculateDiscount(50)).toBe(0);
  });
  
  test('handles exactly $100', () => {
    expect(calculateDiscount(100)).toBe(0);
  });
  
  test('throws error for negative amounts', () => {
    expect(() => calculateDiscount(-10)).toThrow('Amount must be positive');
  });
  
  test('handles zero amount', () => {
    expect(calculateDiscount(0)).toBe(0);
  });
  
  test('handles very large amounts', () => {
    expect(calculateDiscount(1000000)).toBe(100000);
  });
});
```

### When Tests Should Change

Valid reasons to modify test expectations:

1. **Requirements Changed**: Business logic legitimately changed
   ```typescript
   // Discount policy changed from 10% to 15%
   test('applies discount', () => {
     // Changed from 10 to 15 due to policy update (document in commit)
     expect(calculateDiscount(100)).toBe(15);
   });
   ```

2. **Original Test Was Wrong**: Test expectation was incorrect from the start
   ```typescript
   // Original test had wrong expectation
   test('calculates area', () => {
     // Was: expect(calculateArea(5)).toBe(25); // Wrong formula was in test
     expect(calculateArea(5)).toBe(78.54); // Corrected: π * r²
   });
   ```

3. **Test Infrastructure Issues**: Flaky due to timing, randomness (not bugs)
   ```typescript
   // Flaky due to timing, not code bug
   test('debounces input', async () => {
     // Added wait to account for debounce timing
     await waitFor(() => expect(mockFn).toHaveBeenCalledTimes(1));
   });
   ```

### Test Code Quality

Test code should follow the same quality standards as production code:

```typescript
// ❌ BAD: Duplicated test setup
test('scenario 1', () => {
  const user = { id: '1', email: 'test@example.com', name: 'Test' };
  // test logic
});

test('scenario 2', () => {
  const user = { id: '1', email: 'test@example.com', name: 'Test' };
  // test logic
});

// ✅ GOOD: Reusable test fixtures
function createTestUser(overrides = {}) {
  return {
    id: '1',
    email: 'test@example.com',
    name: 'Test',
    ...overrides,
  };
}

test('scenario 1', () => {
  const user = createTestUser();
  // test logic
});

test('scenario 2', () => {
  const user = createTestUser({ name: 'Different' });
  // test logic
});
```

### Key Testing Principles

1. **Tests define correctness** - They specify what "working" means
2. **Fix code, not tests** - When tests fail, the code is wrong
3. **Tests are documentation** - They show how code should be used
4. **Test behavior, not implementation** - Focus on what, not how
5. **Keep tests independent** - Each test should run in isolation
6. **Make tests readable** - Other developers should understand them easily
7. **Test edge cases** - Don't just test the happy path

## Debugging & Diagnostic Patterns

### The Golden Rule: Information Before Action

**NEVER write fix code without understanding the problem. ALWAYS gather diagnostic information first.**

### Anti-Pattern: Guess-Driven Development

```typescript
// ❌ EXTREMELY BAD: Making blind changes without understanding the issue
// User: "The user data isn't loading"

// Attempt 1: Maybe it's async timing?
async function loadUserData(id: string) {
  await new Promise(resolve => setTimeout(resolve, 2000));
  return fetchUser(id);
}

// Attempt 2: Maybe it needs a retry?
async function loadUserData(id: string) {
  for (let i = 0; i < 5; i++) {
    try {
      return await fetchUser(id);
    } catch (e) {
      if (i === 4) throw e;
    }
  }
}

// Attempt 3: Maybe it's the cache?
async function loadUserData(id: string) {
  localStorage.removeItem('user-cache');
  return fetchUser(id);
}

// Attempt 4: Maybe it's CORS?
async function loadUserData(id: string) {
  return fetch(`https://api.example.com/users/${id}`, {
    mode: 'no-cors'
  });
}

// Result: Complex, fragile code that might not even fix the real issue
```

### Correct Pattern: Diagnostic-First Approach

```typescript
// ✅ CORRECT: Add comprehensive logging first
async function loadUserData(id: string) {
  console.log('[loadUserData] Starting', { id, timestamp: new Date().toISOString() });
  
  try {
    console.log('[loadUserData] Validating ID');
    if (!id) {
      console.error('[loadUserData] Invalid ID', { id });
      throw new Error('User ID is required');
    }
    
    console.log('[loadUserData] Fetching user from API');
    const startTime = performance.now();
    
    const response = await fetch(`https://api.example.com/users/${id}`);
    const duration = performance.now() - startTime;
    
    console.log('[loadUserData] API response received', {
      status: response.status,
      statusText: response.statusText,
      duration: `${duration.toFixed(2)}ms`,
      headers: Object.fromEntries(response.headers.entries())
    });
    
    if (!response.ok) {
      const errorBody = await response.text();
      console.error('[loadUserData] API returned error', {
        status: response.status,
        body: errorBody
      });
      throw new Error(`API error: ${response.status} ${response.statusText}`);
    }
    
    const data = await response.json();
    console.log('[loadUserData] Data parsed successfully', {
      userId: data.id,
      hasEmail: !!data.email,
      hasName: !!data.name
    });
    
    console.log('[loadUserData] Completed successfully');
    return data;
    
  } catch (error) {
    console.error('[loadUserData] Exception caught', {
      message: error.message,
      stack: error.stack,
      name: error.name,
      id
    });
    throw error;
  }
}

// Now run this and ask user: "What do the console logs show?"
// This reveals the actual problem instead of guessing
```

### Requesting Diagnostic Information

**Template responses for common scenarios:**

#### Scenario 1: API/Network Issues
```
"To diagnose this API issue, I need:

1. **HTTP Response Details:**
   - Status code (200, 404, 500, etc.)
   - Response body (full JSON or error message)
   - Response headers (especially CORS-related)

2. **Request Details:**
   - What URL is being called?
   - What's in the request payload?
   - What method (GET, POST, etc.)?

3. **Console Errors:**
   - Any errors in browser DevTools Console?
   - Any network errors in DevTools Network tab?

4. **Timing:**
   - Does it fail immediately or after a timeout?

Please share this information or let me add logging to capture it."
```

#### Scenario 2: Runtime Errors
```
"I need the complete error information to fix this properly:

1. **Full error message** (exact text)
2. **Complete stack trace** (all the lines showing where it failed)
3. **Input values** that caused the error
4. **Browser/Node.js version**
5. **When does it happen?** (always, sometimes, specific conditions?)

Can you share a screenshot of the error or copy-paste the console output?"
```

#### Scenario 3: Logic Errors (Wrong Output)
```
"To fix this logic issue, I need to understand the discrepancy:

1. **Expected behavior:** What should happen?
2. **Actual behavior:** What is happening instead?
3. **Input data:** What values are you using?
4. **Intermediate values:** What does the data look like at each step?

If you don't have this info, I can add console.log statements to trace the execution."
```

#### Scenario 4: Performance Issues
```
"To optimize this, I need performance metrics:

1. **Timing information:** How long does it take?
2. **What's slow?** (API calls, database queries, rendering, calculations?)
3. **Data volume:** How much data is being processed?
4. **Frequency:** How often does this run?

I can add performance.now() measurements to identify bottlenecks."
```

### Logging Best Practices

#### Structure Your Logs

```typescript
// ✅ GOOD: Structured, consistent logging
console.log('[Module] Action', { context, data, timestamp });
console.error('[Module] Error description', { error, context });

// Examples:
console.log('[Auth] User login attempt', { 
  email: user.email, 
  timestamp: new Date().toISOString() 
});

console.error('[Payment] Transaction failed', {
  transactionId,
  amount,
  error: error.message,
  userId
});
```

#### Log Levels

```typescript
// ✅ GOOD: Appropriate log levels
console.log()   // General information
console.info()  // Important information
console.warn()  // Warnings that don't break functionality
console.error() // Errors that need attention
console.debug() // Detailed debugging info (can be filtered out in production)

// Use consistently:
console.log('[UserService] Fetching user', { id });
console.warn('[UserService] User not in cache, fetching from API', { id });
console.error('[UserService] Failed to fetch user', { id, error: error.message });
```

#### What to Log

```typescript
// ✅ GOOD: Log the right information
async function processOrder(order: Order) {
  // Log entry point with input
  console.log('[processOrder] Starting', { orderId: order.id, itemCount: order.items.length });
  
  // Log key decision points
  if (order.total > 1000) {
    console.log('[processOrder] Large order detected, flagging for review', { total: order.total });
  }
  
  // Log external calls
  console.log('[processOrder] Charging payment', { amount: order.total });
  const payment = await chargePayment(order.total);
  console.log('[processOrder] Payment result', { success: payment.success, transactionId: payment.id });
  
  // Log errors with context
  if (!payment.success) {
    console.error('[processOrder] Payment failed', {
      orderId: order.id,
      amount: order.total,
      reason: payment.error
    });
    throw new Error('Payment failed');
  }
  
  // Log completion
  console.log('[processOrder] Completed successfully', { orderId: order.id });
  return payment;
}
```

### Production vs Development Logging

```typescript
// ✅ GOOD: Environment-aware logging
const isDevelopment = process.env.NODE_ENV === 'development';

function log(message: string, data?: any) {
  if (isDevelopment) {
    console.log(message, data);
  }
}

function logError(message: string, error: Error, context?: any) {
  // Always log errors, even in production
  console.error(message, {
    error: error.message,
    stack: isDevelopment ? error.stack : undefined, // Stack traces only in dev
    ...context
  });
  
  // In production, also send to error tracking service
  if (!isDevelopment) {
    errorTrackingService.captureException(error, context);
  }
}
```

### Debugging Decision Tree

```
Issue reported
    ↓
Do I have error messages/logs/responses?
    Yes → Analyze them
    No → ↓
    
Is there existing logging in the code?
    Yes → Ask user to run it and share logs
    No → ↓
    
Add comprehensive logging:
    1. Entry points (function start, parameters)
    2. Decision points (if/else branches)
    3. External calls (API, database)
    4. Error cases (try/catch)
    5. Exit points (return values)
    ↓
Ask user to reproduce issue and share logs
    ↓
Analyze logs to identify root cause
    ↓
Write targeted fix
    ↓
Verify fix solves the actual problem
```

### Common Debugging Mistakes

```typescript
// ❌ BAD: Silent failure
try {
  await riskyOperation();
} catch (e) {
  // Swallowing error, no one knows it failed
}

// ✅ GOOD: Log and handle appropriately
try {
  await riskyOperation();
} catch (e) {
  console.error('[Operation] Failed', { error: e.message, stack: e.stack });
  throw e; // or handle appropriately
}

// ❌ BAD: Vague logging
console.log('error'); // What error? Where? Why?

// ✅ GOOD: Descriptive logging
console.error('[PaymentProcessor] Failed to charge card', {
  cardLast4: card.last4,
  amount: charge.amount,
  error: error.message,
  timestamp: new Date().toISOString()
});

// ❌ BAD: Logging sensitive data
console.log('User data:', { password: user.password, ssn: user.ssn });

// ✅ GOOD: Redact sensitive information
console.log('User data:', { 
  email: user.email, 
  passwordSet: !!user.password,
  ssnLast4: user.ssn.slice(-4)
});
```

