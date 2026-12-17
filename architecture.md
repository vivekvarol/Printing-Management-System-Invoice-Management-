# System Architecture

## Architecture Overview

The Printing Management System follows a server-rendered, modular monolithic architecture built on PHP 8.2+ and MySQL/MariaDB. Each business domain (jobs, paper masters, stock ledger, production, billing, and reports) is encapsulated in its own directory under `modules/` with shared configuration, layout, and security helpers.

```mermaid
flowchart TD
    Client["Web Browser (Staff & Admin Users)"]
    CDN["External CDNs (Bootstrap 5, Bootstrap Icons, jQuery)"]
    Frontend["Presentation Layer (HTML5, CSS, JS, Shared Layout Partials)"]
    Backend["Application Layer (PHP 8.2+ Module Controllers & Helpers)"]
    Auth["Session & CSRF Guard (login.php, includes/functions.php)"]
    DB[("MySQL / MariaDB (printing_management)")]

    Client -->|"HTTP GET / POST"| Frontend
    Client -->|"Loads UI libraries"| CDN
    Frontend -->|"Renders forms & tables"| Backend
    Backend -->|"Validates session & CSRF token"| Auth
    Backend -->|"PDO Prepared Statements & Transactions"| DB
```

## Component Responsibilities

- **Web Browser (Staff & Admin Users):** Submits form requests (job bookings, stock movements, production updates, invoices, payments) and renders server-generated HTML responses and printable views.
- **External CDNs (Bootstrap 5, Bootstrap Icons, jQuery):** Delivers third-party CSS, icon fonts, and JavaScript dependencies (`cdn.jsdelivr.net` and `code.jquery.com`) directly to the client browser.
- **Presentation Layer (`includes/`, `assets/`):** Provides shared navigation chrome (`header.php`, `sidebar.php`, `footer.php`), custom styling (`assets/css/style.css`), and interactive UI behaviors (`assets/js/script.js`).
- **Application Layer (`modules/`, `config/database.php`):** Handles HTTP request routing per PHP file, parses `.env` database credentials, executes business workflows, and coordinates multi-table database transactions.
- **Session & CSRF Guard (`login.php`, `includes/functions.php`):** Authenticates users against hashed credentials, enforces active session checks on protected pages, logs login attempts (`login_errors.log`), and validates CSRF tokens on state-changing `POST` requests.
- **MySQL / MariaDB (`printing_management`):** Persists relational entities (`users`, `parties`, `paper_sizes`, `gsm_master`, `printing_jobs`, `printing_details`, `plate_making`, `uv_printing`, `lamination`, `invoices`, `payments`) and ledger tables (`paper_stock_in`, `paper_stock_out`) with a `v_stock_balance` view.

## Data Flow

### 1. Printing Job Creation & Automatic Stock Deduction

1. **Request & Auth Check:** The user submits the job creation form via `POST` to `/modules/jobs/create.php`. `header.php` / `create.php` verifies an active authenticated session (`isLoggedIn()`).
2. **CSRF Validation:** The controller validates the submitted `csrf_token` against `$_SESSION['csrf_token']` using `verifyCsrfToken()`.
3. **Atomic Database Transaction:** The controller opens a PDO transaction (`$pdo->beginTransaction()`):
   - Generates a unique job number and inserts the order header into `printing_jobs`.
   - Computes job costing, tax, and net totals from the submitted quantities and rates, then inserts the breakdown into `printing_details`.
   - Queries the current available paper balance for the selected paper size and GSM, then inserts a deduction record into `paper_stock_out` linked to the new `job_id`.
4. **Commit & Response:** The transaction commits (`$pdo->commit()`) and renders a confirmation message (or rolls back on exception).

### 2. Invoice Generation & Payment Recording

1. **Completed Job Selection:** On `/modules/billing/invoice.php`, the controller queries `printing_jobs` joined with `printing_details` and `parties` for jobs with `status = 'completed'` that do not yet have an entry in `invoices`.
2. **Invoice Creation:** When the user submits the invoice form (`POST`), the controller validates the CSRF token, starts a PDO transaction, reads the job's subtotal, tax, and net totals from `printing_details`, and inserts a new record into `invoices` with `payment_status = 'pending'`.
3. **Payment Recording:** On `/modules/billing/payment.php`, staff record incremental payments (`cash`, `cheque`, `bank_transfer`, or `other`) into `payments`. The controller recalculates total paid amounts against the invoice total and updates `invoices.payment_status` to `partial` or `paid` accordingly.

## Deployment Topology

No Dockerfiles, container orchestration manifests, or CI/CD pipeline configurations exist in this repository. The application is designed for direct deployment on a standard LAMP/XAMPP stack (Apache `httpd` serving PHP 8.2+ alongside MySQL/MariaDB) or local execution via PHP's built-in development server (`php -S localhost:8000`).
