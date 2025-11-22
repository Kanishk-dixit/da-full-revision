# Data Visualization & Tableau Interview Questions

## Data Visualization Principles

### Q1: What makes a good data visualization?

**Answer:**
A good visualization should:

1. **Tell a clear story**: One main message, easy to understand
2. **Be accurate**: No misleading scales or cherry-picked data
3. **Be simple**: Remove unnecessary elements (chart junk)
4. **Use appropriate chart type**: Match visualization to data type
5. **Be accessible**: Color-blind friendly, readable fonts
6. **Provide context**: Labels, titles, sources, benchmarks
7. **Guide the eye**: Use color, size, position strategically
8. **Be honest**: Show uncertainty, limitations, full picture

**Bad practices to avoid:**
- Truncated Y-axis (makes differences look bigger)
- 3D charts (distort perception)
- Too many colors (confusing)
- Pie charts with >5 slices (hard to compare)
- Dual Y-axes (can be misleading)

### Q2: When to use which chart type?

**Comparison:**
- **Bar chart**: Compare categories (horizontal for long labels)
- **Column chart**: Compare categories over time
- **Grouped bar**: Compare multiple metrics across categories
- **Bullet chart**: Compare actual vs. target

**Trend:**
- **Line chart**: Show trend over time (continuous data)
- **Area chart**: Show cumulative trend
- **Sparkline**: Mini trend chart (in-line with text)

**Distribution:**
- **Histogram**: Show frequency distribution
- **Box plot**: Show quartiles and outliers
- **Violin plot**: Show distribution shape

**Relationship:**
- **Scatter plot**: Show correlation between two variables
- **Bubble chart**: Scatter plot with third dimension (size)
- **Heatmap**: Show correlation matrix or intensity

**Composition:**
- **Stacked bar**: Show parts of whole over categories
- **Pie chart**: Show parts of whole (<5 slices only!)
- **Treemap**: Show hierarchical composition
- **Waterfall**: Show cumulative effect of sequential values

**Comparison over time:**
- **Line chart**: Multiple lines for different categories
- **Small multiples**: Same chart repeated for each category

### Q3: Explain the data-ink ratio

**Answer:**
Coined by Edward Tufte, data-ink ratio is:

```
Data-ink ratio = Data ink / Total ink used in graphic
```

**Principle**: Maximize the proportion of ink used to display actual data, minimize non-data ink.

**Remove:**
- Unnecessary gridlines
- Redundant labels
- Decorative elements
- 3D effects
- Heavy borders
- Background colors

**Keep:**
- Data points
- Essential labels
- Axis labels
- Title
- Legend (if needed)

**Example:**
```
Bad: Heavy gridlines, 3D bars, gradient fills, drop shadows
Good: Light gridlines (or none), flat bars, white background, clear labels
```

## Tableau Specific Questions

### Q4: What is Tableau and why use it?

**Answer:**
Tableau is a business intelligence and data visualization tool that allows users to create interactive dashboards and reports.

**Advantages:**
- **Drag-and-drop interface**: No coding required
- **Fast**: In-memory data engine
- **Interactive**: Filters, drill-downs, tooltips
- **Connects to many sources**: Databases, Excel, cloud services
- **Beautiful visualizations**: Professional-looking charts
- **Sharing**: Tableau Server/Online for collaboration
- **Mobile-friendly**: Responsive dashboards

**When to use:**
- Business users need self-service analytics
- Need interactive dashboards
- Want to explore data visually
- Need to share insights with stakeholders

**When NOT to use:**
- Need complex statistical modeling (use Python/R)
- Need to automate data pipelines (use ETL tools)
- Working with extremely large datasets (>10M rows, consider aggregation)

### Q5: Explain Tableau architecture

**Answer:**

**Components:**
1. **Tableau Desktop**: Development environment for creating visualizations
2. **Tableau Server**: On-premise sharing and collaboration platform
3. **Tableau Online**: Cloud-based version of Server
4. **Tableau Reader**: Free tool to view .twb files
5. **Tableau Public**: Free cloud platform (data is public)
6. **Tableau Prep**: Data preparation tool

