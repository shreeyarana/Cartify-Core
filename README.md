# 🛒 Cartify Core

A production-style e-commerce backend built using **Spring Boot** and **MongoDB (NoSQL)**, implementing **JWT-based authentication**, **role-based access control (RBAC)**, and **Swagger API documentation**.

This project demonstrates secure REST API design, stateless authentication, and scalable NoSQL backend architecture.

---

## 🚀 Features

- 🔐 JWT Authentication (Access + Refresh Tokens)
- 👥 Role-Based Authorization (Customer / Shopkeeper)
- 🛡 Spring Security Integration
- 📦 RESTful API Design
- 🍃 MongoDB (NoSQL Database)
- 📄 Swagger (OpenAPI) Documentation
- ⚙ Clean Layered Architecture (Controller → Service → Repository)
- 🧪 Proper HTTP Status Code Handling (200, 201, 403, etc.)

---

## 🏗 Tech Stack

- Java 17+
- Spring Boot
- Spring Security
- JWT (JSON Web Tokens)
- MongoDB (NoSQL)
- Spring Data MongoDB
- Maven
- Swagger / OpenAPI (springdoc)

---

## 🗄 Database Design (MongoDB)

This project uses **MongoDB**, a document-oriented NoSQL database.

### Why MongoDB?

- Flexible schema for evolving e-commerce models
- Easy product and order document embedding
- Horizontal scalability
- High performance for read-heavy operations

Example collections:

- `users`
- `products`
- `orders`

---

## 🔐 Authentication Flow

1. User registers via `/api/v1/auth/register`
2. User is stored in MongoDB
3. Server returns:
   - Access Token
   - Refresh Token
4. Client sends:
Authorization: Bearer <access_token>

5. Spring Security validates JWT
6. Role-based authorization applied per endpoint

---

## 👥 Role-Based Access Control

| Role | Access |
|------|--------|
| CUSTOMER | Customer APIs |
| SHOPKEEPER | Shopkeeper APIs |

Unauthorized role access correctly returns:

- `403 Forbidden` → Authenticated but not authorized
- `401 Unauthorized` → Invalid or missing token

---

## 📖 API Documentation

Swagger UI available at:

http://localhost:8090/swagger-ui/index.html


Use the 🔒 **Authorize** button to test secured endpoints.

---

## ▶️ Running the Project

### 1️⃣ Clone the repository

```bash
git clone https://github.com/shreeyarana/springboot-ecommerce-jwt.git
cd springboot-ecommerce-jwt
```
### 2️⃣ Start MongoDB
Make sure MongoDB is running locally:
```bash
mongod
```

Or using Docker:
```bash
docker run -d -p 27017:27017 --name mongodb mongo
```

### 3️⃣ Run the application
Using Maven:
```bash
mvn spring-boot:run
```
Server runs on:
http://localhost:8090

## 🧪 Example Endpoints

POST   /api/v1/auth/register

POST   /api/v1/auth/authenticate

GET    /api/v1/customer

GET    /api/v1/shopkeeper

## 📌 Future Improvements (Planned)
Advanced MongoDB aggregation pipelines

Analytics endpoints (sales, revenue, rankings)

Redis caching layer

Docker Compose setup

CI/CD pipeline (GitHub Actions)

ElasticSearch integration

PostgreSQL hybrid model (polyglot persistence)
