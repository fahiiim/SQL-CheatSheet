# SQL Problem Solving Cheat Sheet

A practical SQL reference for HackerRank, LeetCode, interviews, and general problem solving.

This guide is organized from basic to advanced and hard-level SQL concepts. Most examples use the following sample tables:

```sql
-- employees(id, name, salary, department_id, manager_id, hire_date, email, status)
-- departments(id, dept_name)
-- orders(id, user_id, order_date, amount, status)
-- logins(user_id, login_date)
-- events(user_id, event_time)
```

---

## Table of Contents

1. [SQL Execution Order](#sql-execution-order)
2. [Basic SELECT Queries](#basic-select-queries)
3. [WHERE and Filtering](#where-and-filtering)
4. [NULL Handling](#null-handling)
5. [ORDER BY, LIMIT, and OFFSET](#order-by-limit-and-offset)
6. [CASE Expressions](#case-expressions)
7. [Aggregate Functions](#aggregate-functions)
8. [GROUP BY and HAVING](#group-by-and-having)
9. [Joins](#joins)
10. [Set Operations](#set-operations)
11. [Subqueries](#subqueries)
12. [Common Table Expressions](#common-table-expressions)
13. [String Functions](#string-functions)
14. [Date and Time Functions](#date-and-time-functions)
15. [Numeric Functions and Casting](#numeric-functions-and-casting)
16. [Window Functions](#window-functions)
17. [Advanced Aggregation](#advanced-aggregation)
18. [Common LeetCode and HackerRank Patterns](#common-leetcode-and-hackerrank-patterns)
19. [Hard-Level SQL Patterns](#hard-level-sql-patterns)
20. [DDL, DML, Constraints, and Indexes](#ddl-dml-constraints-and-indexes)
21. [Transactions and Views](#transactions-and-views)
22. [Performance Tips](#performance-tips)
23. [Common Mistakes](#common-mistakes)
24. [Database Syntax Differences](#database-syntax-differences)
25. [Reusable Query Templates](#reusable-query-templates)
26. [Suggested Repo Structure](#suggested-repo-structure)

---

## SQL Execution Order

SQL is not executed in the same order it is written.

Logical execution order:

```text
FROM / JOIN
WHERE
GROUP BY
HAVING
SELECT
DISTINCT
ORDER BY
LIMIT / OFFSET
```

Important consequence:

Column aliases created in SELECT usually cannot be used in WHERE.

Incorrect:

```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 100000;
```

Correct:

```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 100000;
```

Or use a CTE:

```sql
WITH employee_cte AS (
    SELECT id, salary * 12 AS annual_salary
    FROM employees
)
SELECT *
FROM employee_cte
WHERE annual_salary > 100000;
```

---

## Basic SELECT Queries

Select all columns:

```sql
SELECT *
FROM employees;
```

Select specific columns:

```sql
SELECT id, name, salary
FROM employees;
```

Use aliases:

```sql
SELECT id AS employee_id,
       name AS employee_name,
       salary AS monthly_salary
FROM employees;
```

Use expressions:

```sql
SELECT id,
       name,
       salary,
       salary * 12 AS annual_salary,
       salary + 1000 AS salary_with_bonus
FROM employees;
```

Remove duplicate rows:

```sql
SELECT DISTINCT department_id
FROM employees;
```

Distinct on multiple columns:

```sql
SELECT DISTINCT department_id, status
FROM employees;
```

---

## WHERE and Filtering

Basic comparisons:

```sql
SELECT *
FROM employees
WHERE salary = 50000;
```

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

```sql
SELECT *
FROM employees
WHERE salary >= 50000;
```

```sql
SELECT *
FROM employees
WHERE salary < 50000;
```

```sql
SELECT *
FROM employees
WHERE salary <= 50000;
```

```sql
SELECT *
FROM employees
WHERE salary <> 50000;
```

Use AND, OR, NOT:

```sql
SELECT *
FROM employees
WHERE department_id = 1
  AND salary > 50000;
```

```sql
SELECT *
FROM employees
WHERE department_id = 1
   OR department_id = 2;
```

```sql
SELECT *
FROM employees
WHERE NOT department_id = 1;
```

Use parentheses for clarity:

```sql
SELECT *
FROM employees
WHERE (department_id = 1 OR department_id = 2)
  AND salary > 50000;
```

BETWEEN:

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 80000;
```

IN:

```sql
SELECT *
FROM employees
WHERE department_id IN (1, 2, 3);
```

NOT IN:

```sql
SELECT *
FROM employees
WHERE department_id NOT IN (1, 2);
```

LIKE:

```sql
SELECT *
FROM employees
WHERE name LIKE 'A%';
```

```sql
SELECT *
FROM employees
WHERE name LIKE '%a%';
```

```sql
SELECT *
FROM employees
WHERE name LIKE '_ohn';
```

NOT LIKE:

```sql
SELECT *
FROM employees
WHERE name NOT LIKE '%test%';
```

Escape special characters:

```sql
SELECT *
FROM employees
WHERE name LIKE '%!_%' ESCAPE '!';
```

---

## NULL Handling

Never compare NULL with equal sign.

Incorrect:

```sql
SELECT *
FROM employees
WHERE manager_id = NULL;
```

Correct:

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

```sql
SELECT *
FROM employees
WHERE manager_id IS NOT NULL;
```

COALESCE returns the first non-null value:

```sql
SELECT id,
       name,
       COALESCE(manager_id, 0) AS manager_id_or_zero
FROM employees;
```

NULLIF returns NULL when both values are equal:

```sql
SELECT amount / NULLIF(quantity, 0) AS unit_price
FROM orders;
```

---

## ORDER BY, LIMIT, and OFFSET

Order ascending:

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

Order descending:

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

Order by multiple columns:

```sql
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
```

Order by expression:

```sql
SELECT id, name, salary
FROM employees
ORDER BY salary * 12 DESC;
```

Limit results:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 10;
```

Skip and take:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 10 OFFSET 10;
```

SQL Server style:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
OFFSET 0 ROWS
FETCH FIRST 10 ROWS ONLY;
```

Put NULLs last in a portable way:

```sql
SELECT *
FROM employees
ORDER BY CASE WHEN manager_id IS NULL THEN 1 ELSE 0 END,
         manager_id;
```

---

## CASE Expressions

Simple CASE:

```sql
SELECT id,
       name,
       status,
       CASE status
            WHEN 'active' THEN 'Active Employee'
            WHEN 'inactive' THEN 'Inactive Employee'
            ELSE 'Unknown'
       END AS status_label
FROM employees;
```

Searched CASE:

```sql
SELECT id,
       name,
       salary,
       CASE
            WHEN salary < 30000 THEN 'Low'
            WHEN salary BETWEEN 30000 AND 70000 THEN 'Medium'
            ELSE 'High'
       END AS salary_band
FROM employees;
```

CASE with aggregation:

```sql
SELECT department_id,
       SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) AS active_count,
       SUM(CASE WHEN status = 'inactive' THEN 1 ELSE 0 END) AS inactive_count
FROM employees
GROUP BY department_id;
```

CASE in ORDER BY:

```sql
SELECT id, name, status
FROM employees
ORDER BY CASE status
              WHEN 'active' THEN 1
              WHEN 'on_leave' THEN 2
              WHEN 'inactive' THEN 3
              ELSE 4
         END;
```

---

## Aggregate Functions

Count rows:

```sql
SELECT COUNT(*)
FROM employees;
```

Count non-null values:

```sql
SELECT COUNT(manager_id)
FROM employees;
```

Count distinct values:

```sql
SELECT COUNT(DISTINCT department_id)
FROM employees;
```

Sum:

```sql
SELECT SUM(salary)
FROM employees;
```

Average:

```sql
SELECT AVG(salary)
FROM employees;
```

Rounded average:

```sql
SELECT ROUND(AVG(salary), 2) AS avg_salary
FROM employees;
```

Minimum and maximum:

```sql
SELECT MIN(salary), MAX(salary)
FROM employees;
```

Multiple aggregates:

```sql
SELECT department_id,
       COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       MIN(salary) AS min_salary,
       MAX(salary) AS max_salary,
       SUM(salary) AS total_salary
FROM employees
GROUP BY department_id;
```

---

## GROUP BY and HAVING

Basic GROUP BY:

```sql
SELECT department_id,
       COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

Group by multiple columns:

```sql
SELECT department_id,
       status,
       COUNT(*) AS employee_count
FROM employees
GROUP BY department_id, status;
```

HAVING filters after aggregation:

```sql
SELECT department_id,
       COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

```sql
SELECT department_id,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

WHERE filters rows before grouping. HAVING filters groups after aggregation.

Incorrect:

```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
WHERE AVG(salary) > 50000
GROUP BY department_id;
```

Correct:

```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

---

## Joins

### INNER JOIN

Returns only matching rows.

```sql
SELECT e.name,
       d.dept_name
FROM employees e
INNER JOIN departments d
  ON e.department_id = d.id;
```

Same using JOIN:

```sql
SELECT e.name,
       d.dept_name
FROM employees e
JOIN departments d
  ON e.department_id = d.id;
```

### LEFT JOIN

Returns all rows from the left table and matching rows from the right table.

```sql
SELECT e.name,
       d.dept_name
FROM employees e
LEFT JOIN departments d
  ON e.department_id = d.id;
```

Find employees without a valid department:

```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d
  ON e.department_id = d.id
WHERE d.id IS NULL;
```

### RIGHT JOIN

Returns all rows from the right table.

```sql
SELECT e.name,
       d.dept_name
FROM employees e
RIGHT JOIN departments d
  ON e.department_id = d.id;
```

### FULL OUTER JOIN

PostgreSQL and SQL Server:

```sql
SELECT e.name,
       d.dept_name
FROM employees e
FULL OUTER JOIN departments d
  ON e.department_id = d.id;
```

MySQL alternative:

```sql
SELECT e.name,
       d.dept_name
FROM employees e
LEFT JOIN departments d
  ON e.department_id = d.id

UNION

SELECT e.name,
       d.dept_name
FROM employees e
RIGHT JOIN departments d
  ON e.department_id = d.id;
```

### CROSS JOIN

Returns cartesian product.

```sql
SELECT e.name,
       d.dept_name
FROM employees e
CROSS JOIN departments d;
```

### SELF JOIN

Join a table to itself.

Employees with managers:

```sql
SELECT e.name AS employee,
       m.name AS manager
FROM employees e
LEFT JOIN employees m
  ON e.manager_id = m.id;
```

Employees earning more than their manager:

```sql
SELECT e.name AS employee,
       e.salary AS employee_salary,
       m.salary AS manager_salary
FROM employees e
JOIN employees m
  ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

---

## Set Operations

UNION removes duplicates:

```sql
SELECT city
FROM customers

UNION

SELECT city
FROM suppliers;
```

UNION ALL keeps duplicates and is faster:

```sql
SELECT city
FROM customers

UNION ALL

SELECT city
FROM suppliers;
```

INTERSECT in PostgreSQL and SQL Server:

```sql
SELECT city
FROM customers

INTERSECT

SELECT city
FROM suppliers;
```

MySQL alternative:

```sql
SELECT DISTINCT city
FROM customers
WHERE city IN (
    SELECT city
    FROM suppliers
);
```

EXCEPT in PostgreSQL and SQL Server:

```sql
SELECT city
FROM customers

EXCEPT

SELECT city
FROM suppliers;
```

MySQL alternative:

```sql
SELECT DISTINCT city
FROM customers
WHERE city NOT IN (
    SELECT city
    FROM suppliers
);
```

Safer NOT EXISTS version:

```sql
SELECT c.city
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM suppliers s
    WHERE s.city = c.city
);
```

---

## Subqueries

Scalar subquery returns one value:

```sql
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Subquery in FROM clause:

```sql
SELECT dept_id,
       avg_salary
FROM (
    SELECT department_id AS dept_id,
           AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) dept_stats
WHERE avg_salary > 50000;
```

Subquery in SELECT:

```sql
SELECT e.name,
       e.salary,
       (
           SELECT MAX(e2.salary)
           FROM employees e2
           WHERE e2.department_id = e.department_id
       ) AS max_department_salary
FROM employees e;
```

Correlated subquery:

```sql
SELECT e.name,
       e.salary
FROM employees e
WHERE e.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

EXISTS:

```sql
SELECT *
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = e.id
);
```

NOT EXISTS:

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = e.id
);
```

---

## Common Table Expressions

Simple CTE:

```sql
WITH dept_stats AS (
    SELECT department_id,
           AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
)
SELECT e.name,
       e.salary,
       d.avg_salary
FROM employees e
JOIN dept_stats d
  ON e.department_id = d.department_id
WHERE e.salary > d.avg_salary;
```

Multiple CTEs:

```sql
WITH dept_stats AS (
    SELECT department_id,
           AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
),
high_paid AS (
    SELECT e.*
    FROM employees e
    JOIN dept_stats d
      ON e.department_id = d.department_id
    WHERE e.salary > d.avg_salary
)
SELECT *
FROM high_paid
ORDER BY salary DESC;
```

Recursive CTE for numbers:

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS n

    UNION ALL

    SELECT n + 1
    FROM numbers
    WHERE n < 10
)
SELECT *
FROM numbers;
```

Employee hierarchy:

```sql
WITH RECURSIVE employee_tree AS (
    SELECT id,
           name,
           manager_id,
           1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id,
           e.name,
           e.manager_id,
           t.level + 1
    FROM employees e
    JOIN employee_tree t
      ON e.manager_id = t.id
)
SELECT *
FROM employee_tree;
```

Date series in PostgreSQL:

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2024-01-01' AS d

    UNION ALL

    SELECT d + INTERVAL '1 day'
    FROM dates
    WHERE d < DATE '2024-01-31'
)
SELECT d
FROM dates;
```

Date series in MySQL:

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2024-01-01' AS d

    UNION ALL

    SELECT DATE_ADD(d, INTERVAL 1 DAY)
    FROM dates
    WHERE d < DATE '2024-01-31'
)
SELECT d
FROM dates;
```

---

## String Functions

Concatenate:

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM users;
```

PostgreSQL also supports:

```sql
SELECT first_name || ' ' || last_name AS full_name
FROM users;
```

Length:

```sql
SELECT LENGTH(name)
FROM employees;
```

MySQL character length:

```sql
SELECT CHAR_LENGTH(name)
FROM employees;
```

Upper and lower:

```sql
SELECT UPPER(name),
       LOWER(email)
FROM employees;
```

Trim:

```sql
SELECT TRIM('   sql   ') AS trimmed;
```

Substring:

```sql
SELECT SUBSTRING(name, 1, 3)
FROM employees;
```

Replace:

```sql
SELECT REPLACE(name, ' ', '-') AS dash_name
FROM employees;
```

Left and right:

```sql
SELECT LEFT(name, 3),
       RIGHT(name, 2)
FROM employees;
```

String aggregation in MySQL:

```sql
SELECT department_id,
       GROUP_CONCAT(name ORDER BY name SEPARATOR ', ') AS employee_names
FROM employees
GROUP BY department_id;
```

String aggregation in PostgreSQL:

```sql
SELECT department_id,
       STRING_AGG(name, ', ' ORDER BY name) AS employee_names
FROM employees
GROUP BY department_id;
```

---

## Date and Time Functions

Current date and time:

```sql
SELECT CURRENT_DATE;
SELECT CURRENT_TIMESTAMP;
```

MySQL:

```sql
SELECT CURDATE();
SELECT NOW();
```

PostgreSQL:

```sql
SELECT NOW();
```

Extract year:

```sql
SELECT EXTRACT(YEAR FROM hire_date) AS hire_year
FROM employees;
```

MySQL:

```sql
SELECT YEAR(hire_date) AS hire_year
FROM employees;
```

Date addition:

PostgreSQL:

```sql
SELECT hire_date + INTERVAL '1 month'
FROM employees;
```

MySQL:

```sql
SELECT DATE_ADD(hire_date, INTERVAL 1 MONTH)
FROM employees;
```

SQL Server:

```sql
SELECT DATEADD(month, 1, hire_date)
FROM employees;
```

Date difference:

MySQL:

```sql
SELECT DATEDIFF(CURRENT_DATE, hire_date) AS days_since_hire
FROM employees;
```

PostgreSQL:

```sql
SELECT CURRENT_DATE - hire_date AS days_since_hire
FROM employees;
```

SQL Server:

```sql
SELECT DATEDIFF(day, hire_date, CURRENT_TIMESTAMP) AS days_since_hire
FROM employees;
```

Date formatting:

MySQL:

```sql
SELECT DATE_FORMAT(hire_date, '%Y-%m') AS hire_month
FROM employees;
```

PostgreSQL:

```sql
SELECT TO_CHAR(hire_date, 'YYYY-MM') AS hire_month
FROM employees;
```

SQL Server:

```sql
SELECT FORMAT(hire_date, 'yyyy-MM') AS hire_month
FROM employees;
```

Truncate date to month:

PostgreSQL:

```sql
SELECT DATE_TRUNC('month', order_date) AS order_month
FROM orders;
```

MySQL:

```sql
SELECT DATE_FORMAT(order_date, '%Y-%m-01') AS order_month
FROM orders;
```

---

## Numeric Functions and Casting

Round:

```sql
SELECT ROUND(salary, 2)
FROM employees;
```

Floor and ceiling:

```sql
SELECT FLOOR(salary),
       CEIL(salary)
FROM employees;
```

SQL Server uses:

```sql
SELECT CEILING(salary);
```

Absolute value:

```sql
SELECT ABS(salary - 50000)
FROM employees;
```

Modulus:

```sql
SELECT MOD(id, 2)
FROM employees;
```

SQL Server:

```sql
SELECT id % 2
FROM employees;
```

Cast:

```sql
SELECT CAST(id AS VARCHAR(10))
FROM employees;
```

```sql
SELECT CAST('2024-01-01' AS DATE);
```

```sql
SELECT CAST(salary AS DECIMAL(12, 2))
FROM employees;
```

Safe division:

```sql
SELECT numerator * 1.0 / NULLIF(denominator, 0) AS ratio
FROM stats;
```

Percentage:

```sql
SELECT ROUND(
           100.0 * SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END)
           / NULLIF(COUNT(*), 0),
           2
       ) AS active_percentage
FROM employees;
```

---

## Window Functions

Window functions do not collapse rows like GROUP BY.

Average salary by department while keeping employee rows:

```sql
SELECT name,
       department_id,
       salary,
       AVG(salary) OVER (PARTITION BY department_id) AS dept_avg_salary
FROM employees;
```

Total amount over all orders:

```sql
SELECT order_date,
       amount,
       SUM(amount) OVER () AS total_amount
FROM orders;
```

Running total:

```sql
SELECT order_date,
       amount,
       SUM(amount) OVER (
           ORDER BY order_date
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders;
```

Running total by user:

```sql
SELECT user_id,
       order_date,
       amount,
       SUM(amount) OVER (
           PARTITION BY user_id
           ORDER BY order_date
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS user_running_total
FROM orders;
```

Moving average:

```sql
SELECT order_date,
       amount,
       AVG(amount) OVER (
           ORDER BY order_date
           ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
       ) AS moving_avg_7_rows
FROM orders;
```

ROW_NUMBER:

```sql
SELECT name,
       salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
FROM employees;
```

Partitioned ROW_NUMBER:

```sql
SELECT name,
       department_id,
       salary,
       ROW_NUMBER() OVER (
           PARTITION BY department_id
           ORDER BY salary DESC
       ) AS dept_rank
FROM employees;
```

RANK:

```sql
SELECT name,
       salary,
       RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```

DENSE_RANK:

```sql
SELECT name,
       salary,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```

NTILE:

```sql
SELECT name,
       salary,
       NTILE(4) OVER (ORDER BY salary DESC) AS salary_quartile
FROM employees;
```

LAG:

```sql
SELECT order_date,
       amount,
       LAG(amount) OVER (ORDER BY order_date) AS previous_amount
FROM orders;
```

LEAD:

```sql
SELECT order_date,
       amount,
       LEAD(amount) OVER (ORDER BY order_date) AS next_amount
FROM orders;
```

Difference from previous row:

```sql
SELECT order_date,
       amount,
       amount - LAG(amount) OVER (ORDER BY order_date) AS diff_from_previous
FROM orders;
```

FIRST_VALUE:

```sql
SELECT department_id,
       name,
       salary,
       FIRST_VALUE(name) OVER (
           PARTITION BY department_id
           ORDER BY salary DESC
       ) AS highest_paid_employee
FROM employees;
```

LAST_VALUE usually needs a full frame:

```sql
SELECT department_id,
       name,
       salary,
       LAST_VALUE(name) OVER (
           PARTITION BY department_id
           ORDER BY salary DESC
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS lowest_paid_employee
FROM employees;
```

---

## Advanced Aggregation

ROLLUP:

```sql
SELECT department_id,
       status,
       COUNT(*) AS employee_count
FROM employees
GROUP BY ROLLUP(department_id, status);
```

CUBE:

```sql
SELECT department_id,
       status,
       COUNT(*) AS employee_count
FROM employees
GROUP BY CUBE(department_id, status);
```

GROUPING SETS:

```sql
SELECT department_id,
       status,
       COUNT(*) AS employee_count
FROM employees
GROUP BY GROUPING SETS (
    (department_id, status),
    (department_id),
    (status),
    ()
);
```

PostgreSQL FILTER clause:

```sql
SELECT department_id,
       COUNT(*) FILTER (WHERE status = 'active') AS active_count,
       COUNT(*) FILTER (WHERE status = 'inactive') AS inactive_count
FROM employees
GROUP BY department_id;
```

Portable version:

```sql
SELECT department_id,
       SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) AS active_count,
       SUM(CASE WHEN status = 'inactive' THEN 1 ELSE 0 END) AS inactive_count
FROM employees
GROUP BY department_id;
```

---

## Common LeetCode and HackerRank Patterns

Second highest salary:

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

Alternative:

```sql
SELECT DISTINCT salary AS SecondHighestSalary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

Safe version returning NULL if absent:

```sql
SELECT (
    SELECT DISTINCT salary
    FROM employees
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

Nth highest salary:

```sql
WITH ranked AS (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT salary
FROM ranked
WHERE rnk = 3;
```

Duplicate emails:

```sql
SELECT email
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;
```

Delete duplicate emails and keep smallest id in MySQL:

```sql
DELETE e1
FROM employees e1
JOIN employees e2
  ON e1.email = e2.email
 AND e1.id > e2.id;
```

Delete duplicate emails in PostgreSQL:

```sql
DELETE FROM employees
WHERE id IN (
    SELECT id
    FROM (
        SELECT id,
               ROW_NUMBER() OVER (
                   PARTITION BY email
                   ORDER BY id
               ) AS rn
        FROM employees
    ) ranked
    WHERE rn > 1
);
```

Top 3 salaries per department:

```sql
WITH ranked AS (
    SELECT id,
           name,
           department_id,
           salary,
           DENSE_RANK() OVER (
               PARTITION BY department_id
               ORDER BY salary DESC
           ) AS salary_rank
    FROM employees
)
SELECT department_id,
       name,
       salary
FROM ranked
WHERE salary_rank <= 3
ORDER BY department_id, salary DESC;
```

Highest salary in each department:

```sql
SELECT department_id,
       MAX(salary) AS max_salary
FROM employees
GROUP BY department_id;
```

Employees with highest salary per department:

```sql
WITH ranked AS (
    SELECT name,
           department_id,
           salary,
           RANK() OVER (
               PARTITION BY department_id
               ORDER BY salary DESC
           ) AS rnk
    FROM employees
)
SELECT name,
       department_id,
       salary
FROM ranked
WHERE rnk = 1;
```

Employees who never placed orders:

```sql
SELECT e.id,
       e.name
FROM employees e
LEFT JOIN orders o
  ON e.id = o.user_id
WHERE o.id IS NULL;
```

Or:

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = e.id
);
```

Employees who placed at least one order:

```sql
SELECT e.*
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = e.id
);
```

Count active and inactive employees by department:

```sql
SELECT department_id,
       SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) AS active_count,
       SUM(CASE WHEN status = 'inactive' THEN 1 ELSE 0 END) AS inactive_count
FROM employees
GROUP BY department_id;
```

First order per user:

```sql
WITH ranked_orders AS (
    SELECT user_id,
           order_date,
           amount,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY order_date, id
           ) AS rn
    FROM orders
)
SELECT user_id,
       order_date,
       amount
FROM ranked_orders
WHERE rn = 1;
```

Latest order per user:

```sql
WITH ranked_orders AS (
    SELECT user_id,
           order_date,
           amount,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY order_date DESC, id DESC
           ) AS rn
    FROM orders
)
SELECT user_id,
       order_date,
       amount
FROM ranked_orders
WHERE rn = 1;
```

---

## Hard-Level SQL Patterns

Consecutive logins using gaps and islands.

PostgreSQL:

```sql
WITH numbered AS (
    SELECT user_id,
           login_date,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY login_date
           ) AS rn
    FROM logins
),
grouped AS (
    SELECT user_id,
           login_date,
           login_date - rn * INTERVAL '1 day' AS grp
    FROM numbered
)
SELECT user_id,
       MIN(login_date) AS streak_start,
       MAX(login_date) AS streak_end,
       COUNT(*) AS consecutive_days
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

MySQL:

```sql
WITH numbered AS (
    SELECT user_id,
           login_date,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY login_date
           ) AS rn
    FROM logins
),
grouped AS (
    SELECT user_id,
           login_date,
           DATE_SUB(login_date, INTERVAL rn DAY) AS grp
    FROM numbered
)
SELECT user_id,
       MIN(login_date) AS streak_start,
       MAX(login_date) AS streak_end,
       COUNT(*) AS consecutive_days
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

Sessionization.

PostgreSQL:

```sql
WITH lagged AS (
    SELECT user_id,
           event_time,
           LAG(event_time) OVER (
               PARTITION BY user_id
               ORDER BY event_time
           ) AS previous_event_time
    FROM events
),
flagged AS (
    SELECT user_id,
           event_time,
           CASE
               WHEN previous_event_time IS NULL THEN 1
               WHEN event_time - previous_event_time > INTERVAL '30 minutes' THEN 1
               ELSE 0
           END AS is_new_session
    FROM lagged
)
SELECT user_id,
       event_time,
       SUM(is_new_session) OVER (
           PARTITION BY user_id
           ORDER BY event_time
       ) AS session_id
FROM flagged;
```

Median salary in PostgreSQL:

```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary
FROM employees;
```

Portable median approach:

```sql
WITH ranked AS (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary) AS rn,
           COUNT(*) OVER () AS total_count
    FROM employees
)
SELECT AVG(salary) AS median_salary
FROM ranked
WHERE rn IN (FLOOR((total_count + 1) / 2), FLOOR((total_count + 2) / 2));
```

Cumulative percentage:

```sql
WITH ordered AS (
    SELECT id,
           amount,
           SUM(amount) OVER (
               ORDER BY amount DESC
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS cumulative_amount,
           SUM(amount) OVER () AS total_amount
    FROM orders
)
SELECT id,
       amount,
       cumulative_amount,
       ROUND(
           100.0 * cumulative_amount / NULLIF(total_amount, 0),
           2
       ) AS cumulative_percentage
FROM ordered;
```

Missing dates using calendar CTE.

PostgreSQL:

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2024-01-01' AS d

    UNION ALL

    SELECT d + INTERVAL '1 day'
    FROM dates
    WHERE d < DATE '2024-01-31'
)
SELECT dates.d AS missing_date
FROM dates
LEFT JOIN (
    SELECT DISTINCT order_date
    FROM orders
) o
  ON dates.d = o.order_date
WHERE o.order_date IS NULL;
```

MySQL:

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2024-01-01' AS d

    UNION ALL

    SELECT DATE_ADD(d, INTERVAL 1 DAY)
    FROM dates
    WHERE d < DATE '2024-01-31'
)
SELECT dates.d AS missing_date
FROM dates
LEFT JOIN (
    SELECT DISTINCT order_date
    FROM orders
) o
  ON dates.d = o.order_date
WHERE o.order_date IS NULL;
```

---

## DDL, DML, Constraints, and Indexes

Create table:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

Add column:

```sql
ALTER TABLE employees
ADD phone VARCHAR(20);
```

Drop column:

```sql
ALTER TABLE employees
DROP COLUMN phone;
```

Insert:

```sql
INSERT INTO employees (id, name, salary, department_id)
VALUES (1, 'Alice', 60000, 2);
```

Insert multiple rows:

```sql
INSERT INTO employees (id, name, salary, department_id)
VALUES
    (2, 'Bob', 50000, 1),
    (3, 'Carol', 70000, 2),
    (4, 'Dan', 45000, 3);
```

Update:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department_id = 2;
```

Delete:

```sql
DELETE FROM employees
WHERE id = 5;
```

Create index:

```sql
CREATE INDEX idx_employees_email
ON employees(email);
```

Composite index:

```sql
CREATE INDEX idx_orders_user_date
ON orders(user_id, order_date);
```

Drop index:

```sql
DROP INDEX idx_employees_email;
```

MySQL drop index:

```sql
ALTER TABLE employees
DROP INDEX idx_employees_email;
```

---

## Transactions and Views

Transaction:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Rollback:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

ROLLBACK;
```

Create view:

```sql
CREATE VIEW active_employees AS
SELECT id, name, salary
FROM employees
WHERE status = 'active';
```

Use view:

```sql
SELECT *
FROM active_employees;
```

PostgreSQL materialized view:

```sql
CREATE MATERIALIZED VIEW dept_salary_stats AS
SELECT department_id,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;
```

Refresh materialized view:

```sql
REFRESH MATERIALIZED VIEW dept_salary_stats;
```

---

## Performance Tips

Avoid functions on indexed columns in WHERE.

Less efficient:

```sql
SELECT *
FROM orders
WHERE YEAR(order_date) = 2024;
```

Better:

```sql
SELECT *
FROM orders
WHERE order_date >= DATE '2024-01-01'
  AND order_date < DATE '2025-01-01';
```

Use EXISTS instead of IN for large subqueries.

Usually better:

```sql
SELECT e.*
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = e.id
);
```

Instead of:

```sql
SELECT e.*
FROM employees e
WHERE e.id IN (
    SELECT user_id
    FROM orders
);
```

Use UNION ALL when duplicates are acceptable.

```sql
SELECT city
FROM customers

UNION ALL

SELECT city
FROM suppliers;
```

Avoid SELECT * when not needed.

```sql
SELECT id, name, salary
FROM employees;
```

Be careful with JOIN fanout.

If one order has many items, joining orders and order_items can multiply rows. Aggregate first when needed.

```sql
WITH order_totals AS (
    SELECT order_id,
           SUM(amount) AS total_amount
    FROM order_items
    GROUP BY order_id
)
SELECT o.id,
       o.order_date,
       ot.total_amount
FROM orders o
JOIN order_totals ot
  ON o.id = ot.order_id;
```

Understand COUNT differences.

```sql
SELECT COUNT(*)
FROM employees;
```

Counts all rows.

```sql
SELECT COUNT(manager_id)
FROM employees;
```

Ignores NULL manager_id values.

---

## Common Mistakes

Comparing NULL incorrectly.

Wrong:

```sql
WHERE manager_id = NULL
```

Correct:

```sql
WHERE manager_id IS NULL
```

Using aggregate in WHERE.

Wrong:

```sql
WHERE COUNT(*) > 5
```

Correct:

```sql
GROUP BY department_id
HAVING COUNT(*) > 5
```

Forgetting GROUP BY.

Wrong in strict SQL mode:

```sql
SELECT department_id, COUNT(*), name
FROM employees
GROUP BY department_id;
```

If name is not aggregated, include it in GROUP BY or aggregate it.

Using NOT IN with NULLs.

Risky:

```sql
WHERE department_id NOT IN (
    SELECT id
    FROM departments
);
```

Safer:

```sql
WHERE NOT EXISTS (
    SELECT 1
    FROM departments
    WHERE departments.id = employees.department_id
);
```

Integer division.

Wrong:

```sql
SELECT active_count / total_count AS ratio
FROM stats;
```

Better:

```sql
SELECT active_count * 1.0 / NULLIF(total_count, 0) AS ratio
FROM stats;
```

---

## Database Syntax Differences

Limiting rows.

MySQL and PostgreSQL:

```sql
SELECT *
FROM employees
LIMIT 10 OFFSET 0;
```

SQL Server:

```sql
SELECT *
FROM employees
ORDER BY id
OFFSET 0 ROWS
FETCH FIRST 10 ROWS ONLY;
```

Old SQL Server:

```sql
SELECT TOP 10 *
FROM employees;
```

Current date.

MySQL:

```sql
SELECT CURDATE(), NOW();
```

PostgreSQL:

```sql
SELECT CURRENT_DATE, NOW();
```

SQL Server:

```sql
SELECT GETDATE();
```

Null replacement.

Standard:

```sql
COALESCE(column_name, 0)
```

MySQL:

```sql
IFNULL(column_name, 0)
```

SQL Server:

```sql
ISNULL(column_name, 0)
```

Conditional expression.

Standard:

```sql
CASE WHEN salary > 50000 THEN 'High' ELSE 'Low' END
```

MySQL:

```sql
IF(salary > 50000, 'High', 'Low')
```

SQL Server:

```sql
IIF(salary > 50000, 'High', 'Low')
```

Auto-increment.

MySQL:

```sql
id INT AUTO_INCREMENT
```

PostgreSQL:

```sql
id SERIAL
```

SQL Server:

```sql
id INT IDENTITY(1,1)
```

---

## Reusable Query Templates

Basic filtering template:

```sql
SELECT columns
FROM table_name
WHERE condition
ORDER BY column
LIMIT 100;
```

Aggregation template:

```sql
SELECT group_column,
       COUNT(*) AS row_count,
       SUM(value_column) AS total_value,
       AVG(value_column) AS avg_value
FROM table_name
WHERE condition
GROUP BY group_column
HAVING COUNT(*) > 1
ORDER BY total_value DESC;
```

Join template:

```sql
SELECT a.column,
       b.column
FROM table_a a
JOIN table_b b
  ON a.id = b.a_id
WHERE condition;
```

CTE template:

```sql
WITH base AS (
    SELECT *
    FROM table_name
    WHERE condition
),
agg AS (
    SELECT group_column,
           COUNT(*) AS cnt
    FROM base
    GROUP BY group_column
)
SELECT *
FROM agg
ORDER BY cnt DESC;
```

Top N per group template:

```sql
WITH ranked AS (
    SELECT *,
           DENSE_RANK() OVER (
               PARTITION BY group_column
               ORDER BY value_column DESC
           ) AS rnk
    FROM table_name
)
SELECT *
FROM ranked
WHERE rnk <= 3;
```

Previous row comparison template:

```sql
WITH base AS (
    SELECT date_column,
           value_column,
           LAG(value_column) OVER (
               ORDER BY date_column
           ) AS previous_value
    FROM table_name
)
SELECT date_column,
       value_column,
       previous_value,
       value_column - previous_value AS difference
FROM base;
```

Running total template:

```sql
SELECT user_id,
       order_date,
       amount,
       SUM(amount) OVER (
           PARTITION BY user_id
           ORDER BY order_date
       ) AS running_total
FROM orders;
```

Duplicate detection template:

```sql
SELECT duplicate_column,
       COUNT(*) AS row_count
FROM table_name
GROUP BY duplicate_column
HAVING COUNT(*) > 1;
```

Pivot template:

```sql
SELECT group_column,
       SUM(CASE WHEN category_column = 'A' THEN 1 ELSE 0 END) AS count_a,
       SUM(CASE WHEN category_column = 'B' THEN 1 ELSE 0 END) AS count_b,
       SUM(CASE WHEN category_column = 'C' THEN 1 ELSE 0 END) AS count_c
FROM table_name
GROUP BY group_column;
```

---

## Suggested Repo Structure

```text
sql-practice/
├── README.md
├── docs/
│   ├── SQL_CHEATSHEET.md
│   ├── joins.md
│   ├── window-functions.md
│   ├── ctes.md
│   └── hard-patterns.md
├── hackerank/
│   ├── easy/
│   ├── medium/
│   └── hard/
├── leetcode/
│   ├── easy/
│   ├── medium/
│   └── hard/
└── templates/
    ├── top-n-per-group.sql
    ├── gaps-and-islands.sql
    ├── running-total.sql
    ├── duplicates.sql
    └── sessionization.sql
```

Example problem file:

```text
leetcode/hard/department-top-three-salaries.sql
```

Example content:

```sql
-- Problem: Find top 3 salaries per department

WITH ranked AS (
    SELECT department_id,
           name,
           salary,
           DENSE_RANK() OVER (
               PARTITION BY department_id
               ORDER BY salary DESC
           ) AS rnk
    FROM employees
)
SELECT department_id,
       name,
       salary
FROM ranked
WHERE rnk <= 3;
```

---

## Final Revision Checklist

Before solving SQL problems, remember these core clauses:

```sql
SELECT
FROM
JOIN
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT / OFFSET
```

Important advanced functions:

```sql
ROW_NUMBER()
RANK()
DENSE_RANK()
LAG()
LEAD()
SUM() OVER()
AVG() OVER()
COUNT() OVER()
FIRST_VALUE()
LAST_VALUE()
NTILE()
```

Common hard patterns:

```text
Top N per group
Running total
Moving average
Previous and next row comparison
Consecutive events
Gaps and islands
Duplicate detection and removal
Median and percentile
Pivot using CASE
Multi-step CTE logic
```
