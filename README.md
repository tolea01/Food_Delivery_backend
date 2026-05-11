# Food Delivery Backend

A production-ready **NestJS + TypeScript** backend API for a Food Delivery domain, with modular architecture, PostgreSQL persistence through TypeORM, JWT authentication, Swagger API docs, and i18n validation support.

## Table of Contents
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Run Locally (without Docker)](#run-locally-without-docker)
- [Run with Docker (Development)](#run-with-docker-development)
- [Run with Docker (Production-like)](#run-with-docker-production-like)
- [API Documentation](#api-documentation)
- [Testing & Quality](#testing--quality)
- [CI/CD](#cicd)
- [Troubleshooting](#troubleshooting)

---

## Tech Stack
- **Framework:** NestJS 10
- **Language:** TypeScript 5
- **Database:** PostgreSQL
- **ORM:** TypeORM
- **Auth:** Passport + JWT
- **Validation:** class-validator + nestjs-i18n validation pipe
- **Docs:** @nestjs/swagger
- **Testing:** Jest (unit + e2e)
- **Containerization:** Docker + Docker Compose
- **CI/CD:** GitHub Actions

## Project Structure
```bash
src/
  app/
    modules/
      auth/
      user/
      order/
      customer/
      product/
      product-category/
      geo/
    config/
    database/
    docs/
  i18n/
```

## Prerequisites
- Node.js **20+**
- npm **10+**
- Docker **24+** and Docker Compose **v2+** (for containerized workflows)

## Environment Variables
Create a `.env` file in the project root.

```env
# App
PORT=3000
APP_DEFAULT_LANGUAGE=en

# Database
DB_TYPE=postgres
DB_HOST=postgres
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_NAME=food_delivery

# JWT
JWT_SECRET=change_me_with_a_long_random_secret
JWT_EXPIRE=1d
```

> Notes:
> - For local non-Docker run, you can set `DB_HOST=localhost`.
> - `DB_TYPE` should remain `postgres` for this setup.

## Run Locally (without Docker)
```bash
npm install
npm run build
npm run start:dev
```

Default API URL: `http://localhost:3000`

## Run with Docker (Development)
This mode mounts source code and supports hot reload.

```bash
docker compose --profile dev up --build
```

Services:
- `api-dev`: NestJS in watch mode on `http://localhost:3000`
- `postgres`: PostgreSQL on `localhost:5432`

To stop:
```bash
docker compose --profile dev down
```

## Run with Docker (Production-like)
This mode runs the app from the compiled `dist/` output in a minimal runtime image.

```bash
docker compose --profile prod up --build -d
```

Services:
- `api`: NestJS production container on `http://localhost:3000`
- `postgres`: PostgreSQL on `localhost:5432`

To stop:
```bash
docker compose --profile prod down
```

## API Documentation
Swagger is initialized during bootstrap.

After startup, open:
- `http://localhost:3000/docs`

## Testing & Quality
```bash
# lint
npm run lint

# unit tests
npm run test

# e2e tests
npm run test:e2e

# coverage
npm run test:cov
```

## CI/CD
A GitHub Actions workflow is included at:
- `.github/workflows/ci-cd.yml`

### CI (on push and pull_request to `main`)
- Installs dependencies (`npm ci`)
- Runs lint
- Runs tests
- Builds the application
- Builds Docker image for verification

### CD (on push to `main`)
- Builds and pushes Docker image to GitHub Container Registry (`ghcr.io`) using:
  - `GITHUB_TOKEN`
- Image name format:
  - `ghcr.io/<owner>/<repo>:latest`
  - `ghcr.io/<owner>/<repo>:<commit_sha>`

### Required Repository Settings
1. Ensure GitHub Actions is enabled.
2. Ensure package write permissions are allowed for `GITHUB_TOKEN` (already declared in workflow permissions).
3. (Optional) Protect `main` branch and require CI checks.

## Troubleshooting
- **Database connection fails in Docker:**
  - Ensure `DB_HOST=postgres` (service name from `docker-compose.yml`).
- **Port already in use:**
  - Change published ports in `docker-compose.yml`.
- **Container starts but app fails:**
  - Verify required env vars are present and valid.

---

If you want, I can also add:
- environment-specific `.env.example` files (`.env.dev`, `.env.prod`),
- a migration strategy for production (`synchronize: false` + migrations),
- automatic deployment to a VM/Kubernetes target in CD.
