# Data Analyst Case Study Problems

## How to Approach Case Studies

### Framework:
1. **Clarify the problem**: Ask questions, understand the goal
2. **Structure your approach**: Break down the problem
3. **Identify data needed**: What data would you need?
4. **Propose analysis**: What methods would you use?
5. **Consider limitations**: What assumptions are you making?
6. **Recommend actions**: What should the business do?

---

## Case Study 1: Declining Sales

### Problem:
"Our e-commerce company has seen a 15% decline in sales over the past 3 months. As a data analyst, how would you investigate this?"

### Approach:

**1. Clarifying Questions:**
- Is the decline across all products or specific categories?
- Is it affecting all customer segments or specific groups?
- Are we seeing fewer orders or lower order values?
- Has anything changed (pricing, marketing, website, competition)?
- Is this seasonal or unusual compared to last year?
- Which channels are affected (mobile, desktop, app)?

**2. Data to Analyze:**
- Sales data (by product, category, time, channel)
- Customer data (new vs. returning, demographics, segments)
- Website analytics (traffic, conversion rate, bounce rate)
- Marketing data (campaigns, spend, ROI)
- Competitor data (if available)
- External factors (economic indicators, seasonality)

**3. Analysis Plan:**

**A. Segment the decline:**
```
- By product category
- By customer segment (new vs. returning)
- By channel (mobile vs. desktop)
- By geography
- By time (which month started the decline?)
```

**B. Funnel analysis:**
```
Traffic → Product Views → Add to Cart → Checkout → Purchase

Calculate conversion rates at each stage:
- Where is the drop-off happening?
- Has traffic decreased or conversion rate?
```

**C. Cohort analysis:**
```
- Are we losing existing customers or not acquiring new ones?
- Customer retention rate by cohort
- Repeat purchase rate
```

**D. Correlation analysis:**
```
- Did any changes coincide with the decline?
- Marketing spend vs. sales
- Price changes vs. sales
- Website changes vs. conversion
```

**4. Hypotheses to Test:**
- H1: Increased competition is taking market share
- H2: Website changes reduced conversion rate
- H3: Marketing effectiveness has decreased
- H4: Product quality issues are affecting repeat purchases
- H5: Pricing changes made us less competitive
- H6: Seasonal trend (compare to last year)

**5. Example SQL Queries:**

```sql
-- Sales trend by month
SELECT 
    DATE_TRUNC('month', order_date) as month,
    COUNT(DISTINCT order_id) as orders,
    SUM(order_value) as revenue,
    AVG(order_value) as avg_order_value
FROM orders
WHERE order_date >= CURRENT_DATE - INTERVAL '6 months'
GROUP BY month
ORDER BY month;

-- Conversion funnel
SELECT 
    COUNT(DISTINCT user_id) as visitors,
    COUNT(DISTINCT CASE WHEN viewed_product THEN user_id END) as product_views,
    COUNT(DISTINCT CASE WHEN added_to_cart THEN user_id END) as cart_adds,
    COUNT(DISTINCT CASE WHEN purchased THEN user_id END) as purchases,
    ROUND(COUNT(DISTINCT CASE WHEN purchased THEN user_id END) * 100.0 / 
          COUNT(DISTINCT user_id), 2) as conversion_rate
FROM user_sessions
WHERE session_date >= CURRENT_DATE - INTERVAL '3 months';

-- Customer retention
SELECT 
    first_purchase_month,
    COUNT(DISTINCT customer_id) as customers,
    COUNT(DISTINCT CASE WHEN months_since_first = 1 THEN customer_id END) as month_1_retained,
    COUNT(DISTINCT CASE WHEN months_since_first = 2 THEN customer_id END) as month_2_retained
FROM customer_cohorts
GROUP BY first_purchase_month;
```

**6. Potential Findings & Recommendations:**

