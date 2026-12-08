### 10/24/2026
- established initial project structure and classes/models/services (base and derived classes); under commit `14f9b4a`
- no notable errors or bugs
- utilized AI to assist with understanding the requirements for the project

### 10/29/2026
- implemented models and DataStore to read and write json files;
- made account an abstract class, created customer and admin accounts;
- implemented cart class to hold orders, calculate prices; persistent data via DataStore use
- removed unneeded classes that were taking up space
- utilized AI to assist in understand JSON serialization and deserialization
- cart class wasn't saving data for a bit, but was fixed by adding a save method to the cart class and calling it in the appropriate places

### 11/3/2026
- implemented seasonal visibility
- no notable errors or bugs
- no AI assistance 

### 11/10/2026
- implemented cart add/change/remove functionality, found out i can't use many abstract classes due to json serialization
- turned in 3B for grading
- began adding pricing and operations rules
- encountered a bug with the baker's dozen rule; it was calling name instead of category. fixed
- implemented the beginnings of an account system; only loose string passwords. worked as a prototype
- utilized AI to assist in understanding how to structure the data
- utilized AI to assit in implementing an interface (IDataRepository)

### 11/16/2026
- implemented account system with proper password hashing and salting; replaced the loose string password matching
- implemented order confirmation system tied to accounts; guest order confirmations are shown but not persisted
- implemented order saving, deleting, and applying to the cart; tied directly to accounts
- bug with order confirmation system; it was tied to a separate json and the account couldn't pull from it lol. fixed
- first implemented order confirmation system for accounts only; then created a simple guest version
- utilized AI to assist in understanding how to structure the data further
- utilized AI to assist in implementing a secure password hashing and salting system
- utilized AI to assist in implementing the order confirmation system and wiring it to controls

### 11/17/2026
- final bug fixes and testing; no notable errors or bugs
- final pushes
- done

## Program Overview for Clients

### What This Application Does

This is a **bakery ordering and management system** designed as a Windows desktop application. Think of it as a digital ordering counter for a bakery. The application serves two distinct user types: customers and administrators.

**For Customers:** The system lets you browse a menu of baked goods, add items to a shopping cart, and place orders for pickup at a specified time. You can create an account to save your contact information and maintain a history of your orders. Each item in the menu displays essential details like price, what category it belongs to, and how much advance notice the bakery needs to prepare it. For instance, breads require 48 hours notice, while other items need 24 hours. The system also includes special pricing rules—like the "baker's dozen" promotion where buying 13 items of the same category gives you a discount.

**For Administrators:** Managers can log in to view system information and manage the backend of the bakery operation. They can track orders and understand what customers are ordering.

The application uses a login system with secure password protection, so your account credentials are stored safely using industry-standard encryption methods. You can review your past orders, place new orders, and even save orders as drafts to complete later.

### How It Helps

**Customer Benefits:** Instead of calling or visiting the bakery repeatedly, customers have a convenient 24/7 self-service ordering platform. You know exactly how long the bakery needs to prepare your order, can plan ahead, and reduce wait times at pickup. Creating an account saves you from re-entering your contact information every time.

**Bakery Benefits:** The system gives the bakery a clear record of what customers are ordering and when they want pickups. This helps with inventory planning, staff scheduling, and understanding customer preferences. The order confirmation system ensures there are no mix-ups about who ordered what.

### Current Limitations

**What the system cannot do yet:**

- **No payment processing:** Orders are taken, but payment must be handled separately (in person or by phone).
- **No real-time notifications:** Customers don't receive updates when their order status changes from "baking" to "ready."
- **No delivery:** The system only handles pickup orders, not delivery.
- **Limited menu customization:** You can't request modifications to items (like "extra frosting" or "no nuts").
- **No promotional code system:** There's no way to apply discount codes beyond the built-in baker's dozen rule.
- **Single location only:** The system is designed for one bakery location, not a chain.

---

## Technical Architecture and Object-Oriented Design

### System Architecture

The application is built using a **Windows Forms graphical interface** with a layered architecture separating concerns into Models, Services, and UI Forms. The system persists data using JSON files stored locally, which the application reads from and writes to as needed.

**Core Design Layers:**

1. **Models (Domain Layer):** These represent the core business entities—`MenuItem`, `Order`, `OrderLine`, `Cart`, `UserAccount`, and `SavedOrder`. Models contain the data and minimal business logic directly related to their state.

