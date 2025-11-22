# Statistics & Probability for Data Analysts

## Descriptive Statistics

### Q1: Measures of Central Tendency
**Mean, Median, Mode - When to use each?**

**Mean**: Average of all values
- Use when: Data is normally distributed, no extreme outliers
- Formula: Σx / n
- Example: Average salary in a company

**Median**: Middle value when sorted
- Use when: Data has outliers or is skewed
- Better for: Income, house prices, age
- Example: Median house price (not affected by mansions)

**Mode**: Most frequent value
- Use when: Categorical data or finding most common value
- Example: Most popular product, most common shoe size

```python
import numpy as np
data = [1, 2, 2, 3, 4, 5, 100]

mean = np.mean(data)      # 16.71 (affected by outlier 100)
median = np.median(data)  # 3 (not affected by outlier)
from scipy import stats
mode = stats.mode(data)   # 2 (most frequent)
```

### Q2: Measures of Dispersion
**Range, Variance, Standard Deviation, IQR**

**Range**: Max - Min
- Simple but sensitive to outliers

**Variance**: Average squared deviation from mean
- Formula: Σ(x - μ)² / n

**Standard Deviation**: Square root of variance
- Same unit as original data
- 68-95-99.7 rule (empirical rule)

**IQR (Interquartile Range)**: Q3 - Q1
- Robust to outliers
- Used for outlier detection

```python
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

range_val = max(data) - min(data)  # 9
variance = np.var(data)             # 8.25
std_dev = np.std(data)              # 2.87
Q1 = np.percentile(data, 25)        # 3.25
Q3 = np.percentile(data, 75)        # 7.75
IQR = Q3 - Q1                       # 4.5
```

### Q3: Skewness and Kurtosis

**Skewness**: Measure of asymmetry
- Positive skew: Tail on right (mean > median)
- Negative skew: Tail on left (mean < median)
- Zero skew: Symmetric distribution

**Kurtosis**: Measure of tail heaviness
- High kurtosis: Heavy tails, more outliers
- Low kurtosis: Light tails, fewer outliers

```python
from scipy.stats import skew, kurtosis

skewness = skew(data)
# > 0: Right skewed
# < 0: Left skewed
# ≈ 0: Symmetric

kurt = kurtosis(data)
# > 0: Heavy tails
# < 0: Light tails
```

## Probability

### Q4: Basic Probability Rules

**Addition Rule**:
- P(A or B) = P(A) + P(B) - P(A and B)
- For mutually exclusive: P(A or B) = P(A) + P(B)

**Multiplication Rule**:
- P(A and B) = P(A) × P(B|A)
- For independent events: P(A and B) = P(A) × P(B)

**Complement Rule**:
- P(not A) = 1 - P(A)

**Example**: 
- Probability of drawing a heart OR a king from deck?
- P(Heart) = 13/52, P(King) = 4/52, P(Heart King) = 1/52
- P(Heart or King) = 13/52 + 4/52 - 1/52 = 16/52

### Q5: Conditional Probability and Bayes' Theorem

**Conditional Probability**:
- P(A|B) = P(A and B) / P(B)

**Bayes' Theorem**:
- P(A|B) = P(B|A) × P(A) / P(B)

**Example**: Medical test accuracy
- Disease prevalence: 1%
- Test sensitivity (true positive): 95%
- Test specificity (true negative): 90%
- If test is positive, what's probability of having disease?

```python
# P(Disease|Positive) = ?
P_disease = 0.01
P_positive_given_disease = 0.95
P_positive_given_no_disease = 0.10
P_no_disease = 0.99

P_positive = (P_positive_given_disease * P_disease + 
              P_positive_given_no_disease * P_no_disease)

P_disease_given_positive = (P_positive_given_disease * P_disease) / P_positive
# Result: ~8.7% (surprisingly low!)
```

## Distributions

### Q6: Normal Distribution

**Properties**:
- Bell-shaped, symmetric
- Mean = Median = Mode
- 68% within 1 SD, 95% within 2 SD, 99.7% within 3 SD
- Defined by mean (μ) and standard deviation (σ)

**Z-score**: Standardize to N(0,1)
- z = (x - μ) / σ