**Scenario A: Conversion rate dropped**
- Finding: Traffic is stable, but conversion rate dropped from 3% to 2.5%
- Root cause: Recent website redesign made checkout process confusing
- Recommendation: A/B test reverting checkout flow, simplify process

**Scenario B: Customer retention issue**
- Finding: New customer acquisition is stable, but repeat purchase rate dropped 20%
- Root cause: Product quality issues in recent batches
- Recommendation: Investigate quality control, implement customer win-back campaign

**Scenario C: Marketing efficiency**
- Finding: Marketing spend is same, but ROI decreased 30%
- Root cause: Increased competition in paid search
- Recommendation: Diversify marketing channels, optimize ad targeting

**7. Presentation Structure:**
1. Executive summary (1 slide): Key finding and recommendation
2. Context (1 slide): Scope of the problem
3. Analysis approach (1 slide): How you investigated
4. Key findings (2-3 slides): Data visualizations
5. Root cause (1 slide): What's driving the decline
6. Recommendations (1 slide): Specific, actionable steps
7. Next steps (1 slide): How to monitor and measure

---

## Case Study 2: A/B Test Evaluation

### Problem:
"We ran an A/B test on our website. Version A (control) had a 5% conversion rate with 10,000 visitors. Version B (treatment) had a 5.5% conversion rate with 10,000 visitors. Should we launch Version B?"

### Approach:

**1. Statistical Significance:**

```python
from scipy.stats import proportions_ztest
import numpy as np

# Data
conversions = np.array([500, 550])  # 5% of 10k, 5.5% of 10k
visitors = np.array([10000, 10000])

# Two-proportion z-test
z_stat, p_value = proportions_ztest(conversions, visitors)

print(f"Z-statistic: {z_stat:.4f}")
print(f"P-value: {p_value:.4f}")

if p_value < 0.05:
    print("Result is statistically significant")
else:
    print("Result is NOT statistically significant")

# Calculate confidence interval
from statsmodels.stats.proportion import proportion_confint

ci_a = proportion_confint(500, 10000, alpha=0.05, method='normal')
ci_b = proportion_confint(550, 10000, alpha=0.05, method='normal')

print(f"Version A 95% CI: {ci_a}")
print(f"Version B 95% CI: {ci_b}")
```

**Result**: p-value ≈ 0.08 (NOT significant at α=0.05)

**2. Questions to Ask:**

- **Test design**: Was randomization proper? Any selection bias?
- **Sample size**: Was it calculated beforehand? Is it sufficient?
- **Duration**: How long did the test run? Any day-of-week effects?
- **Metrics**: Is conversion rate the right metric? What about revenue, engagement?
- **Segments**: Did any segments show significant differences?
- **External factors**: Any campaigns, holidays, or events during the test?

**3. Additional Analysis:**

```sql
-- Segment analysis
SELECT 
    segment,
    version,
    COUNT(*) as visitors,
    SUM(converted) as conversions,
    AVG(converted) as conversion_rate
FROM ab_test_results
GROUP BY segment, version;

-- Revenue impact (not just conversion)
SELECT 
    version,
    COUNT(*) as visitors,
    SUM(converted) as conversions,
    SUM(revenue) as total_revenue,
    AVG(revenue) as avg_revenue_per_visitor
FROM ab_test_results
GROUP BY version;

-- Time-based analysis
SELECT 
    DATE(timestamp) as date,
    version,
    AVG(converted) as conversion_rate
FROM ab_test_results
GROUP BY date, version
ORDER BY date;
```

**4. Recommendation:**

"Based on the analysis:

**Statistical Significance**: The difference is NOT statistically significant (p=0.08 > 0.05). We cannot confidently say Version B is better.

**Practical Significance**: Even if it were significant, a 0.5% lift may not justify implementation costs.

**Recommendation**: 
- **Option 1**: Run the test longer to increase sample size and achieve statistical power
- **Option 2**: If we must decide now, I'd recommend NOT launching due to lack of statistical significance
- **Option 3**: Investigate why the lift was small and iterate on the design

