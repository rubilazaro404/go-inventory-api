# go-inventory-api
**RESTful API for inventory management built with Go, PostgreSQL and Docker.**

GoInventory API is a backend project designed to manage products, control stock movements and monitor inventory levels through a RESTful API.

The project focuses on backend development best practices, clean architecture, database management, automated testing and continuous integration.

> 🚧 **Project status:** In development.

## 🎯 Project Objectives

- Build a RESTful API using Go.
- Implement a layered architecture.
- Manage relational data using PostgreSQL.
- Apply authentication and authorization.
- Implement automated tests.
- Containerize the application using Docker.
- Configure a CI/CD workflow with GitHub Actions.

## 🛠️ Tech Stack

| Technology        | Purpose                      |
| ----------------- | ---------------------------- |
| Go                | Backend programming language |
| Chi               | HTTP routing                 |
| PostgreSQL        | Relational database          |
| pgx               | PostgreSQL driver            |
| JWT               | Authentication               |
| Docker            | Application containerization |
| Docker Compose    | Development environment      |
| Go Testing        | Automated tests              |
| GitHub Actions    | Continuous Integration       |
| Swagger / OpenAPI | API documentation            |

## ✨ Planned Features

- User registration and authentication.
- Product management (CRUD).
- Inventory entry and exit management.
- Stock availability validation.
- Low-stock notifications through API responses.
- Inventory movement history.
- Product search and filtering.

## 🏗️ Architecture

The application will follow a layered architecture to separate responsibilities:

- **Handler:** processes HTTP requests and responses.
- **Service:** implements business rules.
- **Repository:** handles database operations.
- **Model:** defines application entities.

```text
Client
  |
  v
HTTP Router (Chi)
  |
  v
Handler
  |
  v
Service
  |
  v
Repository
  |
  v
PostgreSQL
```

## 📁 Project Structure

The project will follow this organization:

```text
go-inventory-api/
├── cmd/
│   └── api/
├── internal/
│   ├── config/
│   ├── handler/
│   ├── service/
│   ├── repository/
│   ├── model/
│   ├── middleware/
│   └── database/
├── migrations/
├── docs/
├── tests/
├── .github/
│   └── workflows/
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
├── go.mod
├── go.sum
└── README.md
```

## ⚙️ Requirements

The following tools will be required to run the application:

- Go
- Docker Desktop
- Docker Compose
- Git
- Postman (for API testing)

## 🚀 Getting Started

Installation and execution instructions will be added once the initial application version is implemented.

## 🧪 Testing

The project will include:

- Unit tests for business logic.
- Integration tests for database operations.
- HTTP endpoint tests.

Tests will be executed using Go's built-in testing package.

## 🔄 Continuous Integration

GitHub Actions will be configured to automatically:

- Check code formatting.
- Run automated tests.
- Verify the application build.

## 📌 Development Roadmap

- [ ] Initialize Go module.
- [ ] Configure PostgreSQL with Docker Compose.
- [ ] Implement database connection.
- [ ] Develop product CRUD endpoints.
- [ ] Implement inventory movements.
- [ ] Add authentication and authorization.
- [ ] Implement automated tests.
- [ ] Document API endpoints.
- [ ] Configure GitHub Actions.
- [ ] Prepare final documentation.

## 👩‍💻 Author

**Valeria Rubí Lázaro Cortez**

Software Development Student | TECSUP – Peru

GitHub: [@rubilazaro404](https://github.com/rubilazaro404)

## 📄 License

This project is licensed under the MIT License.
