# 📚 SQL Complete Notes

![SQL](https://img.shields.io/badge/Database-MySQL-blue)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

A comprehensive SQL learning repository covering everything from Database Fundamentals to Advanced SQL concepts with examples, explanations, and practice queries.

---

# 📑 Table of Contents

* Introduction to SQL
* What is DBMS?
* MySQL Installation
* Creating Databases
* Creating Tables
* Data Types
* Constraints
* CRUD Operations
* Filtering Data
* Sorting Data
* Aggregate Functions
* String Functions
* Date Functions
* Mathematical Functions
* Transactions
* Primary Keys
* Foreign Keys
* SQL Joins
* UNION & UNION ALL
* Self Join
* Views
* Indexes
* Subqueries
* GROUP BY & HAVING
* Stored Procedures
* Triggers
* Additional SQL Commands

---

# 🚀 Introduction to SQL

SQL (Structured Query Language) is the standard language used to communicate with relational databases.

### SQL is used for:

* Creating databases
* Creating tables
* Inserting data
* Retrieving data
* Updating records
* Deleting records
* Managing users and permissions

---

# 🗄️ What is DBMS?

DBMS (Database Management System) is software that allows users to create, manage, and interact with databases.

### Examples

* MySQL
* PostgreSQL
* Oracle
* SQL Server

---

# 🏗️ Database Operations

## Create Database

```sql
CREATE DATABASE startersql;
```

## Use Database

```sql
USE startersql;
```

## Delete Database

```sql
DROP DATABASE startersql;
```

---

# 📋 Creating Tables

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    gender ENUM('Male','Female','Other'),
    date_of_birth DATE,
    salary INT
);
```

---

# 🔤 SQL Data Types

| Data Type  | Description            |
| ---------- | ---------------------- |
| INT        | Integer Values         |
| VARCHAR(n) | Variable Length String |
| DATE       | Stores Date            |
| TIMESTAMP  | Stores Date & Time     |
| BOOLEAN    | True / False           |
| ENUM       | Fixed Set of Values    |

---

# 🔒 Constraints

## PRIMARY KEY

```sql
id INT PRIMARY KEY
```

### Features

* Unique
* Cannot be NULL
* One per table

---

## AUTO_INCREMENT

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

Automatically generates unique IDs.

---

## UNIQUE

```sql
email VARCHAR(100) UNIQUE
```

Prevents duplicate values.

---

## NOT NULL

```sql
name VARCHAR(100) NOT NULL
```

Ensures column always contains a value.

---

# ✨ CRUD Operations

## INSERT

```sql
INSERT INTO users(name,email,gender,salary)
VALUES
('Ayush','ayush@gmail.com','Male',50000);
```

---

## SELECT

```sql
SELECT * FROM users;
```

---

## UPDATE

```sql
UPDATE users
SET salary = 60000
WHERE id = 1;
```

---

## DELETE

```sql
DELETE FROM users
WHERE id = 1;
```

---

# 🔍 WHERE Clause

## Equal To

```sql
SELECT * FROM users
WHERE gender = 'Male';
```

## Greater Than

```sql
SELECT * FROM users
WHERE salary > 50000;
```

## BETWEEN

```sql
SELECT * FROM users
WHERE salary BETWEEN 50000 AND 80000;
```

## IN

```sql
SELECT * FROM users
WHERE gender IN ('Male','Female');
```

## LIKE

```sql
SELECT * FROM users
WHERE name LIKE 'A%';
```

### Wildcards

| Symbol | Meaning                  |
| ------ | ------------------------ |
| %      | Any number of characters |
| _      | Single character         |

---

# 📊 ORDER BY

## Ascending

```sql
SELECT * FROM users
ORDER BY salary ASC;
```

## Descending

```sql
SELECT * FROM users
ORDER BY salary DESC;
```

---

# 🎯 LIMIT & OFFSET

```sql
SELECT * FROM users
LIMIT 5;
```

```sql
SELECT * FROM users
LIMIT 5 OFFSET 10;
```

---

# 📈 Aggregate Functions

## COUNT()

```sql
SELECT COUNT(*) FROM users;
```

## SUM()

```sql
SELECT SUM(salary)
FROM users;
```

## AVG()

```sql
SELECT AVG(salary)
FROM users;
```

## MIN() & MAX()

```sql
SELECT MIN(salary), MAX(salary)
FROM users;
```

---

# 🔠 String Functions

## LENGTH()

```sql
SELECT LENGTH(name)
FROM users;
```

## LOWER()

```sql
SELECT LOWER(name)
FROM users;
```

## UPPER()

```sql
SELECT UPPER(name)
FROM users;
```

## CONCAT()

```sql
SELECT CONCAT(name,' <',email,'>')
FROM users;
```

---

# 📅 Date Functions

## NOW()

```sql
SELECT NOW();
```

## YEAR()

```sql
SELECT YEAR(date_of_birth)
FROM users;
```

## DATEDIFF()

```sql
SELECT DATEDIFF(CURDATE(),date_of_birth)
FROM users;
```

## TIMESTAMPDIFF()

```sql
SELECT TIMESTAMPDIFF(YEAR,date_of_birth,CURDATE())
AS age
FROM users;
```

---

# 🧮 Mathematical Functions

## ROUND()

```sql
SELECT ROUND(salary)
FROM users;
```

## FLOOR()

```sql
SELECT FLOOR(salary)
FROM users;
```

## CEIL()

```sql
SELECT CEIL(salary)
FROM users;
```

## MOD()

```sql
SELECT id, MOD(id,2)
FROM users;
```

---

# 💰 Transactions

## Disable Auto Commit

```sql
SET autocommit = 0;
```

## Commit Changes

```sql
COMMIT;
```

## Rollback Changes

```sql
ROLLBACK;
```

## Enable Auto Commit

```sql
SET autocommit = 1;
```

---

# 🔑 Primary Key vs Unique

| Feature       | PRIMARY KEY | UNIQUE   |
| ------------- | ----------- | -------- |
| Unique Values | ✅           | ✅        |
| NULL Allowed  | ❌           | ✅        |
| Per Table     | 1           | Multiple |

---

# 🔗 Foreign Keys

```sql
CREATE TABLE addresses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    city VARCHAR(100),

    FOREIGN KEY(user_id)
    REFERENCES users(id)
);
```

## ON DELETE CASCADE

```sql
CONSTRAINT fk_user
FOREIGN KEY(user_id)
REFERENCES users(id)
ON DELETE CASCADE;
```

---

# 🔄 SQL JOINS

## INNER JOIN

```sql
SELECT users.name, addresses.city
FROM users
INNER JOIN addresses
ON users.id = addresses.user_id;
```

Returns matching records only.

---

## LEFT JOIN

```sql
SELECT users.name, addresses.city
FROM users
LEFT JOIN addresses
ON users.id = addresses.user_id;
```

Returns all users.

---

## RIGHT JOIN

```sql
SELECT users.name, addresses.city
FROM users
RIGHT JOIN addresses
ON users.id = addresses.user_id;
```

Returns all addresses.

---

# 🔀 UNION

```sql
SELECT name FROM users
UNION
SELECT name FROM admin_users;
```

Removes duplicates.

---

# UNION ALL

```sql
SELECT name FROM users
UNION ALL
SELECT name FROM admin_users;
```

Keeps duplicates.

---

# 🔁 SELF JOIN

```sql
SELECT
a.id,
a.name AS user_name,
b.name AS referred_by
FROM users a
LEFT JOIN users b
ON a.referred_by_id = b.id;
```

Used when a table joins itself.

---

# 👁️ Views

## Create View

```sql
CREATE VIEW high_salary_users AS
SELECT *
FROM users
WHERE salary > 70000;
```

## Use View

```sql
SELECT * FROM high_salary_users;
```

## Drop View

```sql
DROP VIEW high_salary_users;
```

---

# ⚡ Indexes

## Show Indexes

```sql
SHOW INDEXES FROM users;
```

## Create Index

```sql
CREATE INDEX idx_email
ON users(email);
```

## Multi Column Index

```sql
CREATE INDEX idx_gender_salary
ON users(gender,salary);
```

## Drop Index

```sql
DROP INDEX idx_email
ON users;
```

---

# 🧠 Subqueries

```sql
SELECT *
FROM users
WHERE salary >
(
    SELECT AVG(salary)
    FROM users
);
```

---

# 📊 GROUP BY

```sql
SELECT gender,
AVG(salary)
FROM users
GROUP BY gender;
```

---

# 🎯 HAVING

```sql
SELECT gender,
AVG(salary)
FROM users
GROUP BY gender
HAVING AVG(salary) > 75000;
```

---

# 📦 Stored Procedures

```sql
DELIMITER $$

