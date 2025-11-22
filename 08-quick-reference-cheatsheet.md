# Quick Reference Cheat Sheet

## SQL Quick Reference

### Basic Queries
```sql
SELECT column1, column2 FROM table WHERE condition ORDER BY column1 DESC LIMIT 10;
```

### Joins
```sql
INNER JOIN: Matching rows only
LEFT JOIN: All from left + matching from right
RIGHT JOIN: All from right + matching from left
FULL OUTER JOIN: All rows from both tables
```

### Aggregations
```sql
SELECT category, COUNT(*), SUM(sales), AVG(price), MAX(date), MIN(date)
FROM table
GROUP BY category
HAVING SUM(sales) > 1000;
```

### Window Functions
```sql
ROW_NUMBER() OVER (PARTITION BY category ORDER BY sales DESC)
RANK() OVER (ORDER BY sales DESC)
LAG(sales, 1) OVER (ORDER BY date)
SUM(sales) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
```

### Common Patterns
```sql
-- Nth highest value
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET N-1;

-- Remove duplicates
SELECT DISTINCT * FROM table;

-- Date filtering
WHERE date >= '2024-01-01' AND date < '2025-01-01'
WHERE date >= CURRENT_DATE - INTERVAL '30 days'
```

## Python Pandas Quick Reference

### Reading Data
```python
df = pd.read_csv('file.csv')
df = pd.read_excel('file.xlsx')
df = pd.read_sql('SELECT * FROM table', connection)
```

### Exploring Data
```python
df.head()              # First 5 rows
df.info()              # Data types and non-null counts
df.describe()          # Statistical summary
df.shape               # (rows, columns)
df.isnull().sum()      # Missing values count
```

### Filtering
```python
df[df['age'] > 25]
df[(df['age'] > 25) & (df['salary'] > 50000)]
df[df['name'].isin(['Alice', 'Bob'])]
df.query('age > 25 and salary > 50000')
```

### GroupBy
```python
df.groupby('category')['sales'].sum()
df.groupby('category').agg({'sales': ['sum', 'mean'], 'quantity': 'count'})
```

### Merging
```python
pd.merge(df1, df2, on='key', how='inner')  # inner, left, right, outer
pd.concat([df1, df2])  # Vertical stack
```

### Missing Data
```python
df.dropna()                    # Drop rows with NaN
df.fillna(0)                   # Fill with 0
df.fillna(df.mean())           # Fill with mean
df.interpolate()               # Interpolate
```

## Statistics Quick Reference

### Measures of Central Tendency
```
Mean: Average (sensitive to outliers)
Median: Middle value (robust to outliers)
Mode: Most frequent value
```

### Measures of Dispersion
```
Range: Max - Min
Variance: Average squared deviation
Standard Deviation: √Variance
IQR: Q3 - Q1 (robust to outliers)
```

### Probability Rules
```
P(A or B) = P(A) + P(B) - P(A and B)
P(A and B) = P(A) × P(B|A)
P(not A) = 1 - P(A)
```

### Hypothesis Testing
```
p-value < 0.05: Reject null hypothesis (significant)
p-value ≥ 0.05: Fail to reject null hypothesis (not significant)

Type I Error (α): False positive
Type II Error (β): False negative
Power: 1 - β
```

### Common Tests
```
T-test: Compare means of two groups
Chi-square: Test independence of categorical variables
ANOVA: Compare means of 3+ groups
Correlation: Measure relationship between variables
```

### Normal Distribution
```
68% within 1 SD
95% within 2 SD
99.7% within 3 SD

Z-score: (x - μ) / σ
```

## Excel Quick Reference

### Essential Formulas
```excel
=VLOOKUP(lookup_value, table_array, col_index, FALSE)
=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))
=SUMIF(range, criteria, sum_range)
=SUMIFS(sum_range, criteria_range1, criteria1, criteria_range2, criteria2)
=COUNTIF(range, criteria)
=IF(condition, value_if_true, value_if_false)
=IFERROR(formula, value_if_error)
```

### Date Functions
```excel
=TODAY()
=NOW()
=YEAR(date)
=MONTH(date)
=DAY(date)
=DATEDIF(start_date, end_date, "D")  // Days
=EOMONTH(date, 0)  // End of month
```

### Text Functions
```excel
=CONCATENATE(text1, text2) or =text1&text2
=LEFT(text, num_chars)
=RIGHT(text, num_chars)
=MID(text, start, num_chars)
=TRIM(text)
=UPPER(text)
=LOWER(text)
```

### Keyboard Shortcuts
```
Ctrl+Home: Go to A1
Ctrl+End: Go to last cell
Ctrl+Arrow: Jump to edge
Ctrl+Shift+Arrow: Select to edge
F2: Edit cell
Ctrl+D: Fill down
Ctrl+1: Format cells
F4: Toggle absolute/relative reference
Alt+=: AutoSum
```

## Tableau Quick Reference