**Next Steps**:
- Calculate required sample size for 80% power to detect 0.5% lift
- Analyze segments to see if any show significant improvement
- Consider testing a more aggressive variation"

---

## Case Study 3: Customer Churn Prediction

### Problem:
"Our subscription business has a 5% monthly churn rate. Build a model to predict which customers are likely to churn."

### Approach:

**1. Define the Problem:**
- **Target variable**: Churned (Yes/No) within next 30 days
- **Goal**: Predict churn probability to enable proactive retention
- **Success metric**: Precision, Recall, F1-score (not just accuracy due to class imbalance)

**2. Data Collection:**

```sql
-- Create training dataset
SELECT 
    c.customer_id,
    -- Demographics
    c.age,
    c.gender,
    c.location,
    c.signup_date,
    DATEDIFF(day, c.signup_date, CURRENT_DATE) as tenure_days,
    
    -- Usage features
    COUNT(DISTINCT u.session_id) as sessions_last_30d,
    AVG(u.session_duration) as avg_session_duration,
    MAX(u.last_login_date) as last_login,
    DATEDIFF(day, MAX(u.last_login_date), CURRENT_DATE) as days_since_last_login,
    
    -- Transaction features
    COUNT(DISTINCT t.transaction_id) as transactions_last_30d,
    SUM(t.amount) as revenue_last_30d,
    AVG(t.amount) as avg_transaction_value,
    
    -- Support features
    COUNT(DISTINCT s.ticket_id) as support_tickets_last_30d,
    AVG(s.resolution_time) as avg_resolution_time,
    
    -- Engagement features
    f.feature_a_usage,
    f.feature_b_usage,
    f.feature_c_usage,
    
    -- Target variable
    CASE WHEN c.churn_date IS NOT NULL 
         AND c.churn_date <= CURRENT_DATE + INTERVAL '30 days'
         THEN 1 ELSE 0 END as churned
    
FROM customers c
LEFT JOIN usage_data u ON c.customer_id = u.customer_id
LEFT JOIN transactions t ON c.customer_id = t.customer_id
LEFT JOIN support_tickets s ON c.customer_id = s.customer_id
LEFT JOIN feature_usage f ON c.customer_id = f.customer_id
WHERE c.signup_date < CURRENT_DATE - INTERVAL '60 days'
GROUP BY c.customer_id;
```

**3. Feature Engineering:**

```python
import pandas as pd
import numpy as np

# Load data
df = pd.read_sql(query, connection)

# Create additional features
df['tenure_months'] = df['tenure_days'] / 30
df['is_new_customer'] = (df['tenure_days'] < 90).astype(int)
df['usage_trend'] = df['sessions_last_30d'] / (df['tenure_months'] + 1)
df['revenue_per_session'] = df['revenue_last_30d'] / (df['sessions_last_30d'] + 1)
df['has_support_ticket'] = (df['support_tickets_last_30d'] > 0).astype(int)

# Handle missing values
df['days_since_last_login'].fillna(999, inplace=True)
df['avg_session_duration'].fillna(0, inplace=True)

# Create engagement score
df['engagement_score'] = (
    df['sessions_last_30d'] * 0.3 +
    df['feature_a_usage'] * 0.3 +
    df['feature_b_usage'] * 0.2 +
    df['feature_c_usage'] * 0.2
)
```

**4. Model Building:**

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, roc_auc_score, confusion_matrix
import matplotlib.pyplot as plt
import seaborn as sns

# Prepare data
features = ['tenure_months', 'sessions_last_30d', 'days_since_last_login',
            'revenue_last_30d', 'support_tickets_last_30d', 'engagement_score']
X = df[features]
y = df['churned']

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# Train model
model = RandomForestClassifier(n_estimators=100, random_state=42, class_weight='balanced')
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)
y_pred_proba = model.predict_proba(X_test)[:, 1]

