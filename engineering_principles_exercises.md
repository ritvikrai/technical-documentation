# Engineering Principles Exercises

Progressive exercises to apply software engineering principles to actual code examples.

---

## 🟢 Easy Exercises

### Exercise 1: Single Responsibility Principle (SRP)

**Problem:** Fix this class that violates SRP

```python
class UserManager:
    def __init__(self):
        self.users = []
    
    def add_user(self, name, email):
        # Add user to database
        user = {"name": name, "email": email}
        self.users.append(user)
        return user
    
    def send_welcome_email(self, user):
        # Send email via SMTP
        import smtplib
        server = smtplib.SMTP('smtp.example.com')
        server.send_message(f"Welcome {user['name']}!")
        server.quit()
    
    def validate_email(self, email):
        # Email validation logic
        return "@" in email and "." in email
    
    def generate_report(self):
        # Create CSV report
        import csv
        with open('users.csv', 'w') as f:
            writer = csv.writer(f)
            for user in self.users:
                writer.writerow([user['name'], user['email']])
```

**Task:** Refactor this class to follow SRP. Create separate classes for each responsibility.

**Verification:**
- [ ] Each class has only one reason to change
- [ ] Class names clearly describe their single purpose
- [ ] Changes to email sending don't affect user management

---

### Exercise 2: DRY Principle

**Problem:** Eliminate code duplication

```python
class OrderProcessor:
    def process_order(self, order):
        # Validate order
        if not order.get('customer_id'):
            raise ValueError("Missing customer ID")
        if not order.get('items'):
            raise ValueError("No items in order")
        if not order.get('total_amount'):
            raise ValueError("Missing total amount")
        
        # Process payment
        print(f"Processing payment of ${order['total_amount']}")
        return {"status": "processed"}
    
    def process_refund(self, order):
        # Validate order
        if not order.get('customer_id'):
            raise ValueError("Missing customer ID")
        if not order.get('items'):
            raise ValueError("No items in order")
        if not order.get('total_amount'):
            raise ValueError("Missing total amount")
        
        # Process refund
        print(f"Refunding ${order['total_amount']}")
        return {"status": "refunded"}
```

**Task:** Apply DRY principle to eliminate duplicated validation logic.

**Verification:**
- [ ] No duplicated validation logic
- [ ] Single source of truth for order validation
- [ ] Changes to validation rules only need to be made in one place

---

### Exercise 3: KISS Principle

**Problem:** Simplify this overly complex code

```python
def calculate_discount_price(price, customer_type, years_as_customer, order_total, is_first_order):
    discount_multiplier = 1.0
    
    # Complex nested logic for discount calculation
    if customer_type == 'premium':
        if years_as_customer > 5:
            if order_total > 1000:
                if is_first_order:
                    discount_multiplier = 0.8
                else:
                    discount_multiplier = 0.85
            elif order_total > 500:
                discount_multiplier = 0.9
            else:
                discount_multiplier = 0.95
        elif years_as_customer > 2:
            if order_total > 500:
                discount_multiplier = 0.9
            else:
                discount_multiplier = 0.95
        else:
            discount_multiplier = 0.98
    elif customer_type == 'regular':
        if years_as_customer > 3:
            if order_total > 750:
                discount_multiplier = 0.95
            else:
                discount_multiplier = 0.98
        else:
            discount_multiplier = 1.0
    else:
        discount_multiplier = 1.0
    
    return price * discount_multiplier
```

**Task:** Simplify this function following KISS principle while maintaining the same functionality.

**Verification:**
- [ ] Cyclomatic complexity reduced to ≤10
- [ ] Logic is easier to understand and modify
- [ ] Function still produces correct results

---

## 🟡 Medium Exercises

### Exercise 4: Open/Closed Principle (OCP)

**Problem:** Make this code open for extension but closed for modification

```python
class ReportGenerator:
    def generate_report(self, data, format_type):
        if format_type == 'pdf':
            # PDF generation logic
            print("Generating PDF report...")
            return f"PDF: {data}"
        elif format_type == 'excel':
            # Excel generation logic
            print("Generating Excel report...")
            return f"Excel: {data}"
        elif format_type == 'csv':
            # CSV generation logic
            print("Generating CSV report...")
            return f"CSV: {data}"
        else:
            raise ValueError(f"Unsupported format: {format_type}")
```

**Task:** Refactor to follow OCP so new report formats can be added without modifying this class.

**Verification:**
- [ ] New formats can be added by creating new classes
- [ ] ReportGenerator class doesn't need modification for new formats
- [ ] Uses polymorphism for format handling

---

### Exercise 5: Dependency Inversion Principle (DIP)

**Problem:** High-level module depends on low-level modules

