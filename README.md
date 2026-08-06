

# PHP-Register-Login

A lightweight, PHP-based user authentication system featuring registration, login, logout, CAPTCHA verification, and AJAX form validation. Built with MySQL, jQuery, and Bootstrap 3.

## 📦 Features
- **User Registration** with real-time AJAX validation for username & email uniqueness
- **Secure Login** with custom PHP CAPTCHA generation
- **Session & Cookie Persistence** for "Remember Me" functionality
- **Client & Server-Side Validation** for all input fields
- **Responsive UI** using Bootstrap 3 modals and navigation
- **Modular Structure** separating controllers (`admin/`), assets (`public/`), and configuration

## 🛠 Requirements
- PHP 5.6 or higher
- MySQL 5.x or MariaDB
- Apache or Nginx web server
- GD Library enabled in PHP (for CAPTCHA image generation)

## 📥 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/ali-fuu/PHP-Register-Login.git
   cd PHP-Register-Login
   ```

2. **Configure Database**
   Open `config.php` and update the database credentials to match your environment:
   ```php
   define('DB_HOST', '127.0.0.1');
   define('DB_NAME', 'your_database_name');
   define('DB_USER', 'your_db_user');
   define('DB_PWD', 'your_db_password');
   ```

3. **Create Database Table**
   Run the following SQL command in your MySQL client to create the required `users` table:
   ```sql
   CREATE TABLE `users` (
     `id` INT AUTO_INCREMENT PRIMARY KEY,
     `username` VARCHAR(50) NOT NULL UNIQUE,
     `email` VARCHAR(100) NOT NULL UNIQUE,
     `password` VARCHAR(32) NOT NULL,
     `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

4. **Deploy to Web Root**
   Place the project files in your web server's document root (e.g., `htdocs` or `public_html`) and ensure the `admin/` and `public/` directories are accessible.

5. **Access the Application**
   Open your browser and navigate to `http://your-domain-or-ip/welcome.php`

## 🚀 Usage
- **Register**: Click the "Register" link in the navigation bar, fill out the modal form, and submit. The system will validate uniqueness and format via AJAX before insertion.
- **Login**: Click the "Login" link, enter your email, password, and the CAPTCHA code. Check "Remember Me" to persist the session via cookies.
- **Dashboard**: After successful login, you will be redirected to `index.php` where your username is displayed.
- **Logout**: Click "Logout" in the navbar to clear session/cookie data and return to the welcome page.

## 📁 Project Structure
```
├── admin/
│   ├── Captcha.php      # CAPTCHA image generator & session handler
│   ├── Login.php        # Login validation & session creation
│   ├── Logout.php       # Session/cookie destruction
│   └── Register.php     # Registration logic & AJAX uniqueness checks
├── public/
│   ├── css/             # Stylesheets (footer, start)
│   ├── js/              # Client-side validation (check.js)
│   └── layouts/         # Reusable header, footer, nav partials
├── config.php           # Database configuration constants
├── index.php            # Protected home page (requires login)
└── welcome.php          # Public landing page with auth modals
```

## ⚠️ Security Notice
This project is intended for **educational and demonstration purposes**. The codebase uses `md5()` for password hashing and direct string interpolation in SQL queries. For production environments, please upgrade to:
- `password_hash()` & `password_verify()` for secure password handling
- Prepared statements (`mysqli` or `PDO`) to prevent SQL injection
- CSRF tokens and modern input sanitization practices