**Data Connection:**
- **Live Connection**: Queries database in real-time
- **Extract (.tde/.hyper)**: Snapshot of data, faster performance

**File Types:**
- **.twb**: Tableau Workbook (no data, just connections)
- **.twbx**: Packaged Workbook (includes data)
- **.tds**: Tableau Data Source
- **.tdsx**: Packaged Data Source

### Q6: Dimensions vs Measures in Tableau

**Answer:**

**Dimensions** (Blue pills):
- Categorical data
- Used to slice and dice data
- Examples: Product Name, Region, Date, Category
- Typically discrete
- Create headers in views

**Measures** (Green pills):
- Numerical data
- Aggregated (SUM, AVG, COUNT, etc.)
- Examples: Sales, Profit, Quantity
- Typically continuous
- Create axes in views

**Key difference:**
- Dimensions: "How do you want to look at it?"
- Measures: "What do you want to measure?"

**Example:**
```
Sales by Region
- Sales: Measure (what we're measuring)
- Region: Dimension (how we're grouping)
```

**Converting:**
- Can convert dimension to measure (e.g., COUNT of categories)
- Can convert measure to dimension (e.g., bin numerical data)

### Q7: Discrete vs Continuous in Tableau

**Answer:**

**Discrete** (Blue):
- Individual, separate values
- Creates headers (labels)
- Examples: Categories, dates as labels (Year, Quarter)
- Results in separate marks

**Continuous** (Green):
- Infinite range of values
- Creates axes
- Examples: Sales, Profit, dates as timeline
- Results in connected marks (lines)

**Example with dates:**
```
Discrete Date: Jan | Feb | Mar | Apr (separate bars)
Continuous Date: ─────────────────── (line chart)
```

**Tip**: Right-click field to toggle between discrete and continuous

### Q8: Calculated Fields in Tableau

**Answer:**

**Basic calculations:**
```
// Profit Margin
[Profit] / [Sales]

// Profit per Unit
[Profit] / [Quantity]

// Year over Year Growth
(SUM([Sales]) - LOOKUP(SUM([Sales]), -1)) / LOOKUP(SUM([Sales]), -1)

// Conditional
IF [Sales] > 1000 THEN "High" 
ELSEIF [Sales] > 500 THEN "Medium" 
ELSE "Low" 
END

// CASE statement
CASE [Region]
    WHEN "East" THEN "Eastern Region"
    WHEN "West" THEN "Western Region"
    ELSE "Other"
END
```

**Aggregation functions:**
```
SUM([Sales])
AVG([Profit])
COUNT([Order ID])
COUNTD([Customer ID])  // Count distinct
MIN([Date])
MAX([Date])
MEDIAN([Sales])
STDEV([Profit])
```

**String functions:**
```
UPPER([Name])
LOWER([Email])
LEFT([Product], 3)
RIGHT([Product], 4)
MID([Product], 2, 5)
CONTAINS([Product], "Chair")
SPLIT([Name], " ", 1)  // First name
LEN([Description])
TRIM([Name])
```

**Date functions:**
```
TODAY()
NOW()
DATEADD('month', 3, [Order Date])
DATEDIFF('day', [Order Date], [Ship Date])
DATEPART('year', [Order Date])
DATETRUNC('month', [Order Date])
YEAR([Order Date])
MONTH([Order Date])
DAY([Order Date])
WEEKDAY([Order Date])
```

**Logical functions:**
```
IF [Sales] > 1000 THEN "High" ELSE "Low" END
IIF([Sales] > 1000, "High", "Low")  // Shorthand
IFNULL([Profit], 0)
ISNULL([Profit])
ZN([Profit])  // Zero if null
```

### Q9: LOD Expressions (Level of Detail)

**Answer:**

LOD expressions compute values at different levels of granularity.

**Types:**

**1. FIXED**: Compute at specific dimension level
```
// Total sales per customer (regardless of view level)
{FIXED [Customer ID] : SUM([Sales])}

// Average sales per customer
{FIXED [Customer ID] : SUM([Sales])} 
Then: AVG([Calculated Field])

// First purchase date per customer
{FIXED [Customer ID] : MIN([Order Date])}
```

