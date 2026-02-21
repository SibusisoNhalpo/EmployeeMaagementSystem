# Database Setup

## Overview

This application uses a MariaDB/MySQL database called `employee_db`. The database schema and initial data are provided in the `src/employee_db.sql` file.

## Prerequisites

- **MariaDB 10.4.32** or **MySQL 5.7+**
- Command-line access or a GUI client (phpMyAdmin, MySQL Workbench, etc.)

## Database Schema

The `employee_db` database contains two tables:

**employees** — Stores employee information
- `id` (INT, Primary Key, Auto-increment)
- `first_name` (VARCHAR 50)
- `last_name` (VARCHAR 50)
- `phone` (VARCHAR 20)
- `email` (VARCHAR 100)
- `position` (VARCHAR 50)
- `salary` (DECIMAL 10,2)

**users** — Stores user credentials for authentication
- `id` (INT, Primary Key, Auto-increment)
- `username` (VARCHAR 50, Unique)
- `password` (VARCHAR 255)
- `role` (VARCHAR 20)

## Initial Data

The database starts completely empty. All users and employees are added through the application. There are no default records or credentials.

## Setup Instructions

### Option 1: Command Line (Recommended)

1. Open your terminal/command prompt
2. Log in to MariaDB/MySQL:
   ```bash
   mysql -u root -p
   ```
   (Enter your root password when prompted)

3. Create the database and import the schema:
   ```bash
   mysql -u root -p < src/employee_db.sql
   ```
   Or if you're already in the MySQL console:
   ```sql
   CREATE DATABASE employee_db;
   USE employee_db;
   SOURCE src/employee_db.sql;
   ```

4. Verify the setup:
   ```sql
   USE employee_db;
   SHOW TABLES;
   SELECT * FROM employees;
   SELECT * FROM users;
   ```

### Option 2: GUI Client (phpMyAdmin, MySQL Workbench, etc.)

1. Open your database GUI tool
2. Create a new database named `employee_db`
3. Right-click the database and select "Import" or "Execute SQL Script"
4. Select the `src/employee_db.sql` file and execute

## Database Connection Configuration

Configure your Java application to connect to the database using these details:

- **Host:** `localhost` (or your server IP)
- **Port:** `3306` (default)
- **Database:** `employee_db`
- **Username:** `root` (or your configured user)
- **Password:** Your MySQL/MariaDB root password

Update your application's database configuration file (e.g., `application.properties` or `config.xml`) with these credentials.

## Security Notes

- Implement proper password hashing (bcrypt, Argon2, etc.) when storing user passwords
- Never store passwords in plain text
- Consider using environment variables for database credentials
- Validate all user input when creating accounts

## Resetting the Database

To reset the database to its initial state:

```bash
mysql -u root -p -e "DROP DATABASE employee_db;"
mysql -u root -p < src/employee_db.sql
```

Or in the MySQL console:
```sql
DROP DATABASE employee_db;
SOURCE src/employee_db.sql;
```

## Troubleshooting

**"Access denied for user 'root'@'localhost'"**
- Verify your MySQL/MariaDB service is running
- Check your username and password are correct

**"Database already exists"**
- The database exists from a previous setup. Either drop it first or use `mysql -u root -p < src/employee_db.sql` to overwrite

**"Source file not found"**
- Ensure the path to `employee_db.sql` is correct relative to where you're running the command
- Use an absolute path if needed: `SOURCE /full/path/to/src/employee_db.sql;`

## Next Steps

After importing the database:
1. Update your Java application's connection properties
2. Implement a user registration endpoint so new users can create accounts
3. Ensure passwords are hashed using a secure algorithm (bcrypt, Argon2, etc.)
4. Test the connection with a simple query
5. Create the first user account through your registration feature
