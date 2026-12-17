# Printing Management System

A full-stack PHP and MySQL ERP application for managing commercial printing jobs, paper inventory ledgers, production stage workflows, and customer invoicing.

## What This Project Does

Commercial printing operations require tight coordination between raw material inventory, multi-stage shop-floor production, and customer billing. This platform replaces disconnected spreadsheets with a unified web application where teams can log incoming paper stock, create detailed print job cards, and track each order from initial booking through plate making, UV printing, lamination, and final delivery.

From an operational standpoint, the system maintains a real-time paper stock ledger that automatically deducts consumed sheets when jobs are created and supports manual stock adjustments for waste or samples. Once a job completes production, staff can generate GST-ready customer invoices and record incremental payments across cash, cheque, or bank transfer, giving managers immediate visibility into pending dues and production bottlenecks via a central KPI dashboard.

## Architecture Diagram

```mermaid
flowchart TD
    Client["Web Browser (Staff / Admin)"]
    CDN["External CDNs (Bootstrap 5, Bootstrap Icons, jQuery)"]
    Frontend["Server-Rendered PHP Views + Custom CSS/JS"]
    Backend["PHP 8.2+ Modular Controllers & Helpers"]
    DB[("MySQL / MariaDB (printing_management)")]

    Client -->|"HTTP GET / POST"| Frontend
    Client -->|"Loads static assets"| CDN
    Frontend -->|"Includes config & helpers"| Backend
    Backend -->|"PDO Prepared Statements & Transactions"| DB
```

See [docs/architecture.md](docs/architecture.md) for component responsibilities and detailed request data flows.

## Tech Stack

| Layer | Technology | Why It Was Chosen |
| :--- | :--- | :--- |
| **Frontend** | HTML5, Bootstrap 5.1.3, Bootstrap Icons 1.8.1, jQuery 3.6.0, Vanilla JS | Rapid, responsive UI development with zero frontend build step required. |
| **Backend** | PHP 8.2+ (Modular Page Controllers) | Lightweight server-side rendering with direct XAMPP/Apache compatibility and low operational overhead. |
| **Database** | MySQL / MariaDB (InnoDB, `utf8mb4`) | Reliable relational storage for strict foreign-key integrity across jobs, stock ledgers, and invoices. |
| **Data Access** | PHP PDO (Prepared Statements & Transactions) | Native SQL injection protection and atomic multi-table writes without heavy ORM overhead. |
| **Authentication** | PHP Sessions + `password_verify` (Bcrypt) + CSRF Tokens | Built-in stateful session management with per-session CSRF token validation on state-changing forms. |

## Prerequisites

- **PHP 8.2+** with `pdo_mysql` extension enabled
- **MySQL 5.7+ / MariaDB 10.4+**
- **Apache** (e.g., XAMPP) or PHP's built-in development server

## Local Setup Steps

1. **Clone the repository** into your web server root (e.g., `htdocs/Invmgmt`) or any local directory.
2. **Create and configure the environment file:**
   ```bash
   cp .env.example .env
   ```
   Update `.env` with your local database host, database name, username, and password.
3. **Import the database schema:**
   - Create a MySQL/MariaDB database (e.g., `printing_management`).
   - Import `printing_management.sql` using phpMyAdmin or the MySQL CLI:
     ```bash
     mysql -u <db_user> -p <db_name> < printing_management.sql
     ```
