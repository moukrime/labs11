# LAB11 Backend APIs

This repository contains three e-commerce REST API implementations:

- [Express API](express-api/)
- [Spring Boot API](spring-api/)
- [Laravel API](laravel-api/)

Each project has its own README and Postman collection.

## Services

| Project | Base URL | Documentation |
| --- | --- | --- |
| Express | `http://localhost:3000` | `http://localhost:3000/api-docs` |
| Spring Boot | `http://localhost:8080` | `http://localhost:8080/swagger-ui.html` |
| Laravel | `http://localhost:8000` | `http://localhost:8000/api/documentation` |

## Docker

The root [`docker-compose.yml`](docker-compose.yml) defines MySQL and all three APIs.

```bash
docker compose up --build
```

To start one API with MySQL:

```bash
docker compose up --build mysql express-api
docker compose up --build mysql spring-api
docker compose up --build mysql laravel-api laravel-nginx
```

Laravel requires `APP_KEY` in the root `.env` file. The root [`.env.example`](.env.example) contains development defaults.

## Postman collections

Import the collection and its matching environment into Postman, then select the environment before sending requests.

| API | Collection | Environment |
| --- | --- | --- |
| Express | [LAB11 - Express API](postman/LAB11%20-%20Express%20API.postman_collection.json) | [Express local](postman/express-local.postman_environment.json) |
| Spring Boot | [LAB11 - Spring API](postman/LAB11%20-%20Spring%20API.postman_collection.json) | [Spring local](postman/spring-local.postman_environment.json) |
| Laravel | [LAB11 - Laravel API](postman/LAB11%20-%20Laravel%20API.postman_collection.json) | [Laravel local](postman/laravel-local.postman_environment.json) |

The environments define `baseUrl`, token variables, and resource ID variables. Run an authentication request first when using protected endpoints.

## Project documentation

- [Express API README](express-api/README.md)
- [Spring Boot API README](spring-api/README.md)
- [Laravel API README](laravel-api/README.md)

