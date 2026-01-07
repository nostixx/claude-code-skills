# SOLID Principles - Detailed Guide

## Single Responsibility Principle (SRP)

**Definition:** A class should have one, and only one, reason to change. Each module or class should be responsible for a single part of the functionality.

### Examples

#### ❌ BAD: Multiple Responsibilities

```typescript
class User {
  constructor(public name: string, public email: string) {}
  
  // Database responsibility
  save() {
    database.insert('users', this);
  }
  
  // Email responsibility
  sendWelcomeEmail() {
    emailService.send(this.email, 'Welcome!');
  }
  
  // Validation responsibility
  isValid(): boolean {
    return this.email.includes('@');
  }
  
  // Reporting responsibility
  generateReport(): string {
    return `User Report: ${this.name}`;
  }
}
```

#### ✅ GOOD: Single Responsibilities Separated

```typescript
// Data model - single responsibility: hold user data
interface User {
  name: string;
  email: string;
}

// Database operations - single responsibility: persist users
class UserRepository {
  save(user: User): void {
    database.insert('users', user);
  }
  
  findById(id: string): User | null {
    return database.findOne('users', { id });
  }
}

// Email operations - single responsibility: send emails
class UserEmailService {
  sendWelcomeEmail(user: User): void {
    emailService.send(user.email, 'Welcome!');
  }
}

// Validation - single responsibility: validate users
class UserValidator {
  isValid(user: User): boolean {
    return user.email.includes('@') && user.name.length > 0;
  }
}

// Reporting - single responsibility: generate reports
class UserReportGenerator {
  generate(user: User): string {
    return `User Report: ${user.name}`;
  }
}
```

## Open/Closed Principle (OCP)

**Definition:** Software entities should be open for extension but closed for modification. You should be able to add new functionality without changing existing code.

### Examples

#### ❌ BAD: Modifying existing code for new features

```typescript
class PaymentProcessor {
  processPayment(amount: number, type: string) {
    if (type === 'credit_card') {
      // Credit card logic
      console.log(`Processing credit card payment: $${amount}`);
    } else if (type === 'paypal') {
      // PayPal logic
      console.log(`Processing PayPal payment: $${amount}`);
    } else if (type === 'bitcoin') {
      // Adding bitcoin requires modifying this class
      console.log(`Processing Bitcoin payment: $${amount}`);
    }
  }
}
```

#### ✅ GOOD: Extensible without modification

```typescript
interface PaymentMethod {
  process(amount: number): void;
}

class CreditCardPayment implements PaymentMethod {
  process(amount: number): void {
    console.log(`Processing credit card payment: $${amount}`);
  }
}

class PayPalPayment implements PaymentMethod {
  process(amount: number): void {
    console.log(`Processing PayPal payment: $${amount}`);
  }
}

class BitcoinPayment implements PaymentMethod {
  process(amount: number): void {
    console.log(`Processing Bitcoin payment: $${amount}`);
  }
}

class PaymentProcessor {
  constructor(private paymentMethod: PaymentMethod) {}
  
  processPayment(amount: number): void {
    this.paymentMethod.process(amount);
  }
}

// Usage - adding new payment methods doesn't modify existing code
const processor = new PaymentProcessor(new BitcoinPayment());
processor.processPayment(100);
```

## Liskov Substitution Principle (LSP)

**Definition:** Objects of a superclass should be replaceable with objects of a subclass without breaking the application. Subtypes must be substitutable for their base types.

### Examples

#### ❌ BAD: Violating substitution

```typescript
class Rectangle {
  constructor(protected width: number, protected height: number) {}
  
  setWidth(width: number): void {
    this.width = width;
  }
  
  setHeight(height: number): void {
    this.height = height;
  }
  
  area(): number {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  setWidth(width: number): void {
    this.width = width;
    this.height = width; // Violates LSP - changes behavior
  }
  
  setHeight(height: number): void {
    this.width = height;
    this.height = height; // Violates LSP - changes behavior
  }
}

// This breaks when using Square instead of Rectangle
function testRectangle(rect: Rectangle) {
  rect.setWidth(5);
  rect.setHeight(4);
  console.assert(rect.area() === 20); // Fails for Square!
}
```

#### ✅ GOOD: Proper substitution

```typescript
interface Shape {
  area(): number;
}

class Rectangle implements Shape {
  constructor(private width: number, private height: number) {}
  
  area(): number {
    return this.width * this.height;
  }
}

class Square implements Shape {
  constructor(private side: number) {}
  
  area(): number {
    return this.side * this.side;
  }
}

// Works correctly with any Shape
function printArea(shape: Shape) {
  console.log(`Area: ${shape.area()}`);
}

printArea(new Rectangle(5, 4)); // Works
printArea(new Square(5)); // Works
```

## Interface Segregation Principle (ISP)

**Definition:** Clients should not be forced to depend on interfaces they don't use. Many specific interfaces are better than one general-purpose interface.