**2. INCLUDE**: Add dimensions to view level
```
// Sales per customer, including Region
{INCLUDE [Region] : SUM([Sales])}
```

**3. EXCLUDE**: Remove dimensions from view level
```
// Total sales excluding Product dimension
{EXCLUDE [Product] : SUM([Sales])}
```

**Common use cases:**

**Customer cohort analysis:**
```
// First purchase date
{FIXED [Customer ID] : MIN([Order Date])}

// Cohort (year-month of first purchase)
DATETRUNC('month', {FIXED [Customer ID] : MIN([Order Date])})

// Is repeat customer?
{FIXED [Customer ID] : COUNTD([Order ID])} > 1
```

**Percent of total:**
```
// Sales as % of total
SUM([Sales]) / {FIXED : SUM([Sales])}

// Sales as % of category total
SUM([Sales]) / {FIXED [Category] : SUM([Sales])}
```

**Ranking:**
```
// Rank products by sales
{FIXED [Product] : SUM([Sales])}
Then use RANK() table calculation
```

### Q10: Table Calculations

**Answer:**

Table calculations perform computations on values already in the view.

**Common table calculations:**

**Running Total:**
```
RUNNING_SUM(SUM([Sales]))
```

**Percent of Total:**
```
SUM([Sales]) / TOTAL(SUM([Sales]))
```

**Percent Difference:**
```
(SUM([Sales]) - LOOKUP(SUM([Sales]), -1)) / LOOKUP(SUM([Sales]), -1)
```

**Moving Average:**
```
WINDOW_AVG(SUM([Sales]), -2, 0)  // 3-period moving average
```

**Rank:**
```
RANK(SUM([Sales]))
RANK_UNIQUE(SUM([Sales]))
RANK_DENSE(SUM([Sales]))
```

**Index:**
```
INDEX()  // Position in partition (1, 2, 3, ...)
```

**Lookup:**
```
LOOKUP(SUM([Sales]), -1)  // Previous value
LOOKUP(SUM([Sales]), 1)   // Next value
```

**First/Last:**
```
FIRST()  // Offset from first row
LAST()   // Offset from last row
```

**Example: Year-over-Year Growth**
```
// Assuming you have Year on columns and Sales on rows
(SUM([Sales]) - LOOKUP(SUM([Sales]), -1)) / LOOKUP(SUM([Sales]), -1)

// Format as percentage
// Compute using: Table (across)
```

**Example: Percent of Total by Category**
```
SUM([Sales]) / TOTAL(SUM([Sales]))

// Compute using: Category (to get % within each category)
```

### Q11: Parameters in Tableau

**Answer:**

Parameters are dynamic values that can be used in calculations, filters, and reference lines.

**Creating a parameter:**
1. Right-click in Data pane > Create Parameter
2. Set data type, allowable values, current value
3. Show parameter control for user interaction

**Use cases:**

**1. Dynamic measure selection:**
```
// Create parameter: Metric (List: Sales, Profit, Quantity)

// Create calculated field: Selected Metric
CASE [Metric]
    WHEN "Sales" THEN SUM([Sales])
    WHEN "Profit" THEN SUM([Profit])
    WHEN "Quantity" THEN SUM([Quantity])
END

// Use [Selected Metric] in view
```

**2. Top N filter:**
```
// Create parameter: Top N (Integer, 1-20, default 10)

// Create calculated field: Top N Products
RANK(SUM([Sales])) <= [Top N]

// Add to Filters, set to True
```

**3. Date range:**
```
// Create parameter: Days Back (Integer, 7-365, default 30)

// Create calculated field: In Date Range
[Order Date] >= TODAY() - [Days Back]

// Add to Filters, set to True
```

**4. What-if analysis:**
```
// Create parameter: Price Increase % (Float, 0-50, default 10)

// Create calculated field: Projected Revenue
SUM([Sales]) * (1 + [Price Increase %] / 100)
```

**5. Dynamic reference line:**
```
// Create parameter: Target Sales (Integer, 0-1000000, default 500000)

// Add reference line to chart, use [Target Sales] parameter
```

### Q12: Filters in Tableau

