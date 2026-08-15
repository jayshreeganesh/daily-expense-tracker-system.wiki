# Installation Guide

Deploying the Daily Expense Tracker Pro is incredibly simple thanks to the built-in "Zero-Config" installer wizard. You do not need to manually configure environment variables or import raw `.sql` files.

## Prerequisites
- A web server running PHP 8.0+
- MySQL or MariaDB
- PDO PHP Extension enabled
- Apache with `mod_rewrite` enabled (for `.htaccess` routing)

## Step-by-Step Deployment

1. **Upload the Files**
   Upload the entire project directory to your web server (e.g., inside `public_html` or `/var/www/html`).

2. **Access the Installer**
   Navigate to the setup file in your browser: `http://yourdomain.com/public/setup.php`

3. **Complete the Setup Wizard**
   The wizard will guide you through 3 simple steps:
   - **Database Credentials:** Provide your MySQL Host, Username, Password, and desired Database Name. *(Note: If you are on shared hosting, create the empty database in your cPanel first, and the installer will automatically detect it and import the tables).*
   - **Super Admin Credentials:** Set up your primary admin account name, email, and password.
   - **SaaS Branding & Defaults:** 
     - Define your **Site Name**.
     - Choose a **Currency Symbol** (e.g., `$`, `€`).
     - Select your server's **Timezone**.
     - Define comma-separated **Default Categories** for Expenses and Income.
     - Pick a **Brand Color** using the native color picker to instantly re-theme the application!

4. **Launch!**
   Once you click "Install System", the setup script will:
   - Safely connect to MySQL and execute the `database.sql` schema.
   - Seed the initial "Demo Admin" and "Demo User" accounts based on the dynamic `demo_data.json` file.
   - Write a hardened `config.php` file automatically calculating your base URL.
   - Lock the installer to prevent re-execution.

You will immediately be redirected to your fully configured SaaS dashboard!
