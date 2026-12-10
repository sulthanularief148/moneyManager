# Money Manager API

**A Spring Boot 3 REST API for personal finance tracking: income, expenses and categories with JWT authentication, email account activation, Excel export and scheduled email reminders.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> A learning project built while following a Spring Boot full-stack course (the base package `in.bushansirgur.moneymanager` comes from the course). It is the backend for the "Money Mate" expense tracker front end.

---

## Overview

Money Manager lets each user register, activate their account by email, log in, and keep their own income and expense records, organised into custom categories. The API powers a dashboard (balance, totals and recent transactions), supports filtering and sorting, exports data to Excel, emails those Excel reports, and sends daily reminder and summary emails on a schedule.

## Key Features

- **Registration with email activation** – new profiles receive an activation link; login is allowed only for active accounts.
- **Stateless JWT authentication** – Spring Security with a custom `JwtRequestFilter`, BCrypt password hashing and 10-hour tokens.
- **Categories** – create, list, list by type (income or expense) and update, each with a name and icon.
- **Income and expenses** – add, list (current month) and delete entries with name, icon, date, amount and category.
- **Dashboard** – total balance, total income, total expense, the latest five incomes and expenses, and a merged recent-transactions feed sorted by date.
- **Filtering** – by type, date range and keyword, with sorting by date, amount or name in either direction.
- **Excel export** – download income or expense reports as `.xlsx` (Apache POI), or have them emailed as attachments.
- **Scheduled emails (IST)** – a daily reminder at 22:00 to log the day's transactions and a daily expense summary table at 23:00.
- **Per-user data isolation** – every query is scoped to the authenticated profile.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 21 |
| Framework | Spring Boot 3.5 (Web, Data JPA, Security, Mail, Scheduling) |
| Auth | Spring Security, JJWT 0.11, BCrypt |
| Database | MySQL 8 via Hibernate (PostgreSQL driver also on the classpath) |
| Excel | Apache POI (poi-ooxml) |
| Email | Spring Mail over SMTP (configured for Brevo) |
| Boilerplate | Lombok |
| Build | Maven (wrapper included) |
| Container | Docker (Eclipse Temurin 21 JRE) |

## Project Structure

```
src/main/java/in/bushansirgur/moneymanager/
  config/        SecurityConfig – filter chain, CORS, password encoder
  security/      JwtRequestFilter – validates the Bearer token on each request
  util/          JwtUtil – token creation and validation
  controller/    Profile, Category, Income, Expense, Dashboard, Filter, Excel, Email, Home
  service/       Business logic, ExcelService, EmailService, NotificationService (scheduled jobs)
  repository/    Spring Data JPA repositories
  entity/        Profile, Category, Income, Expense
  dto/           Request / response objects
src/main/resources/
  application.properties        Main configuration
  application-prod.properties   Production profile
Dockerfile                      Runtime image for the packaged JAR
```

## API Reference

All routes are served under the context path **`/api/v1.0`**. Everything except the public routes requires `Authorization: Bearer <token>`.

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/status`, `/health` | Public | Health check |
| POST | `/register` | Public | Create a profile and send the activation email |
| GET | `/activate?token=…` | Public | Activate a profile |
| POST | `/login` | Public | Returns a JWT and the user profile |
| GET | `/profile` | JWT | Current user's profile |
| POST | `/categories` | JWT | Create a category |
| GET | `/categories` | JWT | List the user's categories |
| GET | `/categories/{type}` | JWT | List categories of one type (`income` / `expense`) |
| PUT | `/categories/{categoryId}` | JWT | Update a category |
| POST | `/incomes` | JWT | Add an income |
| GET | `/incomes` | JWT | Current month's incomes |
| DELETE | `/incomes/{id}` | JWT | Delete an income |
| POST | `/expenses` | JWT | Add an expense |
| GET | `/expenses` | JWT | Current month's expenses |
| DELETE | `/expenses/{id}` | JWT | Delete an expense |
| GET | `/dashboard` | JWT | Totals and recent transactions |
| POST | `/filter` | JWT | Filter by `type`, `startDate`, `endDate`, `keyword`, `sortField`, `sortOrder` |
| GET | `/excel/download/income` | JWT | Download incomes as `.xlsx` |
| GET | `/excel/download/expense` | JWT | Download expenses as `.xlsx` |
| GET | `/email/income-excel` | JWT | Email the income report to the user |
| GET | `/email/expense-excel` | JWT | Email the expense report to the user |

## Getting Started

### Prerequisites

- JDK 21
- A MySQL 8 database
- An SMTP account for activation and report emails (for example Brevo, Mailtrap or Gmail with an app password)

### Configuration

Keep credentials out of source control: set them as environment variables and reference them from `application.properties`, for example:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.mail.host=${MAIL_HOST}
spring.mail.port=587
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}
spring.mail.properties.mail.smtp.from=${MAIL_FROM}

jwt.secret=${JWT_SECRET}
money.manager.frontend.url=${FRONTEND_URL}
app.activation.url=${BACKEND_URL}
```

| Variable | Description |
|----------|-------------|
| `DB_URL` | JDBC URL, e.g. `jdbc:mysql://localhost:3306/moneymanager` |
| `DB_USERNAME`, `DB_PASSWORD` | Database credentials |
| `MAIL_HOST`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | SMTP settings |
| `JWT_SECRET` | Long random string used to sign tokens |
| `FRONTEND_URL` | Front-end URL used in reminder emails |
| `BACKEND_URL` | API base URL used to build activation links |

`spring.jpa.hibernate.ddl-auto=update` creates and updates the tables on start-up, so no separate migration step is needed for local development.

### Run locally

```bash
git clone https://github.com/sulthanularief148/moneyManager.git
cd moneyManager
./mvnw spring-boot:run
```

The API starts on Spring Boot's default port (8080) at `http://localhost:8080/api/v1.0`. Check it with:

```bash
curl http://localhost:8080/api/v1.0/health
```

### Build

```bash
./mvnw clean package
```

This produces `target/moneymanager-0.0.1-SNAPSHOT.jar`.

## Docker

The `Dockerfile` packages a pre-built JAR, so build it first:

```bash
./mvnw clean package
docker build -t money-manager-api .
docker run -p 8080:8080 \
  -e DB_URL=... -e DB_USERNAME=... -e DB_PASSWORD=... \
  -e JWT_SECRET=... -e FRONTEND_URL=... -e BACKEND_URL=... \
  money-manager-api
```

The image declares `EXPOSE 9090`; the application itself listens on 8080 unless `server.port` (or `SERVER_PORT`) is set, so map the port you configure.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
