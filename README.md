# FreshTech — E-Commerce Platform for Tech Products

**FreshTech** is a full-featured e-commerce web application designed for selling tech hardware, gadgets, smart electronics, and household appliances. Built with **Laravel 12** and **PostgreSQL**, the platform features real-time notifications with Pusher, secure authentication via Google OAuth (Socialite), an interactive product catalog with search/filters, a checkout flow with concurrency-safe stock updates, order history tracking, and a comprehensive review/reporting moderation system.

The project utilizes a Model-View-Controller (MVC) architectural pattern, enforces strict role-based access control (RBAC) via Laravel Policies, and encapsulates complex operations (such as checkout payments and stock management) inside database transaction blocks to ensure data integrity.

> **Academic Context:** This project was developed in an academic environment at the Faculty of Engineering of the University of Porto (FEUP) for the **Web Databases and Applications** (*Bases de Dados e Aplicações Web* - LBAW) course. Developed in a team of 4 students. Portfolio author: Catarina Bastos.

---

## Tech Stack

* **Backend Framework:** Laravel 12 (PHP 8.3+)
* **Database Management System:** PostgreSQL 16
* **Frontend Assets & Styling:** Bootstrap 5.3 + Vite Asset Bundler
* **Real-time Synchronization:** Pusher Channels + Laravel Echo (JS client-side logs/likes/events)
* **Auth & Integrations:** Google OAuth 2.0 (via Laravel Socialite), Mailtrap SMTP (password recovery)
* **Containerization:** Docker & Docker Compose (local dev and multi-platform production builds)

---

## My Contributions & Key Features Developed

I contributed to the project during the initial requirements analysis, database schema design, and core backend features across product/stock administration, order status management, and product review systems:

* **Mockups & Architecture Specifications:** Co-authored the initial user stories, domain entities, database relations, and business rules. Served as the primary Editor for the Architecture and Prototype Specification (*eap.md*) and contributor to the Database Schema (*ebd.md*) and Requirements Specification (*home.md*) on the project Wiki.
* **Product Reviews & Rating Management (Module 03):** Implemented the end-to-end product review lifecycle:
  * [ReviewPolicy](app/Policies/ReviewPolicy.php) — Secures review creation, editing, and deletion. Ensures only buyers with verified delivered purchases can review products.
  * **Product Reviews & Edition** — Developed backend query handlers and Blade views for displaying customer ratings and reviews (US05), writing new reviews (US13), and updating existing reviews (US16).
  * **Database Validation Triggers** — Configured PostgreSQL PL/pgSQL triggers (`review_only_delivered()`, `review_product()`, `assure_timestamp()`) to enforce business rules directly at the database layer.
* **Catalog, Stock & Category Administration (Module 02):** Built administrative management tools:
  * [Product & Stock Management](resources/views/pages/products/manage.blade.php) — Created administrative forms and controller endpoints allowing administrators to add new tech products, update product details, pricing, and images (US22), as well as manage stock inventory levels (US23).
  * [Category Management](resources/views/pages/categories/manage.blade.php) — Implemented management workflows allowing administrators to create, edit, and organize product categories (US24).
* **Order Status Management (Module 05):** Developed administrative order management:
  * [OrderPolicy](app/Policies/OrderPolicy.php) — Restricts order cancellations and invoice views to the owning buyer, while enabling administrators to track and manage order fulfillment statuses (US26).
  * [Order Status Tracking](resources/views/pages/orders/manage.blade.php) — Designed the administrative workflow to transition orders through their lifecycle (`cancelled`, `in distribution`, `delivered`), triggering automated notification alerts upon status updates.

---

## System Architecture

The application combines a Laravel MVC architecture with a real-time notification engine. Below is a conceptual view of how clients interact with the server and database:

```text
                        +----------------------------+
                        |     Client (Web Browser)   |
                        +----------------------------+
                          |   ^                    |
             HTTP Request |   | Real-time Updates  | REST API / Form Actions
             (Blade HTML) v   | (Pusher/Echo WS)   v (JSON Response)
                  +---------------+           +-------------------+
                  | Laravel Router|           |  API Controllers  |
                  +---------------+           +-------------------+
                          |                             |
                          v                             v
                  +---------------------------+  +--------------+
                  |  Controllers & Middleware |->| Auth Policies| (OrderPolicy,
                  +---------------------------+  +--------------+  ReviewPolicy)
                          |
                          v (Eloquent ORM)
                  +---------------------------+
                  |      Eloquent Models      | (Product, Order, User, etc.)
                  +---------------------------+
                          |
             +------------+------------+
             |                         |
             v                         v
     +---------------+         +---------------+
     |  Database     |         | External APIs |
     | (PostgreSQL)  |         | - Pusher      |
     +---------------+         | - Mailtrap    |
                               | - Google Auth |
                               +---------------+
```

---

## Authors

* **Catarina Bastos** (up202307631) — Portfolio Author
* **João Júnior** — Co-developer
* **Tiago Cunha** — Co-developer
* **Vasco Gonçalves** — Co-developer

---

## Getting Started

To learn how to configure your local environment variables, seed the PostgreSQL database, compile assets, and launch concurrent dev servers or Docker containers:
* **[View Setup & Deployment Instructions](INSTRUCTIONS.md)**
