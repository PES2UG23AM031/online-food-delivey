# Online Food Delivery System

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-JPA-4479A1?logo=mysql&logoColor=white)

Layered REST backend and web interface for an online food delivery platform built with **Java 17**, **Spring Boot 3.3.5**, **Spring Data JPA**, and **MySQL**.

## Architecture

Follows a clean layered separation across 9 REST controllers:

```text
Controller  →  Service (Business Logic & Design Patterns)  →  Repository (Spring Data JPA)  →  MySQL
     ↕
    DTO (Validated Request / Response Payloads)  &  Model (JPA Entities & Enums)
```

### Order Lifecycle (8 States)

`PLACED` → `PAYMENT_PENDING` → `CONFIRMED` → `PREPARING` → `READY` → `OUT_FOR_DELIVERY` → `DELIVERED` / `CANCELLED`

### Design Patterns Applied

- **Factory** — `PaymentFactory` instantiates payment handlers dynamically.
- **Adapter** — `PaymentGatewayAdapter` + `MockPaymentGatewayAdapter` decouple gateway integration.
- **Observer** — `OrderStatusObserver` notifies customers, restaurants, and delivery agents on status transitions.
- **Strategy** — `PaymentMethod` implementations for Card, UPI, and Cash on Delivery.

## REST Controllers

- `AuthController` — Registration & role-based login
- `CustomerController` — Customer profile & order history
- `RestaurantController` & `MenuController` — Catalog & menu management
- `OrderController` — Order placement, tracking & cancellation
- `PaymentController` — Card, UPI & Cash on Delivery checkout
- `DeliveryController` — Delivery agent status updates
- `ReviewController` — Post-delivery ratings & reviews
- `AdminController` — Admin views for customers, orders & reviews

## Quick Start

1. Ensure **Java 17**, **Maven**, and **MySQL** are installed.
2. Provide your MySQL password via environment variable (defaults to `root` and auto-creates `food_db`):

   ```bash
   export DB_USER=root
   export DB_PASS=your_mysql_password
   mvn clean install
   mvn spring-boot:run
   ```

   *(Windows PowerShell: `$env:DB_PASS="your_mysql_password"`)*

3. Open `index.html` in your browser once the API is running on `http://localhost:8080`.

### Seeded Demo Accounts

| Role | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Restaurant | `restaurant1` | `restaurant123` |
| Delivery Agent | `agent1` | `agent123` |
