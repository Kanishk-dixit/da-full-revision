# SQL Interview Questions & Answers

## Basic SQL Queries

### Q1: What is the difference between WHERE and HAVING?
**Answer:**
- **WHERE**: Filters rows before grouping (used with individual rows)
- **HAVING**: Filters groups after GROUP BY (used with aggregate functions)

```sql
-- WHERE example
SELECT * FROM employees WHERE salary > 50000;

-- HAVING example
SELECT department, AVG(salary) 
FROM employees 
GROUP BY department 
HAVING AVG(salary) > 60000;
```

### Q2: Explain different types of JOINs
**Answer:**
- **INNER JOIN**: Returns matching rows from both tables
- **LEFT JOIN**: All rows from left table + matching from right
- **RIGHT JOIN**: All rows from right table + matching from left
- **FULL OUTER JOIN**: All rows from both tables
- **CROSS JOIN**: Cartesian product of both tables

```sql
-- INNER JOIN
SELECT e.name, d.department_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- LEFT JOIN
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
```

### Q3: What is the difference between UNION and UNION ALL?
**Answer:**
- **UNION**: Combines results and removes duplicates (slower)
- **UNION ALL**: Combines results keeping duplicates (faster)

```sql
-- UNION (removes duplicates)
SELECT city FROM customers
UNION
SELECT city FROM suppliers;

-- UNION ALL (keeps duplicates)
SELECT city FROM customers
UNION ALL
SELECT city FROM suppliers;
```

## Intermediate SQL

### Q4: Find the Nth highest salary
```sql
-- Method 1: Using LIMIT and OFFSET
SELECT DISTINCT salary 
FROM employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET N-1;

-- Method 2: Using subquery
SELECT MAX(salary) 
FROM employees 
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 3: Using DENSE_RANK (for 2nd highest)
SELECT salary 
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rank
    FROM employees
) ranked
WHERE rank = 2;
```

### Q5: Find duplicate records
```sql
-- Find duplicate emails
SELECT email, COUNT(*) as count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Get all duplicate records with details
SELECT *
FROM users
WHERE email IN (
    SELECT email
    FROM users
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

### Q6: Calculate running total
```sql
SELECT 
    date,
    sales,
    SUM(sales) OVER (ORDER BY date) as running_total
FROM daily_sales
ORDER BY date;
```

### Q7: Find customers who never ordered
```sql
-- Method 1: LEFT JOIN
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- Method 2: NOT IN
SELECT customer_id, name
FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);

-- Method 3: NOT EXISTS
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

## Advanced SQL

### Q8: Calculate month-over-month growth
```sql
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', order_date) as month,
        SUM(amount) as total_sales
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT 
    month,
    total_sales,
    LAG(total_sales) OVER (ORDER BY month) as prev_month_sales,
    ROUND(
        (total_sales - LAG(total_sales) OVER (ORDER BY month)) * 100.0 / 
        LAG(total_sales) OVER (ORDER BY month), 2
    ) as growth_percentage
FROM monthly_sales;
```

### Q9: Find top 3 products per category
```sql
WITH ranked_products AS (
    SELECT 
        category,
        product_name,
        sales,
        ROW_NUMBER() OVER (PARTITION BY category ORDER BY sales DESC) as rank
    FROM products
)
SELECT category, product_name, sales
FROM ranked_products
WHERE rank <= 3;
```

### Q10: Calculate retention rate
```sql
WITH first_purchase AS (
    SELECT 
        customer_id,
        MIN(order_date) as first_order_date
    FROM orders
    GROUP BY customer_id
),
repeat_purchase AS (
    SELECT 
        o.customer_id,
        COUNT(*) as order_count
    FROM orders o
    JOIN first_purchase fp ON o.customer_id = fp.customer_id
    WHERE o.order_date > fp.first_order_date
    GROUP BY o.customer_id
)
SELECT 
    COUNT(DISTINCT fp.customer_id) as total_customers,
    COUNT(DISTINCT rp.customer_id) as retained_customers,
    ROUND(COUNT(DISTINCT rp.customer_id) * 100.0 / 
          COUNT(DISTINCT fp.customer_id), 2) as retention_rate
FROM first_purchase fp
LEFT JOIN repeat_purchase rp ON fp.customer_id = rp.customer_id;
```

