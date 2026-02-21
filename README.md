Employee Management System (Java)

📌 Overview
This is a Java-based Employee Management System that allows users to manage employee records efficiently.
The system performs full CRUD operations (Create, Read, Update, Delete) and connects to a MySQL database using JDBC.
This project was built to strengthen my understanding of:

Core Java (OOP concepts)
JDBC database connectivity
MySQL database management
Structured application logic
Real-world business system design

🚀 Features
Add new employees to the system
View all employee records
Update employee information
Delete employee records
Database integration using JDBC
Input validation for cleaner data handling

🛠️ Technologies Used
Java
JDBC
MySQL
XAMPP (for local database server)
Git & GitHub

🗂️ Project Structure
Copy code

EmployeeManagementSystem/
│
├── src/
│   ├── Main.java
│   ├── Employee.java
│   ├── EmployeeDAO.java
│   └── DBConnection.java
│
├── database/
│   └── employee_db.sql
│
└── README.md

🧠 How It Works

The system connects to MySQL using JDBC.
Employee data is stored in a relational database.
The EmployeeDAO class handles all database operations.
The Main class provides a menu-driven interface.
CRUD operations interact directly with the database.

🗄️ Database Setup
Step 1: Start XAMPP
Start Apache
Start MySQL
Step 2: Create Database
Run the following SQL in phpMyAdmin:
SQL
Copy code
CREATE DATABASE employee_db;

USE employee_db;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    position VARCHAR(100) NOT NULL,
    salary DOUBLE NOT NULL
);
🔌 Database Connection Configuration
Update your database credentials inside DBConnection.java:
Java
Copy code
private static final String URL = "jdbc:mysql://localhost:3306/employee_db";
private static final String USER = "root";
private static final String PASSWORD = "";

▶️ How to Run the Project
Clone the repository:
Copy code

git clone https://github.com/your-username/employee-management-system.git
Open the project in your IDE (IntelliJ / NetBeans / Eclipse).
Add MySQL JDBC driver to the project libraries.
Run Main.java.
