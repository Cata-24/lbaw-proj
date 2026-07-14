# Setup & Execution Instructions

This guide provides step-by-step instructions on how to configure, run, build, and test the **FreshTech** e-commerce application locally or in a production Docker container.

---

## Prerequisites

Ensure you have the following installed on your machine:
* **Operating System:** Linux, macOS, or Windows (via WSL2 recommended).
* **PHP:** Version 8.3 or higher.
* **Composer:** Version 2.2 or higher.
* **Node.js & npm:** For compiling frontend assets via Vite.
* **Docker & Docker Compose:** For running the local PostgreSQL database and production containers.

---

## Project Structure

Key directories and source code locations:
* [app/Http/Controllers/](app/Http/Controllers) — Request handlers (e.g. [CheckoutController.php](app/Http/Controllers/CheckoutController.php) for transactions, [ProductController.php](app/Http/Controllers/ProductController.php) for catalog management).
* [app/Models/](app/Models) — Database Eloquent mappings (e.g. `Product`, `Order`, `Buyer`, `User`).
* [app/Policies/](app/Policies) — User authorization policies (e.g. [OrderPolicy.php](app/Policies/OrderPolicy.php), [ReviewPolicy.php](app/Policies/ReviewPolicy.php)).
* [database/](database) — Contains the raw schema ([database.sql](database/database.sql)) and the mock seeding scripts ([populate.sql](database/populate.sql)).
* [resources/views/](resources/views) — Blade templates for user, catalog, and dashboard pages.
* [routes/web.php](routes/web.php) — Core web endpoints and authentication routing.
* [tests/](tests) — Feature and unit test suites.

---

## Local Development Setup

Follow these steps to run the application in your local environment:

### 1. Configure the Environment
Create your local environment file `.env` in the root directory. You can copy the template `.env.example`:
```bash
cp .env.example .env
```
Or create a `.env` file manually and populate it with the following template:

```ini
APP_NAME=FreshTech
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_SCHEMA=public
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_STORE=file
SESSION_DRIVER=file
SESSION_LIFETIME=120
QUEUE_CONNECTION=sync

MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=TLS
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

BROADCAST_CONNECTION=pusher
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1
PUSHER_PORT=443
PUSHER_SCHEME=https

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

Then, generate the application encryption key:
```bash
php artisan key:generate
```

### 2. Install Dependencies
Install PHP libraries and Node packages:
```bash
composer install
npm install
```

### 3. Spin up PostgreSQL & pgAdmin
Start the database services in the background using Docker Compose:
```bash
docker compose up -d
```
* **PostgreSQL** is exposed on port `5432` (Username: `postgres`, Password: `password`).
* **pgAdmin4** is available at `http://localhost:4321` (Email: `lbaw@example.org`, Password: `password`). Add a new server connection inside pgAdmin pointing to host `postgres` to view your tables.

### 4. Setup and Seed the Database
Run the seeder to construct the schema and populate mock products, reviews, and admin roles. This reads `database/database.sql` and `database/populate.sql` automatically:
```bash
php artisan db:seed
```
* **Default Admin Account:** `admin@example.com` (Password: `1234`)
* **Default Buyer Account:** `buyer@example.com` (Password: `1234`)

### 5. Running the Application
The project includes a convenient composer script to run the local server, frontend Vite build watcher, and queue listener concurrently:
```bash
composer run dev
```
Alternatively, you can run them in separate terminal tabs:
```bash
# Start Laravel built-in web server (runs on http://localhost:8000)
php artisan serve

# Start Vite asset compilation watcher (recompiles JS/CSS on edits)
npm run dev

# Listen to asynchronous notification/email queues
php artisan queue:listen
```

---

## Production Deployment via Docker

To build and test the production-ready Docker container locally:

### 1. Compile Assets for Production
Compile and minify CSS/JS files:
```bash
npm run build
```

### 2. Configure Production Variables
Configure the `.env.production` file. This file will be copied inside the container to connect to your production PostgreSQL database.

### 3. Build the Docker Image
```bash
docker build -t freshtech .
```

### 4. Run the Container
Launch the container mapping port `8000` on your machine to port `80` (HTTP) inside Nginx:
```bash
docker run -d --name freshtech-app -p 8000:80 --env-file .env.production freshtech
```
Access the application at `http://localhost:8000`.

### Container Boot Lifecycle
When the container starts:
1. The entrypoint script [docker_run.sh](docker_run.sh) executes.
2. It optimizes Laravel performance by caching config (`php artisan config:cache`), routes (`php artisan route:cache`), and views (`php artisan view:cache`).
3. It spins up PHP-FPM in the background and Nginx in the foreground to route incoming traffic.

---

## Running Automated Tests

Laravel's built-in testing suite runs against an isolated testing database schema defined in your `.env.testing` configuration file:

1. Make sure your local PostgreSQL container is running (`docker compose up -d`).
2. Run the test command:
```bash
php artisan test
```
*(Or use `composer run test` which clears configuration cache automatically prior to running tests)*.