```python
class OrderService:
    def __init__(self):
        self.database = MySQLDatabase()  # Direct dependency
        self.email_service = SMTPEmailService()  # Direct dependency
    
    def place_order(self, order_data):
        # Save to specific database
        self.database.save(order_data)
        
        # Send email via specific service
        self.email_service.send_order_confirmation(order_data.customer_email)

class MySQLDatabase:
    def save(self, data):
        print(f"Saving to MySQL: {data}")

class SMTPEmailService:
    def send_order_confirmation(self, email):
        print(f"Sending SMTP email to: {email}")
```

**Task:** Apply DIP to make OrderService depend on abstractions, not concrete classes.

**Verification:**
- [ ] OrderService depends only on interfaces/protocols
- [ ] Database and email services can be swapped without changing OrderService
- [ ] Dependencies are injected via constructor

---

### Exercise 6: Interface Segregation Principle (ISP)

**Problem:** "God interface" that forces clients to depend on methods they don't use

```python
from abc import ABC, abstractmethod

class WorkerInterface(ABC):
    @abstractmethod
    def work(self):
        pass
    
    @abstractmethod
    def eat(self):
        pass
    
    @abstractmethod
    def sleep(self):
        pass
    
    @abstractmethod
    def attend_meeting(self):
        pass
    
    @abstractmethod
    def submit_expenses(self):
        pass

class Robot(WorkerInterface):
    def work(self):
        print("Robot working")
    
    def eat(self):
        raise NotImplementedError("Robots don't eat")
    
    def sleep(self):
        raise NotImplementedError("Robots don't sleep")
    
    def attend_meeting(self):
        print("Robot attending meeting")
    
    def submit_expenses(self):
        raise NotImplementedError("Robots don't have expenses")
```

**Task:** Apply ISP to create focused interfaces that clients actually need.

**Verification:**
- [ ] No client is forced to implement methods it doesn't use
- [ ] Interfaces are narrowly focused
- [ ] Robot class only implements relevant methods

---

## 🔴 Hard Exercises

### Exercise 7: Liskov Substitution Principle (LSP) with Complex Inheritance

**Problem:** Subclass that breaks substitutability

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def set_width(self, width):
        self.width = width
    
    def set_height(self, height):
        self.height = height
    
    def get_area(self):
        return self.width * self.height

class Square(Rectangle):
    def __init__(self, side):
        super().__init__(side, side)
    
    def set_width(self, width):
        self.width = width
        self.height = width  # Square maintains equal sides
    
    def set_height(self, height):
        self.width = height
        self.height = height  # Square maintains equal sides

# This breaks LSP!
def process_rectangle(rect):
    rect.set_width(5)
    rect.set_height(4)
    return rect.get_area()  # Expected: 20, but Square returns 16
```

**Task:** Fix the LSP violation while maintaining the ability to work with both rectangles and squares.

**Verification:**
- [ ] Square can be substituted for Rectangle without breaking correctness
- [ ] No unexpected behavior when using base class interface
- [ ] Code works correctly with both Rectangle and Square objects

---

### Exercise 8: Hexagonal Architecture Refactoring

**Problem:** Monolithic code that mixes business logic with infrastructure concerns

```python
import sqlite3
import requests
from datetime import datetime

class UserService:
    def __init__(self):
        self.db_connection = sqlite3.connect('users.db')
        self.api_client = requests.Session()
    
    def create_user(self, user_data):
        # Business logic mixed with infrastructure
        if not user_data.get('email') or '@' not in user_data['email']:
            raise ValueError("Invalid email")
        
        # Database operations (infrastructure)
        cursor = self.db_connection.cursor()
        cursor.execute(
            "INSERT INTO users (name, email, created_at) VALUES (?, ?, ?)",
            (user_data['name'], user_data['email'], datetime.now())
        )
        user_id = cursor.lastrowid
        
        # External API call (infrastructure)
        response = self.api_client.post(
            'https://api.emailservice.com/send-welcome',
            json={'email': user_data['email'], 'user_id': user_id}
        )
        
        # More business logic
        if response.status_code == 200:
            self.db_connection.commit()
            return {'user_id': user_id, 'status': 'active'}
        else:
            self.db_connection.rollback()
            raise Exception("Failed to send welcome email")
```

**Task:** Refactor to hexagonal architecture with clear separation between domain logic and infrastructure.

**Verification:**
- [ ] Core business logic has zero external dependencies
- [ ] Database and API operations are in separate adapters
- [ ] Domain logic can be tested without external infrastructure
- [ ] Ports (interfaces) define contracts between core and adapters

---

### Exercise 9: Event-Driven Architecture with Domain Events

**Problem:** Tightly coupled modules that directly call each other

```python
class OrderService:
    def __init__(self):
        self.inventory_service = InventoryService()
        self.notification_service = NotificationService()
        self.analytics_service = AnalyticsService()
    
    def place_order(self, order):
        # Direct coupling to multiple services
        self.inventory_service.reserve_items(order.items)
        self.notification_service.send_order_confirmation(order.customer_email)
        self.analytics_service.track_order_placed(order)
        
        return {"status": "placed"}

