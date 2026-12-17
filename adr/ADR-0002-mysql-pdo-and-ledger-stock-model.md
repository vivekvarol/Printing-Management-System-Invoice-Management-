# ADR-0002: MySQL with PDO and Ledger-Based Stock Model

## Status
Accepted

## Context
Printing operations require strict consistency across job bookings, paper inventory consumption, production stages, and customer invoicing. Storing paper stock as a single mutable counter risks race conditions and loses auditability of why stock changed.

## Decision Drivers
- Strong relational integrity across customers, jobs, stock movements, and invoices
- Full audit trail of incoming paper receipts and job-level or manual stock deductions
- Protection against SQL injection and partial multi-table writes

## Considered Options
- MySQL/MariaDB (InnoDB) via PHP PDO using append-only `paper_stock_in` and `paper_stock_out` ledger tables plus a `v_stock_balance` SQL view
- MySQL/MariaDB with a single mutable `stock_quantity` column updated in place
- Document-oriented NoSQL database without foreign-key constraints

## Decision
We chose MySQL/MariaDB with InnoDB foreign keys accessed through PHP PDO prepared statements and explicit transactions (`beginTransaction()`, `commit()`, `rollBack()`), combined with a ledger-based inventory model (`paper_stock_in` and `paper_stock_out`) aggregated by the `v_stock_balance` view.

## Consequences
### Positive
- Every stock increase and deduction is auditable by date, job, or manual purpose.
- PDO prepared statements prevent SQL injection, and transactions ensure job creation and stock deduction succeed or fail atomically.
### Negative / Trade-offs
- Calculating current stock requires aggregating ledger rows (or querying `v_stock_balance`), which can become slower as transaction volume grows without periodic archiving or indexing.
- Schema changes must be applied manually via SQL scripts rather than automated ORM migrations.
