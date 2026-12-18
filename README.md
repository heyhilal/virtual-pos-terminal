# 💳 Virtual POS Terminal

A full-stack Virtual POS application built with **.NET 8 Web API** and **Angular**, focusing on secure payment processing, reliable transaction management, and modern backend development practices.

The project follows **Clean Architecture** principles and implements **CQRS, MediatR, Redis-based idempotency, and resilient communication with Polly**.

It provides a simulated payment environment with transaction tracking, payment cancellation, input validation, and a responsive payment interface.

---

## ✨ Features

### Backend
- Secure Payment Processing
- Payment Cancellation and Transaction Management
- Redis-Based Idempotency to Prevent Duplicate Requests
- Payment Status Tracking (Success / Failed)
- CQRS Pattern with MediatR
- Clean Architecture
- Input Validation with FluentValidation and Luhn Algorithm
- Secure Logging with Card Number Masking
- Retry and Circuit Breaker Policies with Polly
- Global Exception Handling with RFC 7807 Problem Details
- PostgreSQL Integration with Entity Framework Core
- RESTful API Design

### Frontend
- Angular-Based Payment Interface
- Angular Material UI Components
- Saved Cards and Addresses (LocalStorage)
- Coupon Support
- Shipping Options
- Payment Status Display

---

## 🛠 Tech Stack

### Backend
- C#
- .NET 8
- ASP.NET Core Web API
- Entity Framework Core
- PostgreSQL
- Npgsql
- Redis
- MediatR
- CQRS
- Polly
- Serilog
- FluentValidation

### Frontend
- Angular
- TypeScript
- Angular Material
- HTML5
- CSS3

### Architecture & Practices
- Clean Architecture
- RESTful API
- Dependency Injection
- Middleware
- Idempotency
- Input Validation
- Exception Handling

### Tools
- Docker
- Docker Compose
- Git
- GitHub
- DBeaver

---

## 🧱 Architecture

The application is structured using **Clean Architecture** to separate business logic from infrastructure concerns.

```text
                CorePay.API
                     |
                     v
             CorePay.Application
                     |
                     v
               CorePay.Domain
                     ^
                     |
           CorePay.Infrastructure
```

### Project Structure

| Layer | Responsibility |
|---|---|
| CorePay.API | HTTP endpoints, middleware, and application configuration |
| CorePay.Application | Business use cases, CQRS commands, queries, and handlers |
| CorePay.Domain | Core business entities and rules |
| CorePay.Infrastructure | Database access, Redis, and external integrations |
| DummyBank.API | Simulated bank integration |

---

## 🔄 Payment Flow

1. The user submits payment information through the Angular interface.
2. The card information is validated using the Luhn Algorithm.
3. The request is dispatched through MediatR to the appropriate Command Handler.
4. Redis-based idempotency prevents duplicate payment processing.
5. The payment is processed in the simulated payment environment.
6. Transaction information is stored in PostgreSQL.
7. The payment status is returned to the client.
8. Sensitive card information is masked in application logs.

---

## ⚙️ Getting Started

### Prerequisites

Make sure the following tools are installed:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js and npm](https://nodejs.org/)
- [Angular CLI](https://angular.dev/tools/cli)
- [Docker](https://www.docker.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/heyhilal/virtual-pos-terminal.git
cd virtual-pos-terminal
```

### 2. Configure Environment Variables

Create a `.env` file in the project root directory:

```env
POSTGRES_PASSWORD=your_local_database_password
```

This file is used by Docker Compose and should never be committed to Git.

### 3. Start PostgreSQL and Redis

Start the required infrastructure services:

```bash
docker compose up -d
```

### 4. Configure Backend Secrets

The backend uses ASP.NET Core User Secrets to store sensitive configuration locally.

Set the database connection string:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=corepaydb;Username=hilal_sanal_pos;Password=YOUR_PASSWORD;Include Error Detail=true" --project CorePay.API
```

Replace `YOUR_PASSWORD` with the password configured in your local environment.

### 5. Run the Backend

```bash
cd CorePay.API
dotnet restore
dotnet run
```

### 6. Run the Frontend

Open a separate terminal:

```bash
cd frontend
npm install
ng serve
```

Open the local URL displayed by Angular CLI in your browser.

---

## 🔐 Security Practices

- Sensitive configuration is stored outside source control.
- Database credentials are managed through environment variables and User Secrets.
- `.env` files are excluded using `.gitignore`.
- Card numbers are masked in application logs.
- Input validation is performed before payment processing.
- Idempotency helps prevent duplicate payment requests.

**Note:** This project simulates payment processing and is intended for educational and development purposes. It is not connected to a real payment network.

---

## 👩‍💻 Developer

**Hilal Aslan**

- GitHub: [@heyhilal](https://github.com/heyhilal)
- LinkedIn: [Hilal Aslan](https://www.linkedin.com/in/hilal-aslan-26289729a/)

---

## 📄 About the Project

This project was developed during my internship to gain practical experience in backend and full-stack development.

It provided hands-on experience with **.NET Web API, Clean Architecture, CQRS, MediatR, Redis, Polly, Serilog, PostgreSQL, Docker, and Angular**, with a particular focus on secure and reliable payment processing.
