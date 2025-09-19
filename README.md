# 📘 README – Database Development with PL/SQL

## 👥 Group Members

* **Ngoga Desire Arnaud** – 27627
* **Niyongira Benjamin** – 27883
* **Kayonga Calvin** – 27753

---

## 📌 Project Overview

This project demonstrates the design and implementation of a relational database system in **PL/SQL**.
The database models a **company structure** with departments, employees, projects, and assignments.

Our main tasks were:

1. Create tables with constraints.
2. Insert sample data.
3. Perform different types of joins (INNER, LEFT, RIGHT, FULL).
4. Create an index to optimize queries.
5. Create a view to simplify access.
6. Generate a short report explaining the process and results.

---

## 🗄 Database Design

We created four tables:

1. **Departments** – stores department information.
2. **Employees** – stores employee details, linked to departments.
3. **Projects** – stores project details and budgets.
4. **Assignments** – connects employees to projects (many-to-many).

### Constraints applied:

* **PRIMARY KEY**: `dept_id`, `emp_id`, `project_id`, `assignment_id`
* **UNIQUE**: `dept_name`, `email`
* **FOREIGN KEY**: links employees to departments; assignments to employees & projects
* **NOT NULL**: mandatory fields like `first_name`, `last_name`, `project_name`, `budget`

---

## 🔍 Queries

### ✔ Table Creation

Implemented using **CREATE TABLE** with constraints.
Example:

```sql
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(20) UNIQUE NOT NULL
);
```

### ✔ Sample Data Insertion

Data was added for testing using **INSERT INTO**.

### ✔ Joins

We tested:

* **INNER JOIN** → shows employees working on projects.
* **LEFT JOIN** → shows all employees, even without projects.
* **RIGHT JOIN** → shows all projects, even without employees.
* **FULL JOIN** → shows all employees & projects with or without assignments.

### ✔ Index

Example:

```sql
CREATE INDEX idx_emp_email ON Employees(email);
```

### ✔ View

Example:

```sql
CREATE VIEW EmployeeProjectDetails AS
SELECT e.first_name, e.last_name, p.project_name, a.role
FROM Employees e
INNER JOIN Assignments a ON e.emp_id = a.emp_id
INNER JOIN Projects p ON a.project_id = p.project_id;
```

---

## 📊 Results

* The database schema is **normalized** and supports many-to-many employee-project relationships.
* **Joins** allow flexible data queries across multiple tables.
* **Indexes** improve performance for searches (e.g., by email).
* **Views** simplify repeated queries by providing a logical “shortcut” to complex joins.

---

## ✅ How to Run

1. Copy all `CREATE TABLE` queries into your SQL environment.
2. Insert the sample data.
3. Run the join queries to test relationships.
4. Create the index and view as shown.
5. Use the view (`SELECT * FROM EmployeeProjectDetails;`) to see summarized results.

---

