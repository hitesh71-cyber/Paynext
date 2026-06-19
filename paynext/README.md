# PayNest – Digital Wallet Backend

PayNest is a backend-based digital wallet application built using Java, Spring Boot, and MySQL. It simulates a secure wallet ecosystem where users can manage accounts, add beneficiaries, perform wallet-to-wallet transfers, pay bills, and track transaction history.

## Features

- User registration and authentication
- Wallet creation and balance management
- Bank account linking
- Beneficiary management
- Wallet-to-wallet money transfer
- Bill payment system
- Transaction history tracking
- Secure transaction PIN verification
- Daily transaction limit validation
- Failed transaction handling and rollback

---

## Tech Stack

- **Language:** Java
- **Framework:** Spring Boot
- **Database:** MySQL
- **ORM:** Hibernate / JPA
- **Build Tool:** Maven
- **API Testing:** Postman

---

## System Architecture

```text
Client Request
      ↓
Controller Layer
      ↓
Service Layer
      ↓
Repository Layer
      ↓
MySQL Database
```

---

## Core Modules

### User Module
- Register new user
- Login user
- Manage profile details

### Wallet Module
- Create wallet
- Check balance
- Add money

### Transaction Module
- Send money
- Receive money
- View transaction history
- Validate transaction PIN

### Beneficiary Module
- Add beneficiaries
- Manage linked accounts

### Bill Payment Module
- Pay utility bills
- Store payment records

---

## API Endpoints

### User APIs

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/users/register` | Register user |
| POST | `/users/login` | User login |

### Wallet APIs

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/wallet/create` | Create wallet |
| GET | `/wallet/balance/{id}` | Check balance |
| POST | `/wallet/add-money` | Add funds |

### Transaction APIs

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/transactions/send` | Transfer money |
| GET | `/transactions/history/{id}` | Get transaction history |

### Beneficiary APIs

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/beneficiary/add` | Add beneficiary |
| GET | `/beneficiary/all/{id}` | Get beneficiaries |

---

## Database Schema

Main entities:
- User
- Wallet
- BankAccount
- Beneficiary
- Transaction
- BillPayment

Relationships:
- One User → One Wallet
- One User → Multiple Beneficiaries
- One Wallet → Multiple Transactions

---

## Security Features

- Transaction PIN verification
- Balance validation before transfer
- Daily transfer limit checks
- Exception handling for failed payments
- Transaction rollback support

---

## Installation & Setup

### Clone repository

```bash
git clone https://github.com/yourusername/paynest.git
cd paynest
```

### Configure MySQL

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/paynest
spring.datasource.username=root
spring.datasource.password=yourpassword
```

### Run project

```bash
mvn spring-boot:run
```

---

## Future Enhancements

- UPI ID support
- QR code payments
- Reward points system
- Email/SMS notifications
- Redis caching
- Docker deployment

---

## Author

Hitesh Baghel

GitHub: https://github.com/yourusername  
LinkedIn: https://linkedin.com/in/yourprofile