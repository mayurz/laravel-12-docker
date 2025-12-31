# Laravel 12 – Dockerized Application

This is a **Laravel 12 application fully dockerized** using Docker Compose, designed for **local development and production parity**.

The setup follows modern best practices with separate containers for PHP, Nginx, MySQL, phpMyAdmin, Artisan, and NPM.

## Tech Stack

- Laravel 12
- PHP 8.4 (FPM)
- Nginx
- MySQL 8
- Docker & Docker Compose
- Node.js (via NPM container)

## Prerequisites

Ensure the following are installed on your system:

- Docker (v20+)
- Docker Compose (v2+)
- Git

---

## Local Development Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd <project-directory>
```

### 2. Create environment file

```bash
cp .env.example .env
```

### 3. Update database settings

```bash
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret
```

### 4. Build and start containers

```bash
docker compose build
docker compose up -d
```

### 5. Install PHP dependencies

```bash
docker compose exec app composer install
```

### 6. Generate application key

```bash
docker compose run --rm artisan key:generate
```

### 7. Run database migrations

```bash
docker compose run --rm artisan migrate
```

## Application Access

- Laravel App: http://localhost:8000
- phpMyAdmin: http://localhost:8080

## Running Artisan Commands
A dedicated artisan service is provided for all Laravel CLI operations.

```bash
docker compose run --rm artisan <command>
```

#### Examples

```bash
docker compose run --rm artisan migrate
docker compose run --rm artisan migrate:fresh --seed
docker compose run --rm artisan tinker
docker compose run --rm artisan optimize:clear
```

## Frontend (NPM)
Node tooling is isolated using a separate NPM container.
#### Install dependencies

```bash
docker compose run --rm npm install
```
#### Development mode

```bash
docker compose run --rm npm run dev
```

#### Production build

```bash
docker compose run --rm npm run build
```

## Environment & Security
- `.env` must never be committed to Git
- `.env` is mounted or injected at runtime in production
- Only `storage/` and `bootstrap/cache/` are writable
- `APP_DEBUG` must be `false` in production

## Production Notes
- No bind mounts in production
- Use Docker volumes for writable directories
- Run the following once during deployment:

```bash
composer install --no-dev --optimize-autoloader
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Environment values:
```bash
APP_ENV=production
APP_DEBUG=false
```