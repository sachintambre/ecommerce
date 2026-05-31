# Spring Boot Microservices E-Commerce Backend

A production-style e-commerce backend built with a microservices architecture using Spring Boot, Docker, and JWT authentication. Designed with independent service boundaries, RESTful communication, and one-command local setup.

---

## Architecture Overview

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  Auth        │     │  Inventory       │     │  Orders           │
│  Service     │────▶│  Service         │────▶│  Service          │
│  (JWT)       │     │  (Spring JPA)    │     │  (Spring JPA)     │
└─────────────┘     └─────────────────┘     └──────────────────┘
       │                    │                        │
       └────────────────────┴────────────────────────┘
                            │
                    ┌───────────────┐
                    │  MySQL / PG   │
                    │  (per service)│
                    └───────────────┘
```

Each service owns its own database schema — no shared tables across service boundaries.

---

## Services

| Service | Port | Responsibility |
|---|---|---|
| `auth-service` | 8081 | User registration, login, JWT issuance & validation |
| `inventory-service` | 8082 | Product catalogue, stock management |
| `orders-service` | 8083 | Order creation, status tracking, stock reservation |

---

## Tech Stack

- **Java 17** + **Spring Boot 3**
- **Spring Data JPA** + **Hibernate** — ORM and query management
- **Spring Security** + **JWT** — stateless authentication across all services
- **MySQL** — per-service relational databases
- **Docker** + **Docker Compose** — containerization and local orchestration
- **Postman** — API testing collection included

---

## Getting Started

### Prerequisites
- Docker & Docker Compose installed
- Java 17+ (for local dev without Docker)

### Run everything with one command

```bash
git clone https://github.com/sachintambre/ecommerce-microservices.git
cd ecommerce-microservices
docker-compose up --build
```

All three services + databases start automatically. No manual DB setup required.

### Services will be available at:
- Auth: `http://localhost:8081`
- Inventory: `http://localhost:8082`
- Orders: `http://localhost:8083`

---

## API Reference

### Auth Service

```
POST /auth/register     — Register a new user
POST /auth/login        — Returns a signed JWT token
```

### Inventory Service _(requires Bearer token)_

```
GET    /products           — List all products
GET    /products/{id}      — Get product by ID
POST   /products           — Create product
PUT    /products/{id}      — Update stock or details
DELETE /products/{id}      — Remove product
```

### Orders Service _(requires Bearer token)_

```
POST   /orders             — Place a new order (reserves stock atomically)
GET    /orders/{id}        — Get order status
GET    /orders/user/{id}   — Get all orders for a user
```

---

## Key Design Decisions

**Distributed transaction pattern** — When an order is placed, the Orders service calls Inventory to reserve stock. If the reservation fails, the order is rolled back. This ensures data consistency across service boundaries without a shared database.

**JWT stateless auth** — The Auth service issues tokens; all other services validate them locally using the shared secret. No inter-service auth calls on every request.

**Docker Compose networking** — Services communicate over an internal Docker bridge network. Only necessary ports are exposed to the host.

---

## Project Structure

```
ecommerce-microservices/
├── auth-service/
│   ├── src/main/java/...
│   └── Dockerfile
├── inventory-service/
│   ├── src/main/java/...
│   └── Dockerfile
├── orders-service/
│   ├── src/main/java/...
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## Performance Notes

- Connection pooling configured via HikariCP (Spring Boot default) — tuned pool size per service load profile
- JPA lazy loading enabled on collection associations to avoid N+1 query issues
- Composite indexes on `orders.user_id` and `inventory.product_sku` for common query patterns

---

## Author

**Sachin Tambre** — [LinkedIn](https://linkedin.com/in/sachintambre-309732217) · [Email](mailto:sachinvtambre@gmail.com)
