# Security & Authentication Model

Security is a primary focus of the Daily Expense Tracker Pro. As a financial application, protecting user data and ensuring strict access control is critical. This document outlines the defensive layers implemented across the stack.

## 1. Authentication Layer
- **Password Cryptography:** Passwords are never stored in plain text. The application utilizes PHP's native `password_hash()` implementing the **Bcrypt** algorithm. This automatically generates a secure, randomized salt for every individual password.
- **Verification:** Login validation uses `password_verify()` to mitigate timing attacks during credential comparison.

## 2. Role-Based Access Control (RBAC)
The platform enforces a strict three-tier authorization hierarchy:

- **Super Admin (`admin`):** Has complete access to the administrative dashboard. Can view system-wide statistics, manage all users, assign roles, and review the immutable Audit Logs.
- **Standard User (`user`):** Operates entirely within their own multi-tenant silo. They cannot view, edit, or interact with any categories, transactions, or profiles belonging to other users.
- **Read-Only Recruiter (`recruiter`):** A specialized role designed for live demos. Recruiters can view all application pages but are blocked at the controller level from executing POST/DELETE requests.

### Authorization Middleware
Every protected Controller constructor invokes session helpers (e.g., `isLoggedIn()`) to verify the authentication state before rendering any views or executing database queries. Unauthenticated requests are immediately bounced with an HTTP 302 redirect.

## 3. Database Security
- **Strict PDO Prepared Statements:** The custom `Database` wrapper completely forbids dynamic SQL concatenation. All user input is bound to parameters via `$this->db->bind()`, making SQL Injection (SQLi) mathematically impossible.
- **Tenant Isolation:** Every SQL query involving `transactions` or `categories` includes a hardcoded `WHERE user_id = :user_id` clause tied directly to the cryptographically secure `$_SESSION['user_id']`. 

## 4. Input Sanitization
While Prepared Statements protect the database, Cross-Site Scripting (XSS) is mitigated at the UI layer.
- All user-submitted POST data is scrubbed using `filter_input_array(INPUT_POST, FILTER_SANITIZE_STRING)` upon ingestion.
- Data rendered in the Views (such as transaction descriptions or category names) is escaped using `htmlspecialchars()` to prevent execution of malicious DOM payloads.

## 5. Shared Hosting Hardening
Many shared hosting providers restrict the execution of `CREATE DATABASE`. The dynamic Installer (`setup.php`) includes robust `try-catch` exception handling. If direct database creation fails due to restrictive cPanel privileges, it seamlessly falls back to connecting to an existing empty database to inject the SQL schema, preventing fatal errors.
