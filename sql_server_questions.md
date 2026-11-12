# SQL Server Interview Questions for Python Developers

This guide covers common SQL Server interview topics, from basic queries to
database access from Python.

## 1. SQL Server fundamentals

### 1. What is SQL Server?

SQL Server is a relational database management system (RDBMS) developed by
Microsoft. It stores and manages data in tables made up of rows and columns.

### 2. What is the difference between SQL and SQL Server?

- **SQL** is a language used to work with relational databases.
- **SQL Server** is Microsoft's database management system, which uses SQL and
  its Transact-SQL (T-SQL) dialect.

### 3. What are the main types of SQL commands?

| Category | Examples | Purpose |
| --- | --- | --- |
| DDL | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Define database objects |
| DML | `INSERT`, `UPDATE`, `DELETE` | Modify data |
| DQL | `SELECT` | Retrieve data |
| DCL | `GRANT`, `REVOKE` | Manage permissions |
| TCL | `COMMIT`, `ROLLBACK` | Manage transactions |

### 4. What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?

| `DELETE` | `TRUNCATE` | `DROP` |
| --- | --- | --- |
| Removes selected rows, or all rows if no `WHERE` is used | Removes all rows | Removes the table itself |
| Supports a `WHERE` clause | Does not support a `WHERE` clause | Does not support a `WHERE` clause |
| Keeps the table structure | Keeps the table structure | Removes the table structure |
| Can be rolled back within a transaction | Can be rolled back within a transaction | Can be rolled back within a transaction |

### 5. What is a primary key?

A primary key uniquely identifies each row in a table and cannot contain
`NULL`.

```sql
CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    salary DECIMAL(10, 2)
);
```

### 6. What is a foreign key?

A foreign key links rows in one table to rows in another and enforces
referential integrity.

```sql
CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(100)
);

CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
);
```

### 7. What is the difference between a primary key and a unique constraint?

- A **primary key** uniquely identifies each row and does not allow `NULL`.
- A **unique constraint** ensures that values are unique. In SQL Server, a
  single-column unique constraint allows one `NULL` value.

### 8. What is `NULL` in SQL?

`NULL` represents missing or unknown data. Use `IS NULL` to test for it, not
`= NULL`.

```sql
SELECT *
FROM Employee
WHERE salary IS NULL;
```

## 2. Query-based interview questions

Assume the following sample tables:

**Employee**

| emp_id | emp_name | salary | dept_id |
| ---: | --- | ---: | ---: |
| 1 | Rahul | 50000 | 10 |
| 2 | Priya | 60000 | 20 |
| 3 | Amit | 40000 | 10 |
| 4 | John | 80000 | 30 |
| 5 | Sneha | 60000 | 20 |
| 6 | Ravi | 30000 | 10 |

**Department**

| dept_id | dept_name |
| ---: | --- |
| 10 | Python |
| 20 | Testing |
| 30 | Data Engineering |
| 40 | HR |

### 9. How do you fetch all rows from a table?

```sql
SELECT *
FROM Employee;
```

### 10. How do you find employees earning more than 50,000?

```sql
SELECT *
FROM Employee
WHERE salary > 50000;
```

### 11. How do you find the second-highest salary?

```sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

With the sample data, the result is `60000`.

### 12. How do you find the third-highest distinct salary?

```sql
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
OFFSET 2 ROWS
FETCH NEXT 1 ROW ONLY;
```

### 13. How do you find duplicate salaries?

```sql
SELECT salary, COUNT(*) AS total
FROM Employee
GROUP BY salary
HAVING COUNT(*) > 1;
```

### 14. How do you find employees with the maximum salary?

```sql
SELECT *
FROM Employee
WHERE salary = (
    SELECT MAX(salary)
    FROM Employee
);
```

### 15. How do you find employees whose names start with `A`?

```sql
SELECT *
FROM Employee
WHERE emp_name LIKE 'A%';
```

Other `LIKE` patterns:

- `'A%'` — starts with A.
- `'%A'` — ends with A.
- `'%A%'` — contains A.
- `'_A%'` — has A as its second character.

### 16. How do you find salaries between 30,000 and 60,000?

```sql
SELECT *
FROM Employee
WHERE salary BETWEEN 30000 AND 60000;
```

`BETWEEN` includes both boundary values.

### 17. How do you count employees in each department?

```sql
SELECT dept_id, COUNT(*) AS employee_count
FROM Employee
GROUP BY dept_id;
```

### 18. How do you find the average salary?

```sql
SELECT AVG(salary) AS average_salary
FROM Employee;
```

### 19. How do you find the highest salary in each department?

```sql
SELECT dept_id, MAX(salary) AS highest_salary
FROM Employee
GROUP BY dept_id;
```

### 20. How do you find employees earning more than the average salary?

```sql
SELECT *
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

