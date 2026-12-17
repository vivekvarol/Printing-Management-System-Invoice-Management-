# ADR-0003: Session-Based Authentication and CSRF Protection

## Status
Accepted

## Context
As a multi-user internal ERP handling financial invoicing, inventory ledgers, and production tracking, the application must restrict access to authenticated staff and protect state-changing forms from cross-site request forgery.

## Decision Drivers
- Native compatibility with server-rendered PHP pages
- Secure password storage and login attempt auditing
- Protection against CSRF attacks on all `POST` form submissions

## Considered Options
- PHP native session cookies (`$_SESSION`) with bcrypt password hashing (`password_verify`) and per-session CSRF tokens
- Stateless JWT tokens stored in browser `localStorage`
- HTTP Basic Authentication managed by Apache `.htaccess`

## Decision
We chose PHP session-based authentication in `login.php` using `password_verify()` against hashed passwords in `users`, paired with session guards (`isLoggedIn()`) in `includes/header.php` and module controllers, login attempt logging (`login_errors.log`), and per-session CSRF token validation (`getCsrfToken()`, `verifyCsrfToken()`) on state-changing `POST` handlers.

## Consequences
### Positive
- Simple, stateful session lifecycle with server-side invalidation on logout (`logout.php`).
- Built-in CSRF protection mitigates unauthorized form submissions without external libraries.
### Negative / Trade-offs
- Stateful PHP sessions are tied to a single server's session store unless configured with a shared session backend (e.g., Redis) for horizontal scaling.
- Role-based authorization (`admin`, `production`, `store`, `accountant`) is stored in `$_SESSION['role']`, requiring explicit checks where granular per-module permissions are needed.
