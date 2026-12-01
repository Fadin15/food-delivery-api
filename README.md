# Food Delivery API

A containerized backend prototype for a food delivery platform, built with NestJS, TypeScript, PostgreSQL and TypeORM.

## Features

- User CRUD operations
- Restaurant CRUD operations
- Restaurant-specific menu creation, retrieval and deletion
- Restaurant and address relationships
- PostgreSQL persistence and Docker Compose development environment

## Technology stack

NestJS 10 · TypeScript · TypeORM · PostgreSQL · Docker · pgAdmin · Jest

## Architecture

The application uses NestJS modules, controllers, services, DTOs and TypeORM entities.

```text
src/
  user/
  restaurants/
  menu/
  address/
  app.module.ts
```

## Getting started

Prerequisites: Docker with Compose, or Node.js and PostgreSQL for local development.

```bash
git clone https://github.com/Fadin15/food-delivery-api.git
cd food-delivery-api
cp .env.example .env
```

On PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed.

Set unique PostgreSQL and pgAdmin passwords in your local .env file before starting:

```bash
docker compose up --build -d
docker compose ps
```

The Compose configuration maps the API to port 8080 and pgAdmin to localhost port 80. PostgreSQL is exposed only on localhost port 5432. In pgAdmin, use the configured database credentials and the host postgres.

For local development outside Docker, configure DB_HOST and the database credentials in .env, then run:

```bash
npm ci
npm run start:dev
```

## Build and tests

```bash
npm ci
npm run build
npm test
```

Test files are present; coverage and successful execution have not been verified.

## Security and limitations

- Never commit .env or real credentials.
- Rotate credentials previously exposed in Git history. Updating current files does not erase historical secrets.
- TypeORM schema synchronization is enabled only in development; use migrations before production deployment.
- This is a prototype: standalone address CRUD is incomplete, menu deletion needs stronger ownership validation, and ordering, cart, payments, delivery tracking and authentication are not implemented.
- Do not deploy publicly without authentication, authorization, validation and further security testing.

## Author

[Fadin](https://github.com/Fadin15)