CREATE PROCEDURE AddUser(
IN p_name VARCHAR(100),
IN p_email VARCHAR(100)
)
BEGIN
    INSERT INTO users(name,email)
    VALUES(p_name,p_email);
END $$

DELIMITER ;
```

## Execute Procedure

```sql
CALL AddUser(
'Ayush',
'ayush@gmail.com'
);
```

---

# 🚨 Triggers

```sql
CREATE TRIGGER after_user_insert
AFTER INSERT ON users
FOR EACH ROW
BEGIN
    INSERT INTO user_log(user_id,name)
    VALUES(NEW.id,NEW.name);
END;
```

---

# ⭐ Additional Commands

## DISTINCT

```sql
SELECT DISTINCT gender
FROM users;
```

## TRUNCATE

```sql
TRUNCATE TABLE users;
```

## Add Column

```sql
ALTER TABLE users
ADD COLUMN city VARCHAR(100);
```

## Rename Column

```sql
ALTER TABLE users
CHANGE COLUMN city location VARCHAR(150);
```

## Modify Column

```sql
ALTER TABLE users
MODIFY COLUMN salary BIGINT;
```

---

# 🎯 SQL Learning Roadmap

1. DBMS Basics
2. Database Creation
3. Tables & Data Types
4. Constraints
5. CRUD Operations
6. Filtering & Sorting
7. Functions
8. Transactions
9. Keys
10. Joins
11. Views
12. Indexes
13. Subqueries
14. GROUP BY & HAVING
15. Stored Procedures
16. Triggers

---

# 📌 Author

**Ayush Kumar**

⭐ If you found these notes useful, don't forget to star the repository.
