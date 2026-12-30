# Spring Boot API

REST API built with Spring Boot 3, Spring Security, Spring Data JPA, JWT, and MySQL. It provides authentication, products, categories, and orders.

## Features

- JWT authentication and refresh tokens
- User roles including `USER`, `MANAGER`, and `ADMIN`
- Product and category management
- Order management
- OpenAPI and Swagger UI documentation
- MySQL persistence

## Requirements

- Java 21
- Maven or the included Maven wrapper
- MySQL

## Configuration

The main configuration is in [`src/main/resources/application.properties`](src/main/resources/application.properties). Important environment variables include:

| Variable | Purpose |
| --- | --- |
| `SPRING_DATASOURCE_URL` | MySQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | MySQL username |
| `SPRING_DATASOURCE_PASSWORD` | MySQL password |
| `SPRING_JPA_DDL_AUTO` | JPA schema mode |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRATION_MS` | JWT expiration time |
| `APP_ADMIN_USERNAME` | Seeded admin username |
| `APP_ADMIN_PASSWORD` | Seeded admin password |

## Docker

From the repository root:

```bash
docker compose up --build mysql spring-api
```

The service is available at `http://localhost:8080`.

## Documentation endpoints

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

## Main endpoints

| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Public; role `USER` is assigned |
| POST | `/api/auth/login` | Public |
| POST | `/api/auth/refresh` | Authenticated with a valid token |
| GET | `/api/products`, `/api/products/search`, `/api/products/{id}` | Authenticated |
| POST | `/api/products` | `MANAGER` or `ADMIN` |
| PUT, DELETE | `/api/products/{id}` | `ADMIN` |
| GET | `/api/categories`, `/api/categories/{id}` | Authenticated |
| POST, PUT, DELETE | `/api/categories...` | `ADMIN` |
| GET, POST, DELETE | `/api/orders...` | Authenticated |

## Postman

- Collection: [LAB11 - Spring API](../postman/LAB11%20-%20Spring%20API.postman_collection.json)
- Environment: [Spring local](../postman/spring-local.postman_environment.json)
- Default `baseUrl`: `http://localhost:8080`

The collection includes OpenAPI documentation, authentication, products, and categories requests.

