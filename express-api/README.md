# Express API

REST API built with Node.js and Express. It provides JWT authentication, products, categories, OpenAPI documentation, and MySQL persistence.

## Features

- JWT access and refresh tokens
- Product and category management
- Public read endpoints
- Authenticated create endpoints
- Admin-protected update and delete endpoints
- Swagger UI and OpenAPI JSON documentation

## Local configuration

Required local services:

- Node.js
- MySQL

The database schema and seed data are in [`database/schema.sql`](database/schema.sql) and [`database/seed.sql`](database/seed.sql).

The API uses the following environment variables:

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port, default `3000` |
| `DB_HOST` | MySQL host |
| `DB_PORT` | MySQL port |
| `DB_USER` | MySQL user |
| `DB_PASSWORD` | MySQL password |
| `DB_NAME` | Database name |
| `JWT_SECRET` | Access-token secret |
| `JWT_REFRESH_SECRET` | Refresh-token secret |

## Docker

From the repository root:

```bash
docker compose up --build mysql express-api
```

The service is available at `http://localhost:3000`.

## Documentation endpoints

- Swagger UI: `http://localhost:3000/api-docs`
- OpenAPI JSON: `http://localhost:3000/api-docs.json`
- Health check: `http://localhost:3000/health`

## Main endpoints

| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| POST | `/api/auth/refresh` | Public with refresh token |
| GET, DELETE | `/api/auth/me` | Authenticated |
| GET | `/api/products`, `/api/products/:id` | Public |
| POST | `/api/products`, `/api/products/with-category` | Authenticated |
| PUT, PATCH, DELETE | `/api/products/:id` | Admin |
| GET | `/api/categories`, `/api/categories/:id` | Public |
| POST | `/api/categories` | Authenticated |
| PUT, PATCH, DELETE | `/api/categories/:id` | Admin |

## Postman

- Collection: [LAB11 - Express API](../postman/LAB11%20-%20Express%20API.postman_collection.json)
- Environment: [Express local](../postman/express-local.postman_environment.json)
- Default `baseUrl`: `http://localhost:3000`

The collection includes documentation, health, authentication, products, and categories requests.

