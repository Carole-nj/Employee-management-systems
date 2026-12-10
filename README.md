# Employee Management System

A simple PHP employee login system with a MySQL database and a plain CSS interface.

## Features

- Admin login form
- Username and password validation
- Session-based authentication
- MySQL database integration
- Custom error messages

## Tech Stack

- PHP
- MySQL
- mysqli
- HTML
- CSS

## Requirements

- PHP 7.4 or later
- MySQL or MariaDB
- Apache or another PHP-capable web server
- XAMPP, WAMP, or an equivalent local server

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Carole-nj/Employee-management-systems.git
   cd Employee-management-systems
   ```

2. Move or copy the project directory into your local web server's document root, such as `htdocs` for XAMPP.

3. Start Apache and MySQL.

4. Create a MySQL database named `mydatabase`.

5. Create the login table:

   ```sql
   CREATE TABLE logintab (
       id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
       user_name VARCHAR(255) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL
   );

   INSERT INTO logintab (user_name, password)
   VALUES ('admin1@admin.com', '1234');
   ```

6. Confirm that `db.php` matches your local database credentials:

   ```php
   $servername = "localhost";
   $username = "root";
   $password = "";
   $database = "mydatabase";
   ```

7. Open the application in your browser:

   ```text
   http://localhost/Employee-management-systems/index.php
   ```

## Admin Login

Use the following default credentials:

| Field | Value |
| --- | --- |
| Username | `admin1@admin.com` |
| Password | `1234` |

## Project Structure

```text
.
├── index.php       # Login page
├── login.php       # Login validation and session handling
├── db.php          # MySQL connection used by login.php
├── connection.php  # Alternate database connection example
├── style.css       # Application styles
└── background.jpg  # Project image asset
```

## Security Notice

This project is intended as a basic learning example. Before using it in production:

- Store password hashes with `password_hash()` and verify them with `password_verify()`.
- Use prepared statements instead of interpolating form input into SQL queries.
- Change the default credentials.
- Enable HTTPS and appropriate session security settings.

## License

No license has been specified for this project.
