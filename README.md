<div>
  <img alt="Project Status" src="https://img.shields.io/badge/Project%20Status-Completed%20/%20Stable-success">
</div>
<div align="center">
  <img alt="Go logo" src="public/logo.png" width="35%">
</div>

<h3 align="center">
  Production-Level Go HTTP API.
  <br/>
  Clean Architecture, SQLC, PostgreSQL — A Reference Implementation for Building Real-World Services.
</h3>

<p align="center">
    <a href="#features"> Features </a>·
    <a href="#architecture"> Architecture </a>·
    <a href="#applications"> Applications </a>·
    <a href="#quick-start"> Quick Start </a>·
    <a href="#development"> Development </a>
</p>

&nbsp;

A production-style ecommerce API built with Go's `net/http` ecosystem. This project serves as a learning reference for building maintainable, testable, and scalable HTTP services using industry-standard patterns — Clean Architecture (Ports & Adapters), code generation with SQLC, database migrations with Goose, and the lightweight Chi router.

The API exposes endpoints for listing products and placing orders, with a strong focus on separation of concerns, dependency injection, transactional integrity, and developer experience.

## Features

The project demonstrates a complete set of patterns and practices for building production Go HTTP services.

- **Architecture**: Clean Architecture with feature-based packaging and dependency inversion
- **Database**: Type-safe SQL with code generation, migrations, and transactional integrity
- **HTTP Layer**: Middleware pipeline, structured logging, strict JSON parsing
- **Developer Experience**: Hot-reload capable, Docker-based PostgreSQL, SQLC generation

| Architecture                                                                | Database                                                              | HTTP Layer                                                                     | Developer Experience                                         |
| :-------------------------------------------------------------------------- | :-------------------------------------------------------------------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------- |
| [Ports & Adapters](internal/adapters/)                                      | [SQLC](sqlc.yaml)                                                     | [Chi router](cmd/api.go)                                                       | [Docker Compose](docker-compose.yaml)                        |
| [Dependency inversion](internal/products/service.go)                        | [Goose migrations](internal/adapters/postgresql/migrations/)          | [Middleware pipeline](cmd/api.go)                                               | [Environment config](.env)                                   |
| [Feature-based packaging](internal/orders/)                                 | [Type-safe queries](internal/adapters/postgresql/sqlc/queries.sql)    | [JSON helpers](internal/json/)                                                 | [SQLC generation](sqlc.yaml)                                 |
| [Composition root](cmd/api.go)                                              | [Transactions](internal/orders/service.go)                            | [Structured logging](cmd/main.go)                                               |                                                              |
| [Service interfaces](internal/orders/types.go)                              | [Referential integrity](internal/adapters/postgresql/migrations/)     | [Request timeout](cmd/api.go)                                                   |                                                              |

## Architecture

The project is organized into a Clean Architecture layout with clear separation between layers.

```
cmd/                    # Composition root — wiring, bootstrap, server startup
internal/
  adapters/             # Infrastructure layer (PostgreSQL adapter)
  orders/               # Orders domain — handler, service, types
  products/             # Products domain — handler, service
  env/                  # Cross-cutting config helper
  json/                 # Cross-cutting HTTP JSON helpers
```

- **Handler layer**: parses HTTP requests, calls service, writes HTTP responses
- **Service layer**: business logic, validation, transactions — depends on interfaces
- **Adapter layer**: SQLC-generated repository code — concrete implementation of data access
- **Cross-cutting**: shared utilities for JSON encoding and environment config

### Applications

Runnable entry points and internal packages. Each directory is a focused component with a single responsibility, available in the [`cmd`](cmd) and [`internal`](internal) directories.

- [`cmd/api.go`](cmd/api.go): HTTP server setup — Chi router, middleware stack, dependency wiring
- [`cmd/main.go`](cmd/main.go): Bootstrap — config loading, database connection, logger initialization
- [`internal/products`](internal/products): Products domain — list products
- [`internal/orders`](internal/orders): Orders domain — place orders with transactional stock management
- [`internal/adapters/postgresql`](internal/adapters/postgresql): Database adapter — migrations and SQLC-generated repository
- [`internal/env`](internal/env): Environment variable helper with fallback
- [`internal/json`](internal/json): JSON read/write helpers for HTTP handlers

## Quick Start

### Prerequisites

- [Go 1.25+](https://go.dev/dl/)
- [Docker](https://docs.docker.com/get-docker/)
- [SQLC](https://docs.sqlc.dev/en/latest/overview/install.html)
- [Goose](https://github.com/pressly/goose)

### 1. Start PostgreSQL

```bash
docker compose up -d
```

### 2. Run migrations

```bash
goose up
```

### 3. Start the server

```bash
go run cmd/*.go
```

### 4. Use the API

```bash
# Health check
curl http://localhost:8080/health

# List products
curl http://localhost:8080/products

# Place an order
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": 1,
    "items": [
      {"productId": 1, "quantity": 2}
    ]
  }'
```

## Development

### Adding a new table

1. Create a new migration:

```bash
goose -s create create_products sql
```

2. Run migrations:

```bash
goose up
```

3. Update `internal/adapters/postgresql/sqlc/queries.sql` with your SQL queries

4. Generate the SQLC code:

```bash
sqlc generate
```

5. Create your domain package under `internal/` with service + handler

### Project conventions

- **Integer cents** for monetary values — avoids floating-point precision issues
- **`pgx/v5`** as the PostgreSQL driver — pure Go, direct connection support
- **`*pgx.Conn`** (single connection) for simplicity — swap to pool for production
- **`repo.Querier`** interface for service dependencies — enables unit testing with mocks
- **`repo.Queries`** directly for services needing transactions — `WithTx()` is not on the interface
- **`DisallowUnknownFields`** on JSON decoder — catches typos in request payloads
- **`TIMESTAMPTZ`** for all timestamps — stores absolute time with timezone info

---

## Contributing

> This project is a learning reference. Issues, suggestions, and improvements are welcome.
