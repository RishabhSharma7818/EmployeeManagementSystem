# Employee Database App (Java + JDBC + MySQL)

This is a simple Employee Management System built using **Java**, **JDBC**, and **MySQL**.  
The app allows you to **Add**, **View**, **Update**, and **Delete** employee records from a MySQL database.

---

## Features
- Add new employees  
- View all employees  
- Update employee details  
- Delete employees  
- Database connection using JDBC  
- Uses PreparedStatement to prevent SQL injection  

---

## Technologies Used
- Java 8+
- JDBC
- MySQL Database
- MySQL Connector J (JDBC Driver)
- Eclipse IDE

---

## Setup Instructions

### 1. Install MySQL & Create Database
Run these SQL commands:

```sql
CREATE DATABASE employee_db;

USE employee_db;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100),
    salary DOUBLE
);
---

## ✔️ Next Steps to Run the Project

After creating the database and `employees` table, follow these steps to run the Java JDBC Employee App.

---

## 2. Add MySQL JDBC Driver

Download MySQL Connector J (JDBC Driver):

- File name example: `mysql-connector-j-8.0.xx.jar`

Place this file in your project folder:

## 3. compile java file:
javac EmployeeApp

## 4. Run java file:
java EmployeeApp



