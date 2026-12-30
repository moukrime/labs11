# Laravel API

REST API built with Laravel, Sanctum, MySQL, and L5-Swagger. It provides token authentication, roles and abilities, products, categories, customers, and orders.

## Features

- Sanctum bearer-token authentication
- Registration, login, profile, and logout
- `USER` and `ADMIN` roles
- Product and category policies
- Customer and order management
- Product filtering, pagination, and stock validation
- OpenAPI documentation with L5-Swagger

## Requirements

- PHP 8.3 or later
- Composer 2
- Node.js and npm for frontend assets
- MySQL 8

## Configuration

Create the Laravel environment file from the project environment template and configure the database values:

```bash
cp .env.example .env
```

Relevant database settings are:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce
DB_USERNAME=root
DB_PASSWORD=
```

For Docker, configure `APP_KEY` and the Laravel database password in the root `.env` file.

## Docker

From the repository root:

```bash
docker compose up --build mysql laravel-api laravel-nginx
```

The API is available at `http://localhost:8000`.

## Documentation endpoints

- Swagger UI: `http://localhost:8000/api/documentation`
- OpenAPI specification: `http://localhost:8000/docs`

## Main endpoints

| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET | `/api/auth/me` | Authenticated |
| POST | `/api/auth/logout` | Authenticated |
| GET | `/api/products`, `/api/products/{id}` | Public |
| POST | `/api/products` | Token with `product:create` |
| PUT, PATCH, DELETE | `/api/products/{id}` | `ADMIN` |
| GET | `/api/categories`, `/api/categories/{id}` | Public |
| POST | `/api/categories` | Authenticated |
| PUT, PATCH, DELETE | `/api/categories/{id}` | `ADMIN` |
| GET, POST | `/api/customers` | Authenticated |
| GET, PUT, PATCH, DELETE | `/api/customers/{id}` | Authenticated; changes restricted |
| GET | `/api/orders`, `/api/orders/{id}` | Token with `order:view` |
| POST | `/api/orders` | Token with `order:create` |

## Postman

- Collection: [LAB11 - Laravel API](../postman/LAB11%20-%20Laravel%20API.postman_collection.json)
- Environment: [Laravel local](../postman/laravel-local.postman_environment.json)
- Default `baseUrl`: `http://localhost:8000`

The collection includes documentation, Sanctum authentication, products, categories, customers, and orders requests.

