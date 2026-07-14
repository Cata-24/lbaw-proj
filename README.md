# FreshTech — E-Commerce Platform for Tech Products

**FreshTech** is a full-featured e-commerce web application designed for selling tech hardware, gadgets, smart electronics, and household appliances. Built with **Laravel 12** and **PostgreSQL**, the platform features real-time notifications with Pusher, secure authentication via Google OAuth (Socialite), an interactive product catalog with search/filters, a checkout flow with concurrency-safe stock updates, order history tracking, and a comprehensive review/reporting moderation system.

The project utilizes a Model-View-Controller (MVC) architectural pattern, enforces strict role-based access control (RBAC) via Laravel Policies, and encapsulates complex operations (such as checkout payments and stock management) inside database transaction blocks to ensure data integrity.

> **Academic Context:** This project was developed in an academic environment at the Faculty of Engineering of the University of Porto (FEUP) for the **Web Databases and Applications** (*Bases de Dados e Aplicações Web* - LBAW) course. Developed in a team of 4 students. Portfolio author: Vasco Gonçalves.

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

I contributed to the project during the initial requirements analysis, database design, and key backend security/business logic systems:

* **Mockups & Requirements Engineering:** Co-designed the initial user interface mockups, drafted the user stories, and mapped the database relations and business rules during the design phase.
* **Role-Based Access Control (Policies):** Designed and implemented granular security policies using Laravel Policies to authorize user actions on resources. Key policies developed:
  * [OrderPolicy](app/Policies/OrderPolicy.php) — Restricts order cancellations and invoice views to the owning buyer, while allowing administrators to manage all order statuses.
  * [ReviewPolicy](app/Policies/ReviewPolicy.php) — Secures the product review cycle, ensuring only buyers who have placed orders can comment/rate products, and restricts review updates/deletions to the authoring buyer or an administrator.
  * [BuyerPolicy](app/Policies/BuyerPolicy.php), [ReportPolicy](app/Policies/ReportPolicy.php), [PromotionPolicy](app/Policies/PromotionPolicy.php) — Controlled general access limits.
* **Data Integrity & Concurrency Control (Database Transactions):** Implemented database transactions to guarantee atomic operations on complex checkout procedures:
  * [CheckoutController@processCheckout](app/Http/Controllers/CheckoutController.php) — Wraps order placement, inventory decrementing, order status creation, real-time user notification logging, and buyer experience point updates inside a single secure database transaction block. Includes query locks (`DB::transaction`) during stock checks to prevent race conditions.
* **MVC & Database Mapping:** Structured Eloquent Models (e.g. [Product](app/Models/Product.php), [Order](app/Models/Order.php), [Buyer](app/Models/Buyer.php)) with customized database relationships, eager loading parameters to avoid N+1 query overhead, and developed core controllers handling the catalog, profile configurations, and review forms.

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

* **Vasco Gonçalves** (up202305513) — Portfolio Author
* **Team Member 2** — Co-developer
* **Team Member 3** — Co-developer
* **Team Member 4** — Co-developer

---

## Getting Started

To learn how to configure your local environment variables, seed the PostgreSQL database, compile assets, and launch concurrent dev servers or Docker containers:
* **[View Setup & Deployment Instructions](INSTRUCTIONS.md)**
