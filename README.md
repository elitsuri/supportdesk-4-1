# supportdesk-4

> SupportDesk 4: Customer support with ticketing, live chat, and knowledge base

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Spring Boot, Java, PostgreSQL, Docker

## 🏗️ Architecture
Three-tier architecture: Spring Boot, Java backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/supportdesk-4
cd supportdesk-4

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
