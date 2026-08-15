# Database Schema

The Daily Expense Tracker Pro utilizes a relational database architecture designed for optimal performance, data integrity, and strict multi-tenant data segregation.

## Entity-Relationship Overview

The schema is built around four core tables:

### 1. `users` Table
Stores authentication credentials and role assignments.
- `id` (INT, PK, AUTO_INCREMENT): Unique identifier.
- `name` (VARCHAR): Full display name.
- `email` (VARCHAR, UNIQUE): Primary login identifier.
- `password` (VARCHAR): Bcrypt hashed password.
- `role` (ENUM: 'user', 'admin', 'recruiter'): Defines the authorization level.
- `created_at` (TIMESTAMP): Account creation date.

### 2. `categories` Table
Stores user-specific financial categories. Every user manages their own unique set of categories, generated dynamically on registration.
- `id` (INT, PK, AUTO_INCREMENT): Unique identifier.
- `user_id` (INT, FK): References `users(id)` with `ON DELETE CASCADE`.
- `name` (VARCHAR): Category label (e.g., "Groceries", "Salary").
- `type` (ENUM: 'income', 'expense'): Financial classification.
- `color_code` (VARCHAR): Hex color code for UI rendering.

### 3. `transactions` Table
The core financial ledger. All transactions are hard-linked to both a specific user and a specific category.
- `id` (INT, PK, AUTO_INCREMENT): Unique identifier.
- `user_id` (INT, FK): References `users(id)` with `ON DELETE CASCADE`.
- `category_id` (INT, FK): References `categories(id)` with `ON DELETE CASCADE`.
- `amount` (DECIMAL 10,2): The financial value.
- `type` (ENUM: 'income', 'expense'): Redundant fast-access classification for rapid aggregation.
- `transaction_date` (DATE): The user-defined date of the event.
- `description` (TEXT): Optional context/memo.

### 4. `audit_logs` Table
A secure, append-only log capturing critical system events for administrative oversight.
- `id` (INT, PK, AUTO_INCREMENT): Unique identifier.
- `user_id` (INT, FK): References `users(id)`.
- `action` (VARCHAR): Event identifier (e.g., 'Category Created', 'System Configured').
- `entity_type` (VARCHAR): The affected system component.
- `entity_id` (INT): The ID of the affected component.
- `details` (TEXT): JSON or text context of the event.
- `created_at` (TIMESTAMP): Exact time of the event.

## Data Integrity Constraints
- **Cascade Deletions:** If an Admin deletes a user account, the database engine automatically purges all associated `categories` and `transactions` via `ON DELETE CASCADE` foreign key constraints, preventing orphaned data.
- **Precision Mathematics:** The `amount` column uses `DECIMAL(10,2)` rather than `FLOAT` to prevent floating-point rounding errors in financial aggregations.