**Answer:**

**Order of operations (Query Pipeline):**
1. Extract Filters
2. Data Source Filters
3. Context Filters
4. Dimension Filters
5. Measure Filters
6. Table Calc Filters

**Filter types:**

**1. Extract Filter**: Applied when creating extract
- Use: Reduce extract size
- Example: Only last 2 years of data

**2. Data Source Filter**: Applied to entire data source
- Use: Security, reduce data processed
- Example: Filter to specific region for regional dashboard

**3. Context Filter**: Creates temporary table
- Use: Improve performance, create dependent filters
- Example: Filter to Top 10 products, then filter by category

**4. Dimension Filter**: Filter categorical data
- Use: Most common filter type
- Example: Filter to specific categories

**5. Measure Filter**: Filter numerical data
- Use: Filter by aggregated values
- Example: Show only products with Sales > $10,000

**6. Table Calc Filter**: Filter after table calculations
- Use: Filter on calculated results
- Example: Show only Top 5 after ranking

**Filter types by selection:**
- **General**: Select from list
- **Wildcard**: Text matching
- **Condition**: Based on formula
- **Top**: Top/Bottom N by measure

**Quick Filters**: User-facing filters
- Single Value (list)
- Single Value (dropdown)
- Multiple Values (list)
- Multiple Values (dropdown)
- Multiple Values (custom list)
- Slider
- Wildcard Match

### Q13: Actions in Tableau

**Answer:**

Actions create interactivity in dashboards.

**Types:**

**1. Filter Action**: Click to filter other sheets
```
Setup:
- Dashboard > Actions > Add Action > Filter
- Source: Sheet 1
- Target: Sheet 2
- Run on: Select, Hover, or Menu
- Clearing selection: Show all values / Keep filtered values / Exclude all values
```

**2. Highlight Action**: Click to highlight related marks
```
Setup:
- Dashboard > Actions > Add Action > Highlight
- Highlights marks with same dimension value across sheets
```

**3. URL Action**: Click to open URL
```
Setup:
- Dashboard > Actions > Add Action > Go to URL
- URL: https://www.google.com/search?q=<Product Name>
- Use <Field Name> to insert field values
```

**4. Go to Sheet Action**: Navigate to another sheet/dashboard
```
Setup:
- Dashboard > Actions > Add Action > Go to Sheet
- Use for drill-down functionality
```

**5. Change Parameter Action**: Click to change parameter value
```
Setup:
- Dashboard > Actions > Add Action > Change Parameter
- Click mark to update parameter
```

**6. Change Set Action**: Click to add/remove from set
```
Setup:
- Dashboard > Actions > Add Action > Change Set
- Use for dynamic set membership
```

**Common use case: Drill-down**
```
Dashboard 1: Sales by Region (map)
↓ (Filter Action)
Dashboard 2: Sales by Product in selected Region
↓ (Filter Action)
Dashboard 3: Order details for selected Product
```

### Q14: Sets in Tableau

**Answer:**

Sets are custom fields that define a subset of data based on conditions.

**Types:**

**1. Constant Set**: Manually select members
```
- Right-click dimension > Create > Set
- Select specific values
- Use: Highlight specific products, customers, etc.
```

**2. Computed Set**: Based on condition
```
- Right-click dimension > Create > Set
- Condition: By field (e.g., Sales > 10000)
- Use: Dynamic grouping based on criteria
```

**3. Top N Set**: Top/Bottom N by measure
```
- Right-click dimension > Create > Set
- Top: By field (e.g., Top 10 by Sales)
- Use: Focus on top performers
```

**Set actions:**
- **IN/OUT**: Binary (member or not)
- **Combined Sets**: Union, Intersection, Difference

**Use cases:**

**1. Highlight top performers:**
```
Create set: Top 10 Products by Sales
Use in color: IN/OUT of set
```

**2. Compare set vs rest:**
```
Rows: [Top 10 Products Set]
Columns: SUM([Sales])
Shows: In Set vs Out of Set
```

**3. Dynamic set with action:**
```
Create set: Selected Products
Add Set Action: Click to add/remove from set
Use set to filter other views
```

