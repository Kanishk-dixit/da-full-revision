# Python for Data Analysis - Interview Questions

## Pandas

### Q1: How do you read and explore a dataset?
```python
import pandas as pd

# Read data
df = pd.read_csv('data.csv')
df = pd.read_excel('data.xlsx')
df = pd.read_sql('SELECT * FROM table', connection)

# Explore data
df.head()          # First 5 rows
df.tail()          # Last 5 rows
df.shape           # (rows, columns)
df.info()          # Data types and non-null counts
df.describe()      # Statistical summary
df.columns         # Column names
df.dtypes          # Data types
df.isnull().sum()  # Count missing values
df.nunique()       # Unique values per column
```

### Q2: How to handle missing data?
```python
# Check missing values
df.isnull().sum()
df.isnull().sum() / len(df) * 100  # Percentage

# Drop missing values
df.dropna()                    # Drop rows with any NaN
df.dropna(subset=['column'])   # Drop rows where column is NaN
df.dropna(axis=1)              # Drop columns with any NaN

# Fill missing values
df.fillna(0)                   # Fill with 0
df.fillna(df.mean())           # Fill with mean
df.fillna(method='ffill')      # Forward fill
df.fillna(method='bfill')      # Backward fill
df['column'].fillna(df['column'].median(), inplace=True)

# Interpolate
df.interpolate()               # Linear interpolation
```

### Q3: Data filtering and selection
```python
# Select columns
df['column']                   # Single column (Series)
df[['col1', 'col2']]          # Multiple columns (DataFrame)

# Filter rows
df[df['age'] > 25]            # Single condition
df[(df['age'] > 25) & (df['salary'] > 50000)]  # Multiple conditions
df[df['name'].isin(['Alice', 'Bob'])]          # Filter by list
df[df['email'].str.contains('@gmail.com')]     # String matching

# loc and iloc
df.loc[0:5, 'name']           # Label-based indexing
df.iloc[0:5, 0:3]             # Position-based indexing

# Query method
df.query('age > 25 and salary > 50000')
```

### Q4: GroupBy operations
```python
# Basic groupby
df.groupby('category')['sales'].sum()
df.groupby('category')['sales'].agg(['sum', 'mean', 'count'])

# Multiple groupby
df.groupby(['category', 'region'])['sales'].sum()

# Custom aggregations
df.groupby('category').agg({
    'sales': ['sum', 'mean'],
    'quantity': 'sum',
    'price': 'max'
})

# Apply custom function
df.groupby('category')['sales'].apply(lambda x: x.max() - x.min())

# Transform (keeps original shape)
df['sales_pct'] = df.groupby('category')['sales'].transform(
    lambda x: x / x.sum() * 100
)
```

### Q5: Merge, Join, and Concatenate
```python
# Merge (like SQL JOIN)
pd.merge(df1, df2, on='key')                    # Inner join
pd.merge(df1, df2, on='key', how='left')        # Left join
pd.merge(df1, df2, on='key', how='right')       # Right join
pd.merge(df1, df2, on='key', how='outer')       # Full outer join
pd.merge(df1, df2, left_on='id', right_on='customer_id')

# Join (index-based)
df1.join(df2, how='left')

# Concatenate
pd.concat([df1, df2])                           # Vertical stack
pd.concat([df1, df2], axis=1)                   # Horizontal stack
pd.concat([df1, df2], ignore_index=True)        # Reset index
```

### Q6: Pivot tables and reshaping
```python
# Pivot table
pivot = df.pivot_table(
    values='sales',
    index='product',
    columns='quarter',
    aggfunc='sum',
    fill_value=0
)

# Pivot (no aggregation)
df.pivot(index='date', columns='product', values='sales')

# Melt (unpivot)
pd.melt(df, id_vars=['id', 'name'], value_vars=['Q1', 'Q2', 'Q3'])

# Stack and unstack
df.stack()      # Pivot columns to rows
df.unstack()    # Pivot rows to columns
```