## 3. JOIN questions

### 21. What are the common types of JOIN?

| JOIN type | Result |
| --- | --- |
| `INNER JOIN` | Rows with matching values in both tables |
| `LEFT JOIN` | All rows from the left table and matching rows from the right |
| `RIGHT JOIN` | All rows from the right table and matching rows from the left |
| `FULL OUTER JOIN` | All rows from both tables, matched where possible |
| `CROSS JOIN` | Cartesian product of the two tables |

### 22. How do you fetch employee names with department names?

```sql
SELECT
    e.emp_name,
    d.dept_name
FROM Employee AS e
INNER JOIN Department AS d
    ON e.dept_id = d.dept_id;
```

### 23. What is the difference between `INNER JOIN` and `LEFT JOIN`?

- `INNER JOIN` returns only rows with a match in both tables.
- `LEFT JOIN` returns every row from the left table and matching rows from the
  right table. Right-side columns are `NULL` when there is no match.

### 24. How do you find employees without a matching department?

```sql
SELECT e.*
FROM Employee AS e
LEFT JOIN Department AS d
    ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

### 25. How do you find departments with no employees?

```sql
SELECT d.*
FROM Department AS d
LEFT JOIN Employee AS e
    ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

### 26. How do you count employees in each department, including empty departments?

```sql
SELECT
    d.dept_id,
    d.dept_name,
    COUNT(e.emp_id) AS employee_count
FROM Department AS d
LEFT JOIN Employee AS e
    ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name;
```

Use `COUNT(e.emp_id)` rather than `COUNT(*)` so that a department with no
employees has a count of zero.

## 4. `GROUP BY` and `HAVING`

### 27. What is the difference between `WHERE` and `HAVING`?

| `WHERE` | `HAVING` |
| --- | --- |
| Filters individual rows | Filters groups |
| Applied before grouping | Applied after grouping |
| Usually filters column values | Commonly filters aggregate results |

Example:

```sql
SELECT dept_id, COUNT(*) AS total
FROM Employee
WHERE salary > 30000
GROUP BY dept_id
HAVING COUNT(*) > 1;
```

### 28. How do you find departments with more than two employees?

```sql
SELECT dept_id, COUNT(*) AS total
FROM Employee
GROUP BY dept_id
HAVING COUNT(*) > 2;
```

### 29. How do you find the average salary by department?

```sql
SELECT
    dept_id,
    AVG(salary) AS average_salary
FROM Employee
GROUP BY dept_id;
```

### 30. How do you find employees earning more than their department's average?

```sql
SELECT *
FROM Employee AS e
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
    WHERE dept_id = e.dept_id
);
```

This is a **correlated subquery** because the inner query refers to the outer
query's `e.dept_id`.

## 5. Subqueries and CTEs

### 31. What is a subquery?

A subquery is a query nested inside another SQL statement.

```sql
SELECT *
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

### 32. What is a CTE?

CTE stands for **Common Table Expression**. It names a result set that can be
referenced by the statement immediately following it.

```sql
WITH HighSalary AS (
    SELECT *
    FROM Employee
    WHERE salary > 50000
)
SELECT *
FROM HighSalary;
```

### 33. What is the difference between a CTE and a subquery?

- A **CTE** gives a query a name, which can make complex statements easier to
  read. It can be referenced multiple times within the following statement.
- A **subquery** is nested directly inside another query.
- A CTE is not automatically stored or materialized as a temporary table.

### 34. How do you find the second-highest distinct salary with `DENSE_RANK()`?

```sql
WITH SalaryRank AS (
    SELECT
        emp_name,
        salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM Employee
)
SELECT *
FROM SalaryRank
WHERE salary_rank = 2;
```

### 35. How do you find one highest-paid employee per department?

```sql
WITH EmployeeRank AS (
    SELECT
        emp_name,
        dept_id,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY dept_id
            ORDER BY salary DESC, emp_id
        ) AS row_num
    FROM Employee
)
SELECT *
FROM EmployeeRank
WHERE row_num = 1;
```

`ROW_NUMBER()` selects one employee per department. If you need to return all
employees tied for the highest salary, use `RANK()` instead.

## 6. Window functions

### 36. What are window functions?

Window functions calculate values across related rows while keeping each row
in the result. Common examples include:

- `ROW_NUMBER()`
- `RANK()` and `DENSE_RANK()`
- `LEAD()` and `LAG()`
- `SUM() OVER (...)`
- `AVG() OVER (...)`

### 37. What is the difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`?