### Q15: Dashboard Best Practices

**Answer:**

**Layout:**
1. **F-pattern**: Most important info top-left
2. **Z-pattern**: For simpler dashboards
3. **Golden ratio**: Aesthetically pleasing proportions
4. **White space**: Don't cram everything
5. **Alignment**: Use grid, align objects
6. **Consistent sizing**: Similar charts same size

**Design:**
1. **Color**: Use brand colors, limit to 5-7 colors
2. **Fonts**: Max 2 font families, consistent sizes
3. **Titles**: Clear, descriptive
4. **Legends**: Only if needed, consider direct labeling
5. **Tooltips**: Add context, format nicely
6. **Filters**: Group related filters, use dropdowns for many values

**Performance:**
1. **Extracts**: Use instead of live for large data
2. **Aggregation**: Aggregate at data source when possible
3. **Filters**: Use context filters, data source filters
4. **Calculations**: Avoid complex calculations in view
5. **Limit marks**: <1000 marks per sheet
6. **Hide unused fields**: Reduce metadata

**Interactivity:**
1. **Actions**: Use filter actions for drill-down
2. **Parameters**: Allow user customization
3. **Tooltips**: Show details on hover
4. **Highlighting**: Use highlight actions
5. **Mobile**: Design for mobile if needed

**Content:**
1. **One message per dashboard**: Don't try to show everything
2. **Context**: Add text, annotations, reference lines
3. **Hierarchy**: Most important metrics prominent
4. **Consistency**: Same metrics formatted same way
5. **Actionable**: Insights should drive decisions

**Testing:**
1. **Different data**: Test with various filters
2. **Edge cases**: Null values, zeros, extremes
3. **Performance**: Load time <5 seconds
4. **Mobile**: Test on different devices
5. **User feedback**: Get input from actual users

### Q16: Common Tableau Interview Questions

**Q: How do you optimize Tableau performance?**

**Answer:**
1. **Use extracts** instead of live connections
2. **Filter data** at source (data source filters, extract filters)
3. **Aggregate data** before bringing into Tableau
4. **Use context filters** to create temp tables
5. **Limit marks** displayed (<1000 per sheet)
6. **Avoid complex calculations** in view (pre-calculate if possible)
7. **Hide unused fields** to reduce metadata
8. **Use fixed LODs** instead of table calculations when possible
9. **Optimize joins** (use relationships in Tableau 2020+)
10. **Materialize calculations** (extract with calculated fields)

**Q: Difference between joining and blending?**

**Answer:**

**Joining:**
- Combines tables at row level
- Happens at data source level
- All data in one table
- Use when: Tables have common key, same database

**Blending:**
- Combines data from different sources
- Happens at aggregate level
- Data stays separate
- Use when: Different databases, different granularity

**Example:**
```
Join: Combine Orders and Customers tables on Customer ID
Blend: Combine Sales data (SQL) with Target data (Excel)
```

**Q: What are Tableau relationships?**

**Answer:**
Introduced in Tableau 2020.2, relationships are a new way to combine tables.

**Advantages over joins:**
- More flexible (don't need to specify join type)
- Preserve LOD (don't duplicate rows)
- Easier to use (drag and drop)
- Better performance

**How it works:**
- Define relationships between tables
- Tableau queries only needed tables
- Aggregates at appropriate level

**When to use:**
- Default method for combining tables
- When tables have different levels of detail
- When you want flexibility

**When to use joins instead:**
- Need to filter on joined table before aggregation
- Need to combine rows (UNION)
- Working with spatial data

## Key Takeaways

1. **Understand visualization principles**: Choose right chart, remove clutter
2. **Know Tableau basics**: Dimensions vs measures, discrete vs continuous
3. **Master calculations**: Calculated fields, LODs, table calculations
4. **Use parameters**: Dynamic, interactive dashboards
5. **Understand filters**: Order of operations, types
6. **Create actions**: Interactivity, drill-down
7. **Optimize performance**: Extracts, aggregation, filters
8. **Design well**: Layout, color, white space
9. **Practice**: Build dashboards, explore data
10. **Tell stories**: Insights should drive decisions
