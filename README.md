# Tenant Management System – Tenant Login

## 1. Project Overview

The Tenant Login System is a web-based component of the Tenant Management System. It allows registered tenants to access their accounts using their username and password.

The system provides a simple and user-friendly login interface where tenants can securely access their personal dashboard.

## 2. Project Objectives

- Allow tenants to log in to their accounts.
- Provide a simple and user-friendly login form.
- Validate username and password fields.
- Connect the login system to a MySQL database.
- Provide access to the tenant dashboard after successful authentication.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Creates the login form structure |
| CSS3 | Styles the login page |
| JavaScript | Validates user input |
| PHP | Processes login information |
| MySQL | Stores tenant account information |
| XAMPP | Provides the local development server |
| Visual Studio Code | Code editor |

## 4. Project Structure

```text
Tenant-Management-System/
│
├── tenant_login.php
├── tenant_register.php
├── connect.php
├── style.css
├── dashboard.php
└── README.md
```

## 5. Login Form Features

- Username input field.
- Password input field.
- Login button.
- Registration link for new tenants.
- Forgot password link.
- User-friendly interface.

## 6. Database Connection

The project uses PHP and MySQL to connect to the database.

Database name: `mylogin`

The database connection is handled through the `connect.php` file.

## 7. How to Run the Project

1. Install XAMPP on your computer.
2. Start Apache and MySQL.
3. Copy the project folder into `C:\xampp\htdocs`.
4. Open Visual Studio Code.
5. Open the project folder.
6. Create the database named `mylogin` using phpMyAdmin.
7. Open your browser.
8. Visit:

```text
http://localhost/Tenant-Management-System/tenant_login.php
```

## 8. Future Improvements

- Implement secure password authentication.
- Connect the login form to the tenant database.
- Add password recovery functionality.
- Create a tenant dashboard.
- Add tenant profile management.
- Improve security and session management.

## 9. Developer

**Name:** Izabayo Simeon  
**Student ID:** 26160/2024  
**Course:** Web technology
**Project:** Tenant Management System

## 10. Conclusion

The Tenant Login System is an important part of the Tenant Management System. It provides an interface for registered tenants to access their accounts and serves as the starting point for developing a complete tenant management application.
