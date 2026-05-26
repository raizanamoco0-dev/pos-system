# POS System

A comprehensive Point of Sale (POS) system built in Java with GUI using Java Swing.

## Features

### 1. User Login System
- Cashier authentication with username and password
- Support for multiple cashier accounts
- Invalid login attempt handling

### 2. Cashier Switching
- Seamless switching between cashier accounts without closing application
- Automatic logout and login recording

### 3. Cashier Profile Management
- Edit profile information
- Change password
- Update contact details

### 4. Product Management
- Add new products
- Edit product information
- Delete products
- View available products
- Update stock quantity

### 5. Sales Transaction Module
- Add products to shopping cart
- Compute subtotal and total
- Accept payment and compute change
- Generate simple receipts

### 6. Transaction Logs
- Record all sales transactions
- Log login/logout activities
- Log cashier switching
- Log product updates

### 7. File Handling
- Save/load products (TXT format)
- Save/load cashier accounts
- Save transactions (CSV format)
- Save logs

### 8. Exception Handling
- Invalid input validation
- Empty field checking
- File read/write error handling
- Runtime error management

## Technical Requirements

### GUI
- Implemented using Java Swing
- User-friendly interface
- Responsive and efficient

### OOP Principles
- Classes and Objects
- Encapsulation
- Inheritance (optional)
- Polymorphism (optional)

### Collections Framework
- ArrayList
- HashMap
- LinkedList (optional)
- Queue/Stack (optional)

## Suggested Classes

- Product
- Cashier
- Transaction
- Receipt
- LoginManager
- FileManager
- POSSystem
- Cart
- LogManager

## Getting Started

1. Compile all Java files:
   ```
   javac src/*.java
   ```

2. Run the application:
   ```
   java -cp src POSApplication
   ```

3. Login with sample credentials:
   - Username: `john`
   - Password: `password123`

## Project Structure

```
pos-system/
├── src/
│   ├── Product.java
│   ├── Cashier.java
│   ├── Transaction.java
│   ├── Receipt.java
│   ├── Cart.java
│   ├── LoginManager.java
│   ├── FileManager.java
│   ├── LogManager.java
│   ├── POSSystem.java
│   ├── LoginUI.java
│   ├── MainUI.java
│   ├── POSApplication.java
│   ├── InvalidInputException.java
│   ├── EmptyFieldException.java
│   └── FileOperationException.java
├── data/
│   ├── products.txt
│   ├── cashiers.txt
│   └── transactions.csv
├── logs/
│   └── system_logs.txt
├── receipts/
│   └── [receipt files]
└── README.md
```

## Non-Functional Requirements

- User-friendly and organized interface
- Well-documented code
- Responsive and efficient performance
- Secure login mechanism
- Maintainable and modular design
