# Welcome to the Daily Expense Tracker Pro Wiki

Welcome to the official documentation for the **Daily Expense Tracker Pro SaaS**. This platform is a fully-featured, multi-tenant capable SaaS application built entirely from scratch using Core PHP 8, MySQL, Bootstrap 5, and Alpine.js.

## What is this project?
This project was engineered to demonstrate that highly scalable, secure, and customizable applications can be built without relying on heavy third-party PHP frameworks (like Laravel or Symfony) or complex dependency trees. By utilizing a custom-built MVC architecture, the application maintains a hyper-lightweight footprint while delivering enterprise-grade features.

## Key Features

### 🚀 Zero-Config Dynamic Installer
The platform features a bespoke web-based installer (`setup.php`). Instead of manually editing configuration files or importing SQL schemas via phpMyAdmin, the installer:
- Dynamically infers the routing URL based on the host environment.
- Safely attempts to create the database, gracefully falling back to importing tables if `CREATE DATABASE` privileges are restricted (e.g., on shared hosting).
- Accepts global brand configurations (Site Name, Currency, Timezone, Primary Brand Color).

### 🎨 Complete White-Label Theming
- The installer globally injects CSS variables (`--bs-primary`) across the application to override Bootstrap 5's default themes.
- Global currency symbols (`$`, `€`, `₹`) and Timezones are globally synchronized ensuring consistent reporting regardless of server location.

### 📊 Premium Export Features
The platform offers powerful transaction reporting tools:
- **Filtered CSV Export:** Instantly download transactional data filterable by specific months natively through PHP.
- **Native PDF Rendering:** Utilizes advanced `@media print` CSS directives and browser-native `window.print()` functionality to generate pixel-perfect, invoice-style PDF reports without requiring heavy backend libraries like TCPDF.

### 🛡️ Iron-Clad Security
- **Role-Based Access Control (RBAC):** Strict segregation between standard Users, Recruiters (read-only demo access), and Super Admins.
- **SQL Injection Prevention:** Every database query flows through strict PDO Prepared Statements.
- **Secure Authentication:** Passwords are mathematically secured using the Bcrypt hashing algorithm.

## Table of Contents
Explore the sidebar to dive deeper into the technical implementation:
- [Architecture & Design Decisions](Architecture.md)
- [Security & Authentication Model](Security-Model.md)
- [Database Schema](Database-Schema.md)
- [Installation Guide](Installation.md)