For salaries ordered from highest to lowest:

| Salary | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` |
| ---: | ---: | ---: | ---: |
| 80000 | 1 | 1 | 1 |
| 60000 | 2 | 2 | 2 |
| 60000 | 3 | 2 | 2 |
| 50000 | 4 | 4 | 3 |

- `ROW_NUMBER()` assigns a unique sequential number to each row.
- `RANK()` gives ties the same rank and leaves a gap after the tie.
- `DENSE_RANK()` gives ties the same rank without leaving a gap.

### 38. How do you find the top two distinct salaries in each department?

```sql
WITH RankedEmployees AS (
    SELECT
        *,
        DENSE_RANK() OVER (
            PARTITION BY dept_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM Employee
)
SELECT *
FROM RankedEmployees
WHERE salary_rank <= 2;
```

### 39. What is the difference between `LEAD()` and `LAG()`?

- `LEAD()` accesses a value from a following row.
- `LAG()` accesses a value from a preceding row.

```sql
SELECT
    emp_name,
    salary,
    LAG(salary) OVER (ORDER BY emp_id) AS previous_salary,
    LEAD(salary) OVER (ORDER BY emp_id) AS next_salary
FROM Employee;
```

## 7. Advanced SQL Server topics

### 40. What is an index?

An index helps SQL Server locate rows more efficiently for supported queries.
Indexes can improve reads, but they also use storage and can add overhead to
data modifications.

```sql
CREATE INDEX idx_employee_salary
ON Employee(salary);
```

### 41. What are clustered and nonclustered indexes?

- A **clustered index** defines the order of the table's data rows by its index
  key. A table can have one clustered index.
- A **nonclustered index** is a separate index structure that stores key values
  and row locators. A table can have multiple nonclustered indexes.

### 42. What is a stored procedure?

A stored procedure is a saved set of SQL statements that can be executed when
needed.

```sql
CREATE PROCEDURE GetEmployees
AS
BEGIN
    SELECT *
    FROM Employee;
END;
```

Execute it with:

```sql
EXEC GetEmployees;
```

### 43. What is a view?

A view is a virtual table defined by a query.

```sql
CREATE VIEW EmployeeDetails AS
SELECT
    e.emp_name,
    e.salary,
    d.dept_name
FROM Employee AS e
INNER JOIN Department AS d
    ON e.dept_id = d.dept_id;
```

### 44. What is a temporary table?

A temporary table stores intermediate data in SQL Server's `tempdb` database.
A local temporary table name starts with `#`.

```sql
CREATE TABLE #TempEmployee (
    emp_id INT,
    emp_name VARCHAR(100)
);

INSERT INTO #TempEmployee (emp_id, emp_name)
VALUES (1, 'Rahul');

SELECT *
FROM #TempEmployee;
```

### 45. What is a transaction?

A transaction treats a group of database operations as one logical unit of
work.

```sql
BEGIN TRANSACTION;

UPDATE Employee
SET salary = 55000
WHERE emp_id = 1;

COMMIT;
```

Use `ROLLBACK` instead of `COMMIT` to undo the transaction before it is
committed:

```sql
ROLLBACK;
```

### 46. What are the ACID properties?

| Property | Meaning |
| --- | --- |
| Atomicity | All operations succeed, or none do |
| Consistency | A transaction preserves database rules and constraints |
| Isolation | Concurrent transactions interact according to the isolation level |
| Durability | Committed changes persist |

## 8. SQL Server with Python

### 47. How do you connect Python to SQL Server?

The `pyodbc` package can connect to SQL Server through an installed ODBC
driver.

```python
import pyodbc

connection = pyodbc.connect(
    "DRIVER={ODBC Driver 18 for SQL Server};"
    "SERVER=localhost;"
    "DATABASE=CompanyDB;"
    "UID=your_username;"
    "PWD=your_password;"
    "Encrypt=yes;"
    "TrustServerCertificate=yes;"
)

cursor = connection.cursor()
cursor.execute("SELECT * FROM Employee")
rows = cursor.fetchall()

for row in rows:
    print(row)

cursor.close()
connection.close()
```

For production, store credentials securely and validate the server certificate.
`TrustServerCertificate=yes` is generally intended for development or
controlled environments, not as a substitute for certificate validation.

### 48. How do you insert data from Python into SQL Server?

Use parameterized queries instead of building SQL with string concatenation.

```python
query = """
    INSERT INTO Employee (emp_id, emp_name, salary, dept_id)
    VALUES (?, ?, ?, ?)
"""
data = (7, "Kiran", 45000, 10)

cursor.execute(query, data)
connection.commit()
```

### 49. What is SQL injection, and how do you prevent it?

SQL injection occurs when untrusted input changes the intended meaning of a
SQL query.

**Unsafe:**

```python
query = f"SELECT * FROM Employee WHERE emp_name = '{name}'"
cursor.execute(query)
```

**Safe:**

```python
query = "SELECT * FROM Employee WHERE emp_name = ?"
cursor.execute(query, (name,))
```

Use parameterized queries rather than concatenating or interpolating user
input into SQL statements.

### 50. How do you fetch SQL Server data into a Pandas DataFrame?

```python
import pandas as pd

query = "SELECT * FROM Employee"
dataframe = pd.read_sql(query, connection)
print(dataframe)
```

### 51. How do you handle database errors in Python?

```python
import pyodbc

cursor = connection.cursor()

try:
    cursor.execute(
        "INSERT INTO Employee VALUES (?, ?, ?, ?)",
        (8, "Arun", 50000, 10),
    )
    connection.commit()
except pyodbc.Error as error:
    connection.rollback()
    print("Database error:", error)
finally:
    cursor.close()
    connection.close()
```

### 52. How do you insert multiple records efficiently?

Use `executemany()` to submit multiple parameter sets. With supported `pyodbc`
drivers, `fast_executemany` may improve bulk-insert performance.

```python
data = [
    (9, "Ravi", 40000, 10),
    (10, "John", 60000, 20),
    (11, "Priya", 70000, 30),
]

query = """
    INSERT INTO Employee (emp_id, emp_name, salary, dept_id)
    VALUES (?, ?, ?, ?)
"""

cursor.fast_executemany = True
cursor.executemany(query, data)
connection.commit()
```

## 9. SQL questions to practise

| No. | Interview question | Difficulty |
| ---: | --- | --- |
| 1 | Find the second-highest salary | Easy |
| 2 | Find duplicate records | Easy |
| 3 | Find employees without a matching department | Medium |
| 4 | Find the highest salary in each department | Medium |
| 5 | Find the top three salaries by department | Medium |
| 6 | Find employees earning above the average salary | Medium |
| 7 | Find the nth-highest salary | Medium |
| 8 | Delete duplicate records | Medium |
| 9 | Find consecutive login dates | Hard |
| 10 | Find employees with the same salary | Medium |
| 11 | Find the difference between current and previous salary | Hard |
| 12 | Find departments with no employees | Medium |
| 13 | Find the latest record for each employee | Hard |
| 14 | Calculate a running total | Hard |
| 15 | Find gaps in sequential IDs | Hard |

## 10. Quick practice question

**Question:** Which query returns the second-highest salary from `Employee`?

1. `SELECT MAX(salary) FROM Employee;`
2. `SELECT MAX(salary) FROM Employee WHERE salary < (SELECT MAX(salary) FROM Employee);`
3. `SELECT MIN(salary) FROM Employee;`

**Answer: 2.** It finds the maximum salary that is lower than the overall
maximum. This returns the second-highest **distinct** salary.

For interview preparation, prioritize JOINs, `GROUP BY`, subqueries, CTEs, and
window functions. These topics are especially useful for Python backend and
data-oriented roles.
