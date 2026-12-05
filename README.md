# Springmongodbapi

A small Spring Boot REST API backed by MongoDB. It handles simple user sign-up and login, and stores a list of products per user (identified by email).

## Features
- Register a user, log in, fetch user details
- Create a per-user product list, append products, read it back, update a product by id

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/user` | Register a user (rejects an existing email) |
| POST | `/login` | Check email and password |
| POST | `/getdetails` | Get user details by email (body: `{email, password}`) |
| POST | `/addproduct` | Create a product record for an email |
| PUT | `/addnewproduct` | Append products to an email's list (creates it if missing) |
| GET | `/productdetails/{email}` | Get an email's product list |
| PUT | `/updateproduct` | Replace a product (matched by `Productid`) for an email |

Responses for the write endpoints are plain strings (for example `success`, `created`, `User Already exist`).

## Tech stack

| Area | Technology |
|------|------------|
| Language | Java 17 |
| Framework | Spring Boot 2.7.4 (Web, Data MongoDB, DevTools) |
| Database | MongoDB (collections `user` and `products`, database `User`) |
| Build | Maven (wrapper included) |
| Other | Lombok, SonarQube scan via GitHub Actions |

## Project structure
```
src/main/java/com/productapi/Springmongodbapi/
  Controller/   UserController, ProductController
  Service/      UserService, ProductService
  Repository/   UserRepository, ProductRepository
  Models/       User, login, Userproducts, Item, UpdateProduct
src/main/resources/application.yml   MongoDB connection settings
.github/workflows/build.yml          SonarQube scan on push to master
```

## Setup and run
Requires JDK 17 and a reachable MongoDB instance.

1. Point `spring.data.mongodb.uri` (and `spring.data.mongodb.database`) in `src/main/resources/application.yml` at your own MongoDB. Spring Boot also accepts the `SPRING_DATA_MONGODB_URI` environment variable, which overrides the file.
2. Run:
   ```
   ./mvnw spring-boot:run
   ```
   The API listens on `http://localhost:8080`.
3. Tests: `./mvnw test` (only the default context-load test exists, and it needs a MongoDB connection).

## Configuration
- `spring.data.mongodb.uri` / `SPRING_DATA_MONGODB_URI`: MongoDB connection string
- `spring.data.mongodb.database`: database name
- CI secrets: `SONAR_TOKEN`, `SONAR_HOST_URL`

## Known limitations
- `application.yml` currently contains a hardcoded MongoDB Atlas connection string with credentials. Those credentials should be rotated and the file changed to read from an environment variable.
- Passwords are stored and compared in plain text; there is no authentication, session or token handling.
- No input validation; CORS is open to all origins (`@CrossOrigin`).
- The CI workflow only runs a SonarQube scan; it does not build or run tests.
- Spring Boot 2.7.x is end-of-life; dependencies should be upgraded.