### Q7: Date and time operations
```python
# Convert to datetime
df['date'] = pd.to_datetime(df['date'])

# Extract components
df['year'] = df['date'].dt.year
df['month'] = df['date'].dt.month
df['day'] = df['date'].dt.day
df['dayofweek'] = df['date'].dt.dayofweek
df['quarter'] = df['date'].dt.quarter

# Date arithmetic
df['date'] + pd.Timedelta(days=7)
df['days_diff'] = (df['end_date'] - df['start_date']).dt.days

# Resample time series
df.set_index('date').resample('M').sum()    # Monthly sum
df.set_index('date').resample('W').mean()   # Weekly average

# Rolling window
df['rolling_avg'] = df['sales'].rolling(window=7).mean()
```

### Q8: String operations
```python
# String methods
df['name'].str.lower()
df['name'].str.upper()
df['name'].str.strip()
df['name'].str.replace('old', 'new')
df['name'].str.contains('pattern')
df['name'].str.startswith('A')
df['name'].str.split(',')
df['name'].str.len()

# Extract with regex
df['email'].str.extract(r'@(\w+\.\w+)')
```

### Q9: Apply and map functions
```python
# Apply function to column
df['column'].apply(lambda x: x * 2)
df['column'].apply(custom_function)

# Apply to entire DataFrame
df.apply(lambda row: row['col1'] + row['col2'], axis=1)

# Map (for Series)
df['category'].map({'A': 1, 'B': 2, 'C': 3})

# Replace
df['status'].replace({'active': 1, 'inactive': 0})
```

### Q10: Handling duplicates
```python
# Find duplicates
df.duplicated()
df.duplicated(subset=['email'])
df[df.duplicated(keep=False)]

# Remove duplicates
df.drop_duplicates()
df.drop_duplicates(subset=['email'], keep='first')
```

## NumPy

### Q11: NumPy basics
```python
import numpy as np

# Create arrays
arr = np.array([1, 2, 3, 4, 5])
arr = np.arange(0, 10, 2)          # [0, 2, 4, 6, 8]
arr = np.linspace(0, 1, 5)         # 5 evenly spaced values
arr = np.zeros((3, 4))             # 3x4 array of zeros
arr = np.ones((2, 3))              # 2x3 array of ones
arr = np.random.rand(3, 3)         # Random values [0, 1)
arr = np.random.randn(3, 3)        # Normal distribution

# Array operations
arr.shape                          # Dimensions
arr.reshape(2, 5)                  # Reshape
arr.flatten()                      # Flatten to 1D
arr.T                              # Transpose

# Mathematical operations
np.mean(arr)
np.median(arr)
np.std(arr)
np.sum(arr)
np.min(arr)
np.max(arr)
np.percentile(arr, 75)

# Element-wise operations
arr + 5
arr * 2
arr ** 2
np.sqrt(arr)
np.exp(arr)
np.log(arr)

# Boolean indexing
arr[arr > 5]
arr[(arr > 2) & (arr < 8)]
```

## Data Visualization

### Q12: Matplotlib basics
```python
import matplotlib.pyplot as plt

# Line plot
plt.plot(x, y)
plt.xlabel('X Label')
plt.ylabel('Y Label')
plt.title('Title')
plt.legend()
plt.grid(True)
plt.show()

# Multiple plots
fig, axes = plt.subplots(2, 2, figsize=(10, 8))
axes[0, 0].plot(x, y)
axes[0, 1].scatter(x, y)

# Bar plot
plt.bar(categories, values)
plt.barh(categories, values)  # Horizontal

# Histogram
plt.hist(data, bins=20)

# Scatter plot
plt.scatter(x, y, c=colors, s=sizes, alpha=0.5)

# Box plot
plt.boxplot(data)
```

### Q13: Seaborn for statistical plots
```python
import seaborn as sns

# Set style
sns.set_style('whitegrid')
sns.set_palette('husl')

# Distribution plots
sns.histplot(df['column'], kde=True)
sns.kdeplot(df['column'])
sns.boxplot(x='category', y='value', data=df)
sns.violinplot(x='category', y='value', data=df)

# Relationship plots
sns.scatterplot(x='x', y='y', hue='category', data=df)
sns.lineplot(x='date', y='value', data=df)
sns.regplot(x='x', y='y', data=df)  # With regression line

# Categorical plots
sns.barplot(x='category', y='value', data=df)
sns.countplot(x='category', data=df)

# Matrix plots
sns.heatmap(df.corr(), annot=True, cmap='coolwarm')
sns.clustermap(df.corr())

# Pair plot
sns.pairplot(df, hue='category')
```