class InventoryService:
    def reserve_items(self, items):
        print(f"Reserving inventory: {items}")
    
    def check_availability(self, items):
        print(f"Checking availability: {items}")

class NotificationService:
    def send_order_confirmation(self, email):
        print(f"Sending confirmation to: {email}")

class AnalyticsService:
    def track_order_placed(self, order):
        print(f"Tracking order: {order}")
```

**Task:** Implement event-driven architecture to decouple these services.

**Verification:**
- [ ] Services communicate via events, not direct calls
- [ ] New services can be added without modifying existing ones
- [ ] Events are typed and documented
- [ ] No circular dependencies between services

---

### Exercise 10: Complete System Refactoring with Multiple Principles

**Problem:** A system that violates multiple principles simultaneously

```python
import json
import sqlite3
import smtplib
from datetime import datetime

class ECommerceSystem:
    def __init__(self):
        self.db = sqlite3.connect('ecommerce.db')
        self.email_server = smtplib.SMTP('smtp.example.com')
    
    def process_order_and_handle_everything(self, raw_order_data):
        # Parse and validate (mixed concerns)
        try:
            order_data = json.loads(raw_order_data)
        except:
            return {"error": "Invalid JSON"}
        
        if not order_data.get('customer_email'):
            return {"error": "Missing email"}
        
        # Database operations
        cursor = self.db.cursor()
        cursor.execute(
            "INSERT INTO orders (customer_email, total, status) VALUES (?, ?, ?)",
            (order_data['customer_email'], order_data.get('total', 0), 'pending')
        )
        order_id = cursor.lastrowid
        
        # Inventory management
        for item in order_data.get('items', []):
            cursor.execute(
                "UPDATE inventory SET quantity = quantity - ? WHERE product_id = ?",
                (item['quantity'], item['product_id'])
            )
        
        # Payment processing (hardcoded)
        if order_data.get('payment_method') == 'credit_card':
            print(f"Charging credit card: ${order_data.get('total', 0)}")
        elif order_data.get('payment_method') == 'paypal':
            print(f"Charging PayPal: ${order_data.get('total', 0)}")
        
        # Email sending
        self.email_server.send_message(
            f"Order {order_id} confirmed for {order_data['customer_email']}"
        )
        
        # Analytics tracking
        print(f"Tracking order {order_id} for analytics")
        
        self.db.commit()
        return {"order_id": order_id, "status": "confirmed"}
```

**Task:** Refactor this entire system applying multiple principles:
- SRP: Separate concerns
- OCP: Make payment methods extensible
- DIP: Depend on abstractions
- Hexagonal architecture: Separate core from infrastructure
- Event-driven: Use events for cross-cutting concerns

**Verification:**
- [ ] Each class has a single responsibility
- [ ] New payment methods can be added without modification
- [ ] Core business logic is independent of infrastructure
- [ ] System uses events for loose coupling
- [ ] All dependencies are injected through interfaces
- [ ] Code is testable and maintainable

---

## 🎯 Challenge Exercises

### Exercise 11: Plugin Architecture with Dynamic Loading

**Task:** Create a plugin architecture that allows loading modules at runtime without modifying core code.

**Requirements:**
- Plugin interface/protocol
- Dynamic plugin discovery and loading
- Plugin lifecycle management
- Error handling for plugin failures
- Plugin configuration system

---

### Exercise 12: CQRS and Event Sourcing Implementation

**Task:** Implement a simplified CQRS (Command Query Responsibility Segregation) and Event Sourcing system.

**Requirements:**
- Separate command and query models
- Event store for persistence
- Event replay functionality
- Snapshot support for performance
- Event versioning and migration

---

## 📝 Submission Guidelines

For each exercise:
1. **Before:** Identify which principles are violated
2. **After:** Show refactored code that follows the principles
3. **Explanation:** Describe what you changed and why
4. **Verification:** Confirm all verification criteria are met

### Code Quality Requirements:
- Include type hints
- Add docstrings for public methods
- Handle errors appropriately
- Follow clean code conventions
- Include basic unit tests where applicable

### Submission Format:
```markdown
## Exercise X: [Principle Name]

### Violations Identified:
- [List of violated principles]

### Refactored Code:
```python
# Your refactored code here
```

### Explanation:
[Your explanation of changes]

### Verification:
- [x] All verification criteria met
```

Good luck! These exercises will help you internalize software engineering principles through practical application.