# Evaluation
print(classification_report(y_test, y_pred))
print(f"ROC-AUC Score: {roc_auc_score(y_test, y_pred_proba):.4f}")

# Feature importance
feature_importance = pd.DataFrame({
    'feature': features,
    'importance': model.feature_importances_
}).sort_values('importance', ascending=False)

print("\nFeature Importance:")
print(feature_importance)

# Confusion matrix
cm = confusion_matrix(y_test, y_pred)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
plt.title('Confusion Matrix')
plt.ylabel('Actual')
plt.xlabel('Predicted')
plt.show()
```

**5. Model Interpretation:**

```python
# Identify high-risk customers
df['churn_probability'] = model.predict_proba(X)[:, 1]
high_risk = df[df['churn_probability'] > 0.7].sort_values('churn_probability', ascending=False)

print(f"High-risk customers: {len(high_risk)}")
print("\nTop 10 customers at risk:")
print(high_risk[['customer_id', 'churn_probability', 'days_since_last_login', 
                 'sessions_last_30d', 'engagement_score']].head(10))
```

**6. Business Recommendations:**

**Immediate Actions:**
1. **Proactive outreach**: Contact top 100 high-risk customers (>70% churn probability)
2. **Personalized offers**: Discount or feature upgrade based on their usage pattern
3. **Re-engagement campaign**: Email campaign for customers with low recent activity

**Retention Strategies by Risk Factor:**
- **Low engagement**: Onboarding email series, feature tutorials
- **Support issues**: Priority support, follow-up calls
- **Low usage**: Usage tips, success stories, community invitations
- **Price sensitivity**: Loyalty discounts, annual plan offers

**Monitoring:**
- Weekly dashboard tracking churn predictions
- Monthly model retraining with new data
- A/B test retention campaigns to measure effectiveness

**Expected Impact:**
- If we can retain 20% of high-risk customers, that's a 1% reduction in overall churn
- At 10,000 customers and $50/month, that's $60K annual revenue saved

---

## Case Study 4: Pricing Strategy

### Problem:
"We're launching a new product. How would you determine the optimal price?"

### Approach:

**1. Data Collection:**
- Competitor pricing
- Customer willingness to pay (surveys)
- Cost structure (fixed and variable costs)
- Historical data from similar products
- Market research

**2. Analysis Methods:**

**A. Competitor Analysis:**
```python
competitors = {
    'Competitor A': 29.99,
    'Competitor B': 34.99,
    'Competitor C': 39.99,
    'Competitor D': 24.99
}

avg_price = np.mean(list(competitors.values()))
median_price = np.median(list(competitors.values()))

print(f"Average competitor price: ${avg_price:.2f}")
print(f"Median competitor price: ${median_price:.2f}")
```

**B. Price Elasticity:**
```python
# Historical data from similar product
prices = [19.99, 24.99, 29.99, 34.99, 39.99]
quantities = [1000, 850, 700, 550, 400]

# Calculate elasticity
from scipy.stats import linregress
slope, intercept, r_value, p_value, std_err = linregress(prices, quantities)

# Price elasticity of demand
elasticity = slope * (np.mean(prices) / np.mean(quantities))
print(f"Price elasticity: {elasticity:.2f}")

if abs(elasticity) > 1:
    print("Demand is elastic (sensitive to price)")
else:
    print("Demand is inelastic (less sensitive to price)")
```

**C. Revenue Optimization:**
```python
# Simulate revenue at different price points
def estimate_demand(price, base_demand=1000, elasticity=-1.5):
    return base_demand * (price / 29.99) ** elasticity

prices = np.arange(19.99, 49.99, 1)
demands = [estimate_demand(p) for p in prices]
revenues = [p * d for p, d in zip(prices, demands)]

optimal_idx = np.argmax(revenues)
optimal_price = prices[optimal_idx]
optimal_revenue = revenues[optimal_idx]

