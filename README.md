# Personal Money Tracker

A full-stack web application for tracking money lent to friends, repayments, and outstanding balances.

## Overview

Money Tracker simplifies informal lending by recording money sent and returned, organizing transactions by friend, and calculating pending balances in Indian rupees.

## Features

- Add friends and select them when recording transactions.
- Record money sent or returned, including amount, purpose and optional notes.
- View transaction history with automatically assigned dates.
- View total sent, total returned and pending balances on a dashboard.
- Review friend-wise balances and transaction histories.
- Persist friend and transaction records in PostgreSQL through REST APIs.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Fetch API |
| Backend | Java 17, Spring Boot 3.5.15, Spring Web |
| Persistence | Spring Data JPA, PostgreSQL |
| Build and packaging | Maven, Dockerfile |

## Architecture

Browser → JSON REST API → Spring Boot controllers → Spring Data JPA repositories → PostgreSQL

## Repository structure

```text
Personal-Money-Tracker/              # HTML, CSS and JavaScript frontend
money-tracker/money-tracker/         # Spring Boot backend
  src/main/java/                     # Controllers, models and repositories
  src/main/resources/                # Application configuration
  pom.xml                            # Maven dependencies
  Dockerfile                         # Container build configuration
```

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /api/friends | Retrieve friends |
| POST | /api/friends | Add a friend |
| GET | /api/transactions | Retrieve transactions |
| POST | /api/transactions | Record a transaction |

## Local setup

Prerequisites: Java 17, PostgreSQL, Git and Python 3 (for serving static files).

1. Clone the repository:
   ```bash
   git clone https://github.com/Bermishasu2006/money-tracker.git
   cd money-tracker
   ```
2. Create a local PostgreSQL database named `money_tracker`.
3. Replace hardcoded datasource settings in the backend's `src/main/resources/application.properties` with environment-variable placeholders:
   ```properties
   spring.datasource.url=${DB_URL}
   spring.datasource.username=${DB_USERNAME}
   spring.datasource.password=${DB_PASSWORD}
   ```
4. Set `DB_URL` to `jdbc:postgresql://localhost:5432/money_tracker`, and set `DB_USERNAME` and `DB_PASSWORD` to your local database credentials in your shell or IDE. Never commit credentials.
5. From `money-tracker/money-tracker/` inside the cloned repository, run `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).
6. In `Personal-Money-Tracker/script.js`, change `API_URL` to `http://localhost:8080` for local testing.
7. From `Personal-Money-Tracker/`, run `python -m http.server 5500` and open `http://localhost:5500`.

These setup instructions are based on the source configuration and have not been execution-tested.

## Current limitations and roadmap

This is a portfolio prototype, not a production financial service. The current API does not implement authentication or per-user access control. Use synthetic data only. Before public deployment, rotate exposed credentials, remove secrets from repository history, restrict CORS, implement authentication and authorization, validate inputs on the server, safely render user-provided text, and use decimal monetary types. Additional improvements include transaction editing/deletion and automated API tests.

## Author

Bermisha S U — [GitHub](https://github.com/Bermishasu2006)