### Q11: Pivot table example
```sql
-- Convert rows to columns
SELECT 
    product,
    SUM(CASE WHEN quarter = 'Q1' THEN sales ELSE 0 END) as Q1_sales,
    SUM(CASE WHEN quarter = 'Q2' THEN sales ELSE 0 END) as Q2_sales,
    SUM(CASE WHEN quarter = 'Q3' THEN sales ELSE 0 END) as Q3_sales,
    SUM(CASE WHEN quarter = 'Q4' THEN sales ELSE 0 END) as Q4_sales
FROM quarterly_sales
GROUP BY product;
```

### Q12: Self-join to find manager-employee relationship
```sql
SELECT 
    e.employee_name as employee,
    m.employee_name as manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

## Window Functions

### Q13: Rank vs Dense_Rank vs Row_Number
```sql
SELECT 
    name,
    score,
    ROW_NUMBER() OVER (ORDER BY score DESC) as row_num,
    RANK() OVER (ORDER BY score DESC) as rank,
    DENSE_RANK() OVER (ORDER BY score DESC) as dense_rank
FROM students;

-- Example output:
-- name  | score | row_num | rank | dense_rank
-- Alice | 95    | 1       | 1    | 1
-- Bob   | 95    | 2       | 1    | 1
-- Carol | 90    | 3       | 3    | 2
-- Dave  | 85    | 4       | 4    | 3
```

### Q14: Moving average
```sql
SELECT 
    date,
    sales,
    AVG(sales) OVER (
        ORDER BY date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as moving_avg_7days
FROM daily_sales;
```

### Q15: Cumulative distribution
```sql
SELECT 
    product,
    sales,
    CUME_DIST() OVER (ORDER BY sales) as cumulative_dist,
    PERCENT_RANK() OVER (ORDER BY sales) as percent_rank
FROM product_sales;
```

## Performance & Optimization

### Q16: How to optimize slow queries?
**Answer:**
1. **Use indexes** on columns in WHERE, JOIN, ORDER BY
2. **Avoid SELECT *** - specify only needed columns
3. **Use EXPLAIN** to analyze query execution plan
4. **Limit result sets** with WHERE conditions
5. **Use appropriate JOIN types**
6. **Avoid functions on indexed columns** in WHERE
7. **Use EXISTS instead of IN** for large subqueries
8. **Partition large tables**
9. **Update statistics** regularly
10. **Use query caching** when appropriate

```sql
-- Bad
SELECT * FROM orders WHERE YEAR(order_date) = 2024;

-- Good (can use index)
SELECT order_id, customer_id, amount 
FROM orders 
WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';
```

## Common Table Expressions (CTEs)

### Q17: Recursive CTE for hierarchical data
```sql
-- Find all employees under a manager
WITH RECURSIVE employee_hierarchy AS (
    -- Base case
    SELECT employee_id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case
    SELECT e.employee_id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT * FROM employee_hierarchy;
```

## Data Cleaning Queries

### Q18: Handle NULL values
```sql
-- Replace NULL with default value
SELECT 
    name,
    COALESCE(phone, 'No phone') as phone,
    COALESCE(email, 'No email') as email
FROM customers;

-- Filter out NULL
SELECT * FROM orders WHERE customer_id IS NOT NULL;
```

### Q19: Remove leading/trailing spaces
```sql
UPDATE customers
SET 
    name = TRIM(name),
    email = LOWER(TRIM(email));
```

### Q20: Find and fix data inconsistencies
```sql
-- Find inconsistent date formats
SELECT order_id, order_date
FROM orders
WHERE order_date NOT LIKE '____-__-__';

-- Standardize text data
UPDATE products
SET category = UPPER(TRIM(category));
```

## Interview Tips for SQL

1. **Always explain your approach** before writing the query
2. **Consider edge cases** (NULL values, empty tables, duplicates)
3. **Optimize for readability** first, then performance
4. **Use meaningful aliases**
5. **Comment complex queries**
6. **Test with sample data** mentally
7. **Know your database** (MySQL, PostgreSQL, SQL Server differences)
8. **Practice on platforms**: LeetCode, HackerRank, SQLZoo

## Common Mistakes to Avoid

1. Forgetting to handle NULL values
2. Using SELECT * in production queries
3. Not using proper indexes
4. Incorrect JOIN types
5. Forgetting GROUP BY with aggregate functions
6. Not considering query performance
7. Hardcoding values instead of parameterizing
8. Not validating data before operations
