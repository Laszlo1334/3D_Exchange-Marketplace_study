# 3D Marketplace

Backend of a marketplace for 3D visualisation orders. A customer creates an order, an executor takes it, and the money is held until the customer completes the order.

This is a learning project and it is not finished. See [Limitations](#limitations).

## Features

- Registration and login with BCrypt, JWT access tokens and rotating refresh tokens.
- Orders: create, take, complete and cancel; a public feed of open orders; paged lists.
- Internal wallet with escrow (hold, release, refund), using database transactions and optimistic locking.
- Wallet top-up is **simulated**: there is no payment system behind it.
- File upload to S3 storage (a local S3Mock), synchronous and asynchronous.

## Tech stack

Java 21, Spring Boot 4.1.1 (Web MVC, Data JPA, Validation, Security), PostgreSQL, Flyway, JJWT, AWS SDK for S3, springdoc-openapi, Maven, Docker Compose.

## Running locally

Requirements: JDK 21 or newer and Docker. Ports 5433, 9090 and 8080 must be free.

**1. Start the database and S3Mock**

```bash
docker compose up -d
```

**2. Set `JWT_SECRET`**

This is the key that signs the tokens: at least 32 random bytes, Base64 encoded. There is no default value, and the application does not start without it. Do not commit the key.

Windows (PowerShell):

```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
```

Linux or macOS:

```bash
export JWT_SECRET="$(openssl rand -base64 32)"
```

In IntelliJ IDEA, add `JWT_SECRET` under *Run > Edit Configurations > Environment variables*.

**3. Start the application** in the same terminal

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS: `sh mvnw spring-boot:run`

**4. Open Swagger UI** at http://localhost:8080/swagger-ui.html

Register, log in, and paste the `accessToken` into the *Authorize* window.

## Limitations

Not implemented:

- An executor cannot submit the result. Uploaded files are not linked to orders.
- Roles do not control access: every user is registered as `CUSTOMER`, and any user can also act as an executor.
- There is no list of the orders a user has taken.
- There are no real payments and no withdrawals.
- Nothing writes to the action log (`audit_log`).
- There are no tests of the business logic, and the locking has not been tested with concurrent requests.

Known issues:

- `GET /api/v1/orders/my` returns 400 unless both `status` and `minPrice` are given.
- Some errors, such as insufficient funds or a wrong order status, return 401 instead of the proper status code.
- Money amounts are not limited to two decimal places on input.
- Uploaded files are limited to 1 MB (the Spring default).

## Database schema

```mermaid
erDiagram
    USER ||--o| WALLET : "has (1:1)"
    USER ||--o{ ORDER : "creates (1:M)"
    USER ||--o{ ORDER : "executes (1:M)"
    USER ||--o{ TRANSACTION : "sends (1:M)"
    USER ||--o{ TRANSACTION : "receives (1:M)"
    USER ||--o{ REFRESH_TOKEN : "has (1:M)"
    ORDER ||--o{ TRANSACTION : "has (1:M)"

    USER {
        UUID id PK
        VARCHAR display_name
        VARCHAR email
        VARCHAR password
        VARCHAR role
        TIMESTAMP created_at
        TIMESTAMP updated_at
        TIMESTAMP deleted_at
        VARCHAR created_by
        VARCHAR updated_by
    }
    WALLET {
        UUID id PK
        UUID user_id FK
        DECIMAL balance
        INTEGER version
        TIMESTAMP created_at
        TIMESTAMP updated_at
        DECIMAL hold_balance
        VARCHAR created_by
        VARCHAR updated_by
    }
    ORDER {
        UUID id PK
        TEXT description
        DECIMAL price
        UUID customer_id FK
        UUID executor_id FK
        VARCHAR status
        TIMESTAMP deadline
        TIMESTAMP created_at
        TIMESTAMP updated_at
        TIMESTAMP finished_at
        INTEGER version
        VARCHAR result_file_url
        VARCHAR created_by
        VARCHAR updated_by
    }
    TRANSACTION {
        UUID id PK
        UUID order_id FK "nullable"
        UUID sender_id FK "nullable"
        UUID receiver_id FK "nullable"
        DECIMAL amount
        VARCHAR status
        VARCHAR payment_method
        TIMESTAMP created_at
        TIMESTAMP updated_at
        VARCHAR created_by
        VARCHAR updated_by
        VARCHAR type
    }
    REFRESH_TOKEN {
        UUID id PK
        VARCHAR token
        TIMESTAMP expired_at
        UUID user_id FK
    }
    AUDIT_LOG {
        UUID id PK
        VARCHAR action
        VARCHAR description
        VARCHAR user_email
        TIMESTAMP created_at
    }
```