### Dimensions vs Measures
```
Dimensions (Blue): Categorical data, create headers
Measures (Green): Numerical data, aggregated, create axes
```

### Calculated Fields
```
// Basic
[Profit] / [Sales]

// Conditional
IF [Sales] > 1000 THEN "High" ELSE "Low" END

// Aggregation
SUM([Sales])
AVG([Profit])
COUNTD([Customer ID])
```

### LOD Expressions
```
// FIXED: Specific level
{FIXED [Customer ID] : SUM([Sales])}

// INCLUDE: Add dimension
{INCLUDE [Region] : SUM([Sales])}

// EXCLUDE: Remove dimension
{EXCLUDE [Product] : SUM([Sales])}
```

### Table Calculations
```
RUNNING_SUM(SUM([Sales]))
SUM([Sales]) / TOTAL(SUM([Sales]))
RANK(SUM([Sales]))
WINDOW_AVG(SUM([Sales]), -2, 0)
```

### Date Functions
```
TODAY()
DATEADD('month', 3, [Date])
DATEDIFF('day', [Start], [End])
DATETRUNC('month', [Date])
YEAR([Date])
```

## Common Interview Questions

### SQL
1. Find Nth highest salary
2. Remove duplicates
3. Calculate running total
4. Find customers who never ordered
5. Calculate month-over-month growth

### Python
1. Handle missing data
2. Merge two dataframes
3. Create pivot table
4. Calculate moving average
5. Detect outliers

### Statistics
1. Explain p-value
2. Type I vs Type II error
3. When to use t-test vs chi-square
4. Correlation vs causation
5. Explain confidence interval

### Excel
1. VLOOKUP vs INDEX-MATCH
2. Remove duplicates
3. Create pivot table
4. Calculate YoY growth
5. Conditional formatting

### Tableau
1. Dimensions vs Measures
2. LOD expressions
3. Table calculations
4. Parameters
5. Dashboard best practices

## STAR Method Template

**Situation**: Set the context (1-2 sentences)
**Task**: Your responsibility (1 sentence)
**Action**: What you did (3-4 specific steps)
**Result**: Outcome with numbers (1-2 sentences)

## Case Study Framework

1. **Clarify**: Ask questions, understand goal
2. **Structure**: Break down the problem
3. **Data**: What data do you need?
4. **Analysis**: What methods to use?
5. **Limitations**: Assumptions, constraints
6. **Recommend**: Specific, actionable steps

## Common Mistakes to Avoid

### SQL
- Forgetting to handle NULLs
- Using SELECT * in production
- Not using proper indexes
- Incorrect JOIN types
- Forgetting GROUP BY with aggregates

### Python
- Using loops instead of vectorization
- Not handling missing data
- Incorrect data types
- Not validating data
- Memory issues with large datasets

### Statistics
- Confusing correlation with causation
- Ignoring sample size
- Not checking assumptions
- Misinterpreting p-values
- Cherry-picking data

### Excel
- Hardcoding values
- Not using absolute references ($)
- Forgetting to refresh pivot tables
- Using too many volatile functions
- Not documenting formulas

### Tableau
- Too many colors
- Cluttered dashboards
- Slow performance
- Not considering mobile
- Missing context

## Key Metrics by Domain

### E-commerce
- Conversion rate
- Average order value (AOV)
- Customer lifetime value (CLV)
- Cart abandonment rate
- Return rate

### SaaS
- Monthly recurring revenue (MRR)
- Churn rate
- Customer acquisition cost (CAC)
- LTV:CAC ratio
- Net promoter score (NPS)

### Marketing
- Click-through rate (CTR)
- Cost per acquisition (CPA)
- Return on ad spend (ROAS)
- Engagement rate
- Bounce rate

### Product
- Daily active users (DAU)
- Monthly active users (MAU)
- Retention rate
- Feature adoption rate
- Time to value

## Pre-Interview Checklist

- [ ] Research company and role
- [ ] Review job description
- [ ] Prepare 5-7 STAR stories
- [ ] Practice SQL queries
- [ ] Review statistics concepts
- [ ] Prepare 3-5 questions to ask
- [ ] Test technical setup (if virtual)
- [ ] Review your resume and projects
- [ ] Get good sleep
- [ ] Arrive/login 10 minutes early

## Post-Interview

- [ ] Send thank-you email within 24 hours
- [ ] Note what went well
- [ ] Note what to improve
- [ ] Follow up if no response in 1 week
- [ ] Continue learning regardless of outcome

## Resources

### Practice Platforms
- LeetCode (SQL)
- HackerRank (SQL, Python)
- Kaggle (Python, datasets)
- Tableau Public (dashboards)
- Mode Analytics (SQL tutorials)

### Learning Resources
- Khan Academy (Statistics)
- DataCamp (Python, SQL)
- Coursera (Data Analysis courses)
- YouTube (case study walkthroughs)
- Medium (data blogs)

### Communities
- r/datascience
- r/dataanalysis
- LinkedIn groups
- Tableau Community
- Stack Overflow

Good luck! 🚀