## Statistics

### Q14: Statistical tests
```python
from scipy import stats

# T-test
t_stat, p_value = stats.ttest_ind(group1, group2)

# Chi-square test
chi2, p_value, dof, expected = stats.chi2_contingency(contingency_table)

# Correlation
correlation, p_value = stats.pearsonr(x, y)
correlation, p_value = stats.spearmanr(x, y)

# ANOVA
f_stat, p_value = stats.f_oneway(group1, group2, group3)

# Normality test
stat, p_value = stats.shapiro(data)
```

### Q15: Descriptive statistics
```python
# Central tendency
mean = df['column'].mean()
median = df['column'].median()
mode = df['column'].mode()[0]

# Dispersion
variance = df['column'].var()
std_dev = df['column'].std()
range_val = df['column'].max() - df['column'].min()
iqr = df['column'].quantile(0.75) - df['column'].quantile(0.25)

# Distribution shape
skewness = df['column'].skew()
kurtosis = df['column'].kurtosis()

# Percentiles
df['column'].quantile([0.25, 0.5, 0.75])
```

## Data Cleaning

### Q16: Outlier detection and handling
```python
# IQR method
Q1 = df['column'].quantile(0.25)
Q3 = df['column'].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

# Remove outliers
df_clean = df[(df['column'] >= lower_bound) & (df['column'] <= upper_bound)]

# Z-score method
from scipy import stats
z_scores = np.abs(stats.zscore(df['column']))
df_clean = df[z_scores < 3]

# Cap outliers
df['column'] = df['column'].clip(lower=lower_bound, upper=upper_bound)
```

### Q17: Data type conversion
```python
# Convert types
df['column'] = df['column'].astype(int)
df['column'] = df['column'].astype(float)
df['column'] = df['column'].astype(str)
df['column'] = pd.to_numeric(df['column'], errors='coerce')
df['column'] = pd.to_datetime(df['column'], errors='coerce')

# Category type (memory efficient)
df['category'] = df['category'].astype('category')
```

## Performance Tips

### Q18: Optimize pandas operations
```python
# Use vectorized operations (avoid loops)
# Bad
for i in range(len(df)):
    df.loc[i, 'new_col'] = df.loc[i, 'col1'] * 2

# Good
df['new_col'] = df['col1'] * 2

# Use appropriate data types
df['int_col'] = df['int_col'].astype('int32')  # Instead of int64
df['category_col'] = df['category_col'].astype('category')

# Read only needed columns
df = pd.read_csv('file.csv', usecols=['col1', 'col2'])

# Use chunksize for large files
for chunk in pd.read_csv('large_file.csv', chunksize=10000):
    process(chunk)

# Use query instead of boolean indexing (faster)
df.query('age > 25 and salary > 50000')
```

## Common Interview Patterns

### Q19: Calculate percentage change
```python
# Period-over-period change
df['pct_change'] = df['value'].pct_change() * 100

# Year-over-year change
df['yoy_change'] = df.groupby('product')['sales'].pct_change(periods=12) * 100
```

### Q20: Rank and percentile
```python
# Rank
df['rank'] = df['score'].rank(ascending=False)
df['rank'] = df.groupby('category')['score'].rank(ascending=False)

# Percentile rank
df['percentile'] = df['score'].rank(pct=True) * 100
```

## Key Takeaways

1. **Master pandas fundamentals**: read, filter, group, merge
2. **Know data cleaning techniques**: missing values, duplicates, outliers
3. **Understand aggregations**: groupby, pivot tables, window functions
4. **Practice visualization**: matplotlib, seaborn
5. **Learn vectorization**: avoid loops, use pandas operations
6. **Know when to use**: apply, map, transform
7. **Understand datetime operations**: parsing, extraction, resampling
8. **Memory optimization**: data types, chunking