2. **Services (Business Logic Layer):** Services like `AccountService`, `MenuService`, `OrderConfirmationService`, and `SavedOrderService` handle operations that involve multiple models and implement business rules. They act as intermediaries between the UI forms and the data persistence layer.

3. **Data Persistence Layer:** The `DataStore` class and `IDataRepository` interface manage reading from and writing to JSON files. This abstraction allows the system to change storage mechanisms without affecting the rest of the application.

4. **UI Layer (Forms):** Windows Forms (`WelcomeForm`, `CustomerOrdering`, `CustomerAccount`, `AdminLogin`, etc.) handle user interaction and delegate business logic to services.

### Key Object-Oriented Principles Implemented

**Inheritance:**
The `SeasonalItem` class inherits from `MenuItem`, extending the base menu item with seasonal date ranges (`SeasonStart` and `SeasonEnd`). This allows the system to represent both permanent and temporary menu items without code duplication. The base `MenuItem` class defines common properties like `Name`, `Price`, `Category`, and `Description`, while `SeasonalItem` adds seasonal-specific behavior.

**Encapsulation:**
The `UserAccount` class encapsulates password verification logic within a `VerifyPassword()` method, hiding the complexity of password hashing from the caller. The `Cart` class encapsulates the list of `OrderLine` items and provides controlled methods (`AddItem()`, `UpdateQuantity()`, `RemoveItem()`) to modify its contents, preventing direct manipulation of the underlying collection. This protects the cart's integrity—for example, the `UpdateQuantity()` method ensures that invalid quantities are handled appropriately by removing items or rejecting negative values.

**Polymorphism and Interfaces:**
The `IDataRepository` interface defines a contract for data access operations. This abstraction allows multiple implementations (the current `DataStore` class reads/writes JSON) to satisfy the same interface. The `AccountService` depends on `IDataRepository` rather than a concrete class, making the system flexible and testable. If the bakery wanted to switch to a database in the future, only the `IDataRepository` implementation would need to change, leaving `AccountService` and other services unchanged.

**Abstraction:**
The `PasswordHasher` service abstracts away the cryptographic details of password hashing and verification. External code doesn't need to know *how* passwords are secured—only that they *are* secured. The `MenuService` abstracts menu retrieval and filtering logic, so forms don't need to know how menus are loaded or filtered by season.

**Single Responsibility Principle (SRP):**
Each service has one clear responsibility: `AccountService` handles accounts, `MenuService` handles menu items, `OrderConfirmationService` handles order confirmations, and `SavedOrderService` handles saved orders. The `PasswordHasher` is solely responsible for password operations. This separation makes code easier to test and maintain.

### Business Logic and Constraints

The system implements several business rules embedded in the service layer:

- **Lead Time Calculation:** The `MenuItem.LeadTime` property uses a computed property to enforce that breads require 48 hours preparation while other items need 24 hours. This logic lives in the model because it's a property of the item itself.

- **Baker's Dozen Rule:** Pricing logic ensures that when customers order 13 or more items in the same category, they receive a discount. This rule is enforced during cart calculation.

- **Order Confirmation Tracking:** Orders receive a unique confirmation number, status tracking (Received → Baking → Ready → Picked Up/Cancelled), and are tied to customer accounts for persistence.

- **Password Security:** Passwords are never stored in plain text. The `PasswordHasher` uses salted hashing to securely store credentials, preventing even administrators from reading actual passwords.

### Testing and Data Flow

The system was tested through:

1. **Manual user workflow testing:** Creating accounts, adding items to cart, placing orders, and verifying persistence.
2. **Data serialization testing:** Ensuring JSON read/write operations correctly preserve order and account data across application restarts.
3. **Business rule testing:** Validating that pricing rules (baker's dozen), lead times, and order statuses work as intended.
4. **Account security testing:** Confirming that password verification works and that duplicate email registrations are prevented.

The application flow follows a typical **Model-View-Controller-like pattern**: forms collect user input, call services with that input, services invoke models and repositories, and repositories persist changes to storage. This separation ensures that business logic is testable independently of the UI.

Overall, the system demonstrates core OOP principles—encapsulation protects data integrity, inheritance reduces code duplication, interfaces provide flexibility, and proper separation of concerns makes the codebase maintainable and extensible for future enhancements.