print(f"Optimal price: ${optimal_price:.2f}")
print(f"Expected revenue: ${optimal_revenue:,.2f}")

# Plot
plt.figure(figsize=(10, 6))
plt.plot(prices, revenues)
plt.axvline(optimal_price, color='r', linestyle='--', label=f'Optimal: ${optimal_price:.2f}')
plt.xlabel('Price ($)')
plt.ylabel('Revenue ($)')
plt.title('Revenue vs Price')
plt.legend()
plt.grid(True)
plt.show()
```

**D. Van Westendorp Price Sensitivity:**
Survey questions:
1. At what price would you consider the product to be so expensive that you would not consider buying it? (Too expensive)
2. At what price would you consider the product to be priced so low that you would feel the quality couldn't be very good? (Too cheap)
3. At what price would you consider the product starting to get expensive, so that it is not out of the question, but you would have to give some thought to buying it? (Expensive/High Side)
4. At what price would you consider the product to be a bargain—a great buy for the money? (Cheap/Good Value)

**3. Recommendation Framework:**

```
Factors to consider:
1. Cost structure: Must be above break-even
2. Competitive positioning: Premium, mid-market, or budget?
3. Customer willingness to pay: Survey data
4. Business goals: Market share vs. profit margin
5. Price elasticity: How sensitive is demand?

Recommendation:
- Optimal price: $32.99
- Rationale:
  * Above average competitor price ($31.24) - positions as premium
  * Within acceptable range from surveys (80% said $30-$35 is fair)
  * Maximizes revenue based on elasticity model
  * Provides 40% profit margin
  * Allows room for promotions (can discount to $29.99)

Testing plan:
- A/B test $29.99 vs $32.99 vs $34.99 for first month
- Monitor conversion rate, revenue, and customer feedback
- Adjust based on data
```

---

## Case Study 5: Dashboard Design

### Problem:
"Design a dashboard for the sales team to track performance."

### Approach:

**1. Stakeholder Interview:**
- Who will use it? (Sales reps, managers, executives)
- What decisions will they make? (Territory allocation, coaching, forecasting)
- How often will they check it? (Daily, weekly, monthly)
- What's most important to them? (Revenue, pipeline, win rate)

**2. Key Metrics:**

**For Sales Reps:**
- Personal sales vs. quota
- Pipeline value by stage
- Win rate
- Average deal size
- Sales cycle length
- Activities (calls, meetings, emails)

**For Sales Managers:**
- Team performance vs. quota
- Top performers
- Bottom performers needing coaching
- Pipeline health
- Forecast accuracy

**For Executives:**
- Overall revenue vs. target
- Revenue by region/product
- Year-over-year growth
- Market share trends

**3. Dashboard Structure:**

```
Page 1: Executive Summary
┌─────────────────────────────────────────┐
│ KPI Cards (Top)                         │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐   │
│ │Revenue│ │Quota │ │Win   │ │Avg   │   │
│ │$2.5M  │ │ 85%  │ │Rate  │ │Deal  │   │
│ │       │ │      │ │ 32%  │ │$45K  │   │
│ └──────┘ └──────┘ └──────┘ └──────┘   │
├─────────────────────────────────────────┤
│ Revenue Trend (Line Chart)              │
│ [Monthly revenue with target line]      │
├─────────────────────────────────────────┤
│ Revenue by Region (Bar Chart)           │
│ [Horizontal bars with target markers]   │
└─────────────────────────────────────────┘

Page 2: Pipeline Analysis
┌─────────────────────────────────────────┐
│ Pipeline by Stage (Funnel Chart)        │
│ [Lead → Qualified → Proposal → Closed]  │
├─────────────────────────────────────────┤
│ Pipeline Value Trend (Area Chart)       │
│ [Stacked by stage over time]            │
├─────────────────────────────────────────┤
│ Deal Age Distribution (Histogram)       │
│ [Days in current stage]                 │
└─────────────────────────────────────────┘

