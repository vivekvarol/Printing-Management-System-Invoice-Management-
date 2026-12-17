# ADR-0001: Vanilla PHP Modular Architecture

## Status
Accepted

## Context
The Printing Management System needed to be built and deployed quickly in a standard XAMPP/Apache environment with minimal setup complexity. Adopting a heavy full-stack framework or separate SPA frontend/API backend would have introduced Composer/Node build pipelines and additional operational overhead.

## Decision Drivers
- Zero-build deployment directly on standard PHP 8.2+ and Apache (XAMPP)
- Clear separation of business domains (jobs, paper masters, stock, production, billing, reports)
- Fast onboarding and straightforward debugging without framework magic

## Considered Options
- Vanilla PHP 8.2+ with domain-based `modules/` directories and shared `includes/` partials
- Full-stack PHP framework (e.g., Laravel) with Composer dependencies and MVC routing
- Decoupled React/Vue SPA frontend with a separate REST API backend

## Decision
We chose a vanilla PHP 8.2+ modular page-controller architecture where each domain lives under `modules/<domain>/` and shares database configuration (`config/database.php`), layout partials (`includes/header.php`, `includes/sidebar.php`, `includes/footer.php`), and utility helpers (`includes/functions.php`).

## Consequences
### Positive
- Runs immediately on Apache/XAMPP or `php -S` with no build step or package manager required.
- Each module file is self-contained, making individual workflows easy to trace and modify.
### Negative / Trade-offs
- Lacks centralized middleware and a unified front-controller router; authentication and CSRF checks must be included in each endpoint.
- Mixing HTML rendering and SQL queries in module files can make unit testing individual business rules harder without refactoring.