### Examples

#### ❌ BAD: Fat interface forces unnecessary dependencies

```typescript
interface Worker {
  work(): void;
  eat(): void;
  sleep(): void;
  getDressed(): void;
}

class HumanWorker implements Worker {
  work(): void { console.log('Working'); }
  eat(): void { console.log('Eating'); }
  sleep(): void { console.log('Sleeping'); }
  getDressed(): void { console.log('Getting dressed'); }
}

class RobotWorker implements Worker {
  work(): void { console.log('Working'); }
  eat(): void { throw new Error('Robots don\'t eat'); }
  sleep(): void { throw new Error('Robots don\'t sleep'); }
  getDressed(): void { throw new Error('Robots don\'t get dressed'); }
}
```

#### ✅ GOOD: Segregated interfaces

```typescript
interface Workable {
  work(): void;
}

interface Eatable {
  eat(): void;
}

interface Sleepable {
  sleep(): void;
}

interface Dressable {
  getDressed(): void;
}

class HumanWorker implements Workable, Eatable, Sleepable, Dressable {
  work(): void { console.log('Working'); }
  eat(): void { console.log('Eating'); }
  sleep(): void { console.log('Sleeping'); }
  getDressed(): void { console.log('Getting dressed'); }
}

class RobotWorker implements Workable {
  work(): void { console.log('Working'); }
  // Only implements what it needs
}

// Functions depend only on what they need
function makeWork(worker: Workable): void {
  worker.work();
}

function provideLunch(eater: Eatable): void {
  eater.eat();
}
```

## Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions.

### Examples

#### ❌ BAD: High-level depends on low-level

```typescript
class MySQLDatabase {
  save(data: string): void {
    console.log(`Saving to MySQL: ${data}`);
  }
}

class UserService {
  private database: MySQLDatabase;
  
  constructor() {
    this.database = new MySQLDatabase(); // Tight coupling
  }
  
  saveUser(user: string): void {
    this.database.save(user);
  }
}

// Switching databases requires changing UserService
```

#### ✅ GOOD: Both depend on abstraction

```typescript
interface Database {
  save(data: string): void;
}

class MySQLDatabase implements Database {
  save(data: string): void {
    console.log(`Saving to MySQL: ${data}`);
  }
}

class PostgreSQLDatabase implements Database {
  save(data: string): void {
    console.log(`Saving to PostgreSQL: ${data}`);
  }
}

class MongoDBDatabase implements Database {
  save(data: string): void {
    console.log(`Saving to MongoDB: ${data}`);
  }
}

class UserService {
  constructor(private database: Database) {}
  
  saveUser(user: string): void {
    this.database.save(user);
  }
}

// Easy to switch databases without changing UserService
const userService = new UserService(new PostgreSQLDatabase());
userService.saveUser('John Doe');
```

## Python Examples

### Single Responsibility Principle

```python
from dataclasses import dataclass
from typing import Protocol

# ❌ BAD
class User:
    def __init__(self, name: str, email: str):
        self.name = name
        self.email = email
    
    def save(self) -> None:
        # Database logic
        pass
    
    def send_email(self) -> None:
        # Email logic
        pass
    
    def validate(self) -> bool:
        # Validation logic
        pass

# ✅ GOOD
@dataclass
class User:
    name: str
    email: str

class UserRepository:
    def save(self, user: User) -> None:
        # Database logic
        pass

class UserEmailService:
    def send_welcome_email(self, user: User) -> None:
        # Email logic
        pass

class UserValidator:
    def validate(self, user: User) -> bool:
        return '@' in user.email and len(user.name) > 0
```

### Dependency Inversion Principle

```python
from abc import ABC, abstractmethod
from typing import Protocol

# ✅ GOOD: Using Protocol (duck typing with type safety)
class Database(Protocol):
    def save(self, data: str) -> None: ...

class MySQLDatabase:
    def save(self, data: str) -> None:
        print(f"Saving to MySQL: {data}")

class PostgreSQLDatabase:
    def save(self, data: str) -> None:
        print(f"Saving to PostgreSQL: {data}")

class UserService:
    def __init__(self, database: Database):
        self.database = database
    
    def save_user(self, user: str) -> None:
        self.database.save(user)

# Usage with dependency injection
db = PostgreSQLDatabase()
service = UserService(db)
service.save_user("John Doe")
```

## Key Takeaways

1. **SRP**: Each class/function has one clear job
2. **OCP**: Extend behavior through new classes, not by modifying existing ones
3. **LSP**: Subtypes must honor the contract of base types
4. **ISP**: Many small interfaces beat one large interface
5. **DIP**: Depend on abstractions, inject dependencies

## When to Apply

- **Always** apply SRP and DIP - they improve every codebase
- **Often** apply OCP and ISP - especially in libraries and frameworks
- **Consider** LSP when designing inheritance hierarchies (prefer composition over inheritance)