Page 3: Team Performance
┌─────────────────────────────────────────┐
│ Leaderboard (Table)                     │
│ Rank | Rep | Revenue | Quota % | Deals │
├─────────────────────────────────────────┤
│ Performance Distribution (Box Plot)     │
│ [Revenue by rep with quartiles]         │
└─────────────────────────────────────────┘
```

**4. Design Principles:**

1. **Most important info at top**: KPIs first
2. **Use color strategically**: 
   - Green: Above target
   - Yellow: At risk (80-100% of target)
   - Red: Below target (<80%)
3. **Consistent formatting**: Same metrics formatted same way
4. **Interactive filters**: Date range, region, product
5. **Drill-down capability**: Click to see details
6. **Mobile-friendly**: Responsive design
7. **Fast load time**: <3 seconds
8. **Refresh schedule**: Real-time or hourly

**5. SQL for Dashboard:**

```sql
-- KPI Summary
SELECT 
    SUM(revenue) as total_revenue,
    SUM(quota) as total_quota,
    ROUND(SUM(revenue) * 100.0 / SUM(quota), 1) as quota_attainment,
    COUNT(DISTINCT CASE WHEN status = 'Won' THEN deal_id END) as deals_won,
    COUNT(DISTINCT CASE WHEN status IN ('Won', 'Lost') THEN deal_id END) as total_closed,
    ROUND(COUNT(DISTINCT CASE WHEN status = 'Won' THEN deal_id END) * 100.0 / 
          COUNT(DISTINCT CASE WHEN status IN ('Won', 'Lost') THEN deal_id END), 1) as win_rate,
    ROUND(AVG(CASE WHEN status = 'Won' THEN deal_value END), 0) as avg_deal_size
FROM sales_data
WHERE close_date >= DATE_TRUNC('month', CURRENT_DATE);

-- Revenue Trend
SELECT 
    DATE_TRUNC('month', close_date) as month,
    SUM(revenue) as actual_revenue,
    SUM(quota) as target_revenue
FROM sales_data
WHERE close_date >= CURRENT_DATE - INTERVAL '12 months'
GROUP BY month
ORDER BY month;

-- Pipeline by Stage
SELECT 
    stage,
    COUNT(*) as deal_count,
    SUM(deal_value) as pipeline_value,
    AVG(days_in_stage) as avg_days_in_stage
FROM pipeline
WHERE status = 'Open'
GROUP BY stage
ORDER BY stage_order;

-- Team Leaderboard
SELECT 
    rep_name,
    SUM(revenue) as revenue,
    SUM(quota) as quota,
    ROUND(SUM(revenue) * 100.0 / SUM(quota), 1) as quota_pct,
    COUNT(DISTINCT deal_id) as deals_closed,
    RANK() OVER (ORDER BY SUM(revenue) DESC) as rank
FROM sales_data
WHERE close_date >= DATE_TRUNC('quarter', CURRENT_DATE)
GROUP BY rep_name
ORDER BY revenue DESC;
```

**6. Success Metrics:**

- **Adoption rate**: % of sales team using dashboard weekly
- **Time saved**: Reduction in time spent creating reports
- **Decision impact**: # of decisions made using dashboard insights
- **User satisfaction**: Survey score (1-10)
- **Data accuracy**: % of metrics matching source systems

---

## Key Takeaways for Case Studies

1. **Ask clarifying questions**: Don't jump to solutions
2. **Structure your thinking**: Use frameworks
3. **Be hypothesis-driven**: Form hypotheses, then test
4. **Think about data**: What data do you need? Is it available?
5. **Consider limitations**: Assumptions, data quality, biases
6. **Quantify impact**: Always estimate business value
7. **Be actionable**: Recommendations should be specific
8. **Communicate clearly**: Use visuals, tell a story
9. **Think end-to-end**: From problem to implementation
10. **Practice out loud**: Explain your thinking process