```python
from scipy.stats import norm

# Probability that X < 75 if μ=70, σ=5
prob = norm.cdf(75, loc=70, scale=5)  # 0.841

# Find value at 95th percentile
value = norm.ppf(0.95, loc=70, scale=5)  # 78.22

# Z-score
z = (75 - 70) / 5  # 1.0
```

### Q7: Other Important Distributions

**Binomial Distribution**: n trials, probability p
- Example: 10 coin flips, probability of 7 heads
```python
from scipy.stats import binom
prob = binom.pmf(7, n=10, p=0.5)  # 0.117
```

**Poisson Distribution**: Events in fixed interval
- Example: Number of customers per hour
```python
from scipy.stats import poisson
prob = poisson.pmf(5, mu=3)  # λ=3, P(X=5)
```

**Exponential Distribution**: Time between events
- Example: Time between customer arrivals
```python
from scipy.stats import expon
prob = expon.cdf(2, scale=1/3)  # λ=3, P(X<2)
```

## Hypothesis Testing

### Q8: Null and Alternative Hypothesis

**Null Hypothesis (H₀)**: No effect, no difference
**Alternative Hypothesis (H₁)**: There is an effect

**Example**:
- H₀: New feature doesn't change conversion rate
- H₁: New feature changes conversion rate

**Type I Error (α)**: Reject H₀ when it's true (false positive)
**Type II Error (β)**: Fail to reject H₀ when it's false (false negative)
**Power**: 1 - β (probability of detecting true effect)

### Q9: P-value and Significance Level

**P-value**: Probability of observing data as extreme as yours, assuming H₀ is true
- Low p-value (< α): Reject H₀
- High p-value (≥ α): Fail to reject H₀

**Significance Level (α)**: Threshold, typically 0.05
- α = 0.05 means 5% chance of Type I error

**Interpretation**:
- p < 0.05: Statistically significant
- p < 0.01: Highly significant
- p ≥ 0.05: Not significant

### Q10: T-test

**One-sample t-test**: Compare sample mean to known value
```python
from scipy.stats import ttest_1samp

# Is average height different from 170cm?
data = [165, 170, 175, 168, 172]
t_stat, p_value = ttest_1samp(data, 170)
```

**Two-sample t-test**: Compare means of two groups
```python
from scipy.stats import ttest_ind

# Is conversion rate different between A and B?
group_a = [0.12, 0.15, 0.13, 0.14]
group_b = [0.18, 0.20, 0.19, 0.21]
t_stat, p_value = ttest_ind(group_a, group_b)
```

**Paired t-test**: Compare before and after
```python
from scipy.stats import ttest_rel

before = [100, 105, 98, 102]
after = [102, 108, 101, 105]
t_stat, p_value = ttest_rel(before, after)
```

### Q11: Chi-Square Test

**Test for independence**: Are two categorical variables related?

**Example**: Is gender related to product preference?

```python
from scipy.stats import chi2_contingency

# Contingency table
observed = [[30, 20],   # Male: Product A, Product B
            [15, 35]]   # Female: Product A, Product B

chi2, p_value, dof, expected = chi2_contingency(observed)

if p_value < 0.05:
    print("Gender and product preference are related")
```

### Q12: ANOVA (Analysis of Variance)

**Compare means of 3+ groups**

**Example**: Do three marketing campaigns have different conversion rates?

```python
from scipy.stats import f_oneway

campaign_a = [0.12, 0.15, 0.13, 0.14]
campaign_b = [0.18, 0.20, 0.19, 0.21]
campaign_c = [0.16, 0.17, 0.15, 0.18]

f_stat, p_value = f_oneway(campaign_a, campaign_b, campaign_c)

if p_value < 0.05:
    print("At least one campaign is significantly different")
```

## Correlation and Regression

### Q13: Correlation

**Pearson Correlation**: Linear relationship (-1 to 1)
- 1: Perfect positive correlation
- 0: No correlation
- -1: Perfect negative correlation

```python
from scipy.stats import pearsonr

x = [1, 2, 3, 4, 5]
y = [2, 4, 5, 4, 5]
corr, p_value = pearsonr(x, y)
```

**Spearman Correlation**: Monotonic relationship (rank-based)
- Use when: Non-linear but monotonic relationship
```python
from scipy.stats import spearmanr
corr, p_value = spearmanr(x, y)
```