4. **Verify base URL configuration:**
   - Open `config/database.php` and ensure `$base_path` matches your hosting path (e.g., `'/'` for PHP's built-in server or `'/Invmgmt/'` for XAMPP `htdocs/Invmgmt`).
5. **Create an administrator account (if needed):**
   - Run the setup script via browser or CLI (`php setup_admin.php` or `php create_admin.php`) to initialize an admin user.
6. **Run the application locally:**
   ```bash
   php -S localhost:8000
   ```
   Then open `http://localhost:8000/` in your browser.
7. **Run the integration health suite:**
   ```bash
   php run_tests.php
   ```

## Environment Variables

| Name | Purpose | Example Placeholder |
| :--- | :--- | :--- |
| `DB_HOST` | Hostname or IP address of the MySQL/MariaDB server | `localhost` |
| `DB_NAME` | Target database schema name | `printing_management` |
| `DB_USER` | Database user account for PDO connections | `db_user` |
| `DB_PASSWORD` | Password for the database user account | `<your_db_password>` |

## API / Endpoint Overview

This application uses server-rendered PHP endpoints organized by domain module:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/index.php` | Entry point; redirects authenticated users to the dashboard. |
| `GET`, `POST` | `/login.php` | Renders login form and authenticates user credentials against `users`. |
| `GET` | `/logout.php` | Destroys the active PHP session and redirects to `/login.php`. |
| `GET` | `/modules/dashboard/index.php` | Displays KPI summaries, job status counts, and recent activity. |
| `GET` | `/modules/jobs/index.php` | Lists all printing jobs with status badges and quick actions. |
| `GET`, `POST` | `/modules/jobs/create.php` | Creates a new printing job, costing record, and automatic stock-out entry. |
| `GET`, `POST` | `/modules/jobs/edit.php` | Updates existing printing job details and status. |
| `GET` | `/modules/jobs/view.php` | Displays full job card specifications and production status. |
| `GET` | `/modules/jobs/print.php` | Renders a print-friendly job card layout. |
| `GET`, `POST` | `/modules/paper/sizes.php` | Manages paper size master records (`paper_sizes`). |
| `GET`, `POST` | `/modules/paper/gsm.php` | Manages paper GSM weight master records (`gsm_master`). |
| `GET`, `POST` | `/modules/paper/parties.php` | Manages customer and supplier directory records (`parties`). |
| `GET` | `/modules/paper/add.php` | Paper master quick-add view. |
| `GET`, `POST` | `/modules/stock/in.php` | Records incoming paper stock receipts (`paper_stock_in`). |
| `GET`, `POST` | `/modules/stock/out.php` | Records manual paper stock deductions (`paper_stock_out`). |
| `GET` | `/modules/stock/balance.php` | Displays real-time paper stock balances per size and GSM. |
| `GET` | `/modules/stock/stock_report.php` | Displays stock movement summaries within the stock module. |
| `GET`, `POST` | `/modules/production/plate.php` | Logs plate making stage records and updates job status. |
| `GET`, `POST` | `/modules/production/uv.php` | Logs UV printing stage records and updates job status. |
| `GET`, `POST` | `/modules/production/lamination.php` | Logs lamination stage records and updates job status. |
| `GET`, `POST` | `/modules/billing/invoice.php` | Generates customer invoices from completed jobs. |
| `GET` | `/modules/billing/view_invoice.php` | Renders a printable customer invoice view. |
| `GET`, `POST` | `/modules/billing/payment.php` | Records incremental payments and updates invoice payment status. |
| `GET` | `/modules/reports/job_report.php` | Generates job status and production reports. |
| `GET` | `/modules/reports/stock_report.php` | Generates inventory stock-in/stock-out reports. |
| `GET` | `/modules/reports/financial_report.php` | Generates billing, revenue, and payment collection reports. |

## Project Structure

```text
├── assets/          # Custom CSS stylesheets and client-side JavaScript
├── config/          # Database PDO connection setup, .env parser, and global constants
├── docs/            # Architecture documentation and Architecture Decision Records (ADRs)
├── includes/        # Shared layout partials (header, sidebar, footer) and security/UI helpers
├── modules/         # Feature modules (dashboard, jobs, paper, stock, production, billing, reports)
├── .env.example     # Template for local database environment variables
├── index.php        # Application entry point redirecting to the dashboard
├── login.php        # User authentication endpoint and login UI
├── logout.php       # Session termination endpoint
├── printing_management.sql  # MySQL/MariaDB database schema and initial seed data
└── run_tests.php    # Automated CLI integration health test suite
```

## Design Decisions

Key architectural decisions are documented as Architecture Decision Records (ADRs):

- [ADR-0001: Vanilla PHP Modular Architecture](docs/adr/ADR-0001-vanilla-php-modular-architecture.md)
- [ADR-0002: MySQL with PDO and Ledger-Based Stock Model](docs/adr/ADR-0002-mysql-pdo-and-ledger-stock-model.md)
- [ADR-0003: Session-Based Authentication and CSRF Protection](docs/adr/ADR-0003-session-auth-and-csrf-protection.md)

## License

All rights reserved.