**Important**: Correlation ≠ Causation!

### Q14: Linear Regression

**Simple Linear Regression**: y = β₀ + β₁x + ε

```python
from sklearn.linear_model import LinearRegression
import numpy as np

X = np.array([[1], [2], [3], [4], [5]])
y = np.array([2, 4, 5, 4, 5])

model = LinearRegression()
model.fit(X, y)

print(f"Intercept: {model.intercept_}")
print(f"Slope: {model.coef_[0]}")
print(f"R²: {model.score(X, y)}")

# Predict
y_pred = model.predict([[6]])
```

**R² (Coefficient of Determination)**:
- Proportion of variance explained by model
- Range: 0 to 1 (higher is better)
- R² = 0.8 means model explains 80% of variance

### Q15: Multiple Regression Assumptions

1. **Linearity**: Relationship is linear
2. **Independence**: Observations are independent
3. **Homoscedasticity**: Constant variance of residuals
4. **Normality**: Residuals are normally distributed
5. **No multicollinearity**: Predictors not highly correlated

## Confidence Intervals

### Q16: Confidence Interval for Mean

**95% CI**: We're 95% confident true mean lies in this range

```python
from scipy import stats
import numpy as np

data = [100, 105, 98, 102, 110, 95, 103]
confidence = 0.95

mean = np.mean(data)
sem = stats.sem(data)  # Standard error of mean
ci = stats.t.interval(confidence, len(data)-1, loc=mean, scale=sem)

print(f"95% CI: {ci}")
```

### Q17: Sample Size Calculation

**How many samples needed for desired margin of error?**

```python
from scipy import stats

# For 95% confidence, ±5% margin of error
z = stats.norm.ppf(0.975)  # 1.96 for 95%
p = 0.5  # Worst case (maximum variance)
margin_of_error = 0.05

n = (z**2 * p * (1-p)) / margin_of_error**2
# n ≈ 385 samples needed
```

## A/B Testing

### Q18: A/B Test Framework

**Steps**:
1. Define hypothesis (H₀: no difference)
2. Choose significance level (α = 0.05)
3. Calculate required sample size
4. Run experiment
5. Calculate test statistic and p-value
6. Make decision

**Example**: Test new website design
```python
from scipy.stats import proportions_ztest

# Control: 100 conversions out of 1000 visitors
# Treatment: 120 conversions out of 1000 visitors

count = np.array([100, 120])
nobs = np.array([1000, 1000])

z_stat, p_value = proportions_ztest(count, nobs)

if p_value < 0.05:
    print("Significant difference detected")
    
# Calculate lift
lift = (120/1000 - 100/1000) / (100/1000) * 100
print(f"Lift: {lift}%")  # 20% improvement
```

## Common Interview Questions

### Q19: Explain the Central Limit Theorem
**Answer**: 
The Central Limit Theorem states that the sampling distribution of the sample mean approaches a normal distribution as sample size increases, regardless of the population's distribution.

**Practical importance**:
- Allows us to use normal distribution for hypothesis testing
- Works with sample size ≥ 30 (rule of thumb)
- Foundation for confidence intervals and t-tests

### Q20: What's the difference between population and sample?
**Answer**:
- **Population**: Entire group you want to study (all customers)
- **Sample**: Subset of population you actually measure
- **Parameters**: Describe population (μ, σ)
- **Statistics**: Describe sample (x̄, s)

We use sample statistics to estimate population parameters.

## Key Formulas to Remember

1. **Mean**: μ = Σx / n
2. **Variance**: σ² = Σ(x - μ)² / n
3. **Standard Deviation**: σ = √variance
4. **Z-score**: z = (x - μ) / σ
5. **Standard Error**: SE = σ / √n
6. **Confidence Interval**: x̄ ± (z × SE)
7. **Correlation**: r = Σ((x - x̄)(y - ȳ)) / √(Σ(x - x̄)² × Σ(y - ȳ)²)

## Interview Tips

1. Always state assumptions before choosing a test
2. Explain practical significance vs statistical significance
3. Know when to use parametric vs non-parametric tests
4. Understand Type I and Type II errors
5. Be able to interpret p-values correctly
6. Know limitations of correlation
7. Understand sampling bias and how to avoid it
