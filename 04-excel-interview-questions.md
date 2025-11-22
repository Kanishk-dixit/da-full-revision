# Excel Interview Questions for Data Analysts

## Essential Formulas

### Q1: VLOOKUP vs XLOOKUP vs INDEX-MATCH

**VLOOKUP**: Look up value in leftmost column, return value from specified column
```excel
=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
=VLOOKUP(A2, Products!A:D, 3, FALSE)
```
**Limitations**: Only searches left to right, breaks if columns are inserted

**XLOOKUP** (Excel 365): More flexible, searches any direction
```excel
=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found])
=XLOOKUP(A2, Products!A:A, Products!D:D, "Not Found")
```

**INDEX-MATCH**: Most flexible, works in any Excel version
```excel
=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))
=INDEX(Products!D:D, MATCH(A2, Products!A:A, 0))
```

**When to use**:
- VLOOKUP: Simple left-to-right lookups
- XLOOKUP: Excel 365, need flexibility
- INDEX-MATCH: Complex lookups, older Excel versions

### Q2: SUMIF, SUMIFS, COUNTIF, COUNTIFS

**SUMIF**: Sum based on one condition
```excel
=SUMIF(range, criteria, [sum_range])
=SUMIF(A:A, "Electronics", B:B)  // Sum sales for Electronics
```

**SUMIFS**: Sum based on multiple conditions
```excel
=SUMIFS(sum_range, criteria_range1, criteria1, criteria_range2, criteria2)
=SUMIFS(C:C, A:A, "Electronics", B:B, ">1000")
```

**COUNTIF**: Count cells meeting one condition
```excel
=COUNTIF(range, criteria)
=COUNTIF(A:A, ">100")
```

**COUNTIFS**: Count cells meeting multiple conditions
```excel
=COUNTIFS(criteria_range1, criteria1, criteria_range2, criteria2)
=COUNTIFS(A:A, "Electronics", B:B, ">1000")
```

**AVERAGEIF/AVERAGEIFS**: Similar logic for averages
```excel
=AVERAGEIF(A:A, "Electronics", B:B)
=AVERAGEIFS(C:C, A:A, "Electronics", B:B, ">1000")
```

### Q3: IF, IFS, and Nested IF

**IF**: Basic conditional logic
```excel
=IF(logical_test, value_if_true, value_if_false)
=IF(A2>100, "High", "Low")
```

**Nested IF**: Multiple conditions
```excel
=IF(A2>100, "High", IF(A2>50, "Medium", "Low"))
```

**IFS** (Excel 2016+): Cleaner multiple conditions
```excel
=IFS(condition1, value1, condition2, value2, condition3, value3)
=IFS(A2>100, "High", A2>50, "Medium", A2>0, "Low", TRUE, "Invalid")
```

**Combined with AND/OR**:
```excel
=IF(AND(A2>100, B2="Active"), "Qualified", "Not Qualified")
=IF(OR(A2>100, B2="Premium"), "Eligible", "Not Eligible")
```

### Q4: TEXT Functions

**CONCATENATE / CONCAT / TEXTJOIN**:
```excel
=CONCATENATE(A2, " ", B2)  // Old method
=CONCAT(A2, " ", B2)       // Newer
=A2&" "&B2                 // Simplest
=TEXTJOIN(", ", TRUE, A2:A10)  // Join with delimiter, ignore blanks
```

**LEFT, RIGHT, MID**:
```excel
=LEFT(A2, 5)          // First 5 characters
=RIGHT(A2, 3)         // Last 3 characters
=MID(A2, 3, 4)        // 4 characters starting at position 3
```

**TRIM, UPPER, LOWER, PROPER**:
```excel
=TRIM(A2)             // Remove extra spaces
=UPPER(A2)            // CONVERT TO UPPERCASE
=LOWER(A2)            // convert to lowercase
=PROPER(A2)           // Convert To Title Case
```

**FIND, SEARCH, LEN**:
```excel
=FIND("@", A2)        // Position of @ (case-sensitive)
=SEARCH("@", A2)      // Position of @ (case-insensitive)
=LEN(A2)              // Length of text
```

**SUBSTITUTE, REPLACE**:
```excel
=SUBSTITUTE(A2, "old", "new")     // Replace all occurrences
=REPLACE(A2, 1, 3, "new")         // Replace starting at position 1, 3 chars
```

### Q5: Date and Time Functions

**TODAY, NOW**:
```excel
=TODAY()              // Current date
=NOW()                // Current date and time
```

**DATE, YEAR, MONTH, DAY**:
```excel
=DATE(2024, 12, 25)   // Create date
=YEAR(A2)             // Extract year
=MONTH(A2)            // Extract month (1-12)
=DAY(A2)              // Extract day
```

**WEEKDAY, WEEKNUM**:
```excel
=WEEKDAY(A2)          // Day of week (1=Sunday)
=WEEKDAY(A2, 2)       // Day of week (1=Monday)
=WEEKNUM(A2)          // Week number of year
```

**DATEDIF**: Calculate difference between dates
```excel
=DATEDIF(start_date, end_date, "D")    // Days
=DATEDIF(start_date, end_date, "M")    // Months
=DATEDIF(start_date, end_date, "Y")    // Years
```

**EOMONTH, EDATE**:
```excel
=EOMONTH(A2, 0)       // Last day of month
=EDATE(A2, 3)         // Date 3 months from A2
```

**NETWORKDAYS**: Working days between dates
```excel
=NETWORKDAYS(start_date, end_date, [holidays])
```

### Q6: Logical Functions

**AND, OR, NOT**:
```excel
=AND(A2>100, B2<50)   // TRUE if both conditions are TRUE
=OR(A2>100, B2<50)    // TRUE if either condition is TRUE
=NOT(A2>100)          // Reverse the logic
```

**IFERROR, IFNA**:
```excel
=IFERROR(A2/B2, 0)    // Return 0 if error
=IFNA(VLOOKUP(...), "Not Found")  // Handle #N/A errors
```

**ISBLANK, ISNUMBER, ISTEXT**:
```excel
=ISBLANK(A2)          // Check if cell is empty
=ISNUMBER(A2)         // Check if cell contains number
=ISTEXT(A2)           // Check if cell contains text
```

## Pivot Tables

### Q7: Creating and Customizing Pivot Tables

**Steps to create**:
1. Select data range
2. Insert > PivotTable
3. Drag fields to Rows, Columns, Values, Filters

**Key features**:
- **Rows**: Categories to group by
- **Columns**: Additional grouping dimension
- **Values**: Metrics to calculate (sum, count, average)
- **Filters**: Limit data shown

**Calculated Fields**:
```
PivotTable Analyze > Fields, Items & Sets > Calculated Field
Name: Profit Margin
Formula: =Profit/Revenue
```

**Grouping dates**:
- Right-click date field > Group
- Group by: Days, Months, Quarters, Years

**Show values as**:
- % of Grand Total
- % of Row Total
- % of Column Total
- Difference From
- % Difference From
- Running Total

### Q8: Pivot Table Best Practices

**Interview answers**:
1. **Always use tables**: Convert range to table (Ctrl+T) before creating pivot
2. **Refresh data**: Right-click > Refresh when source data changes
3. **Use slicers**: Visual filters for better interactivity
4. **Format numbers**: Right-click values > Value Field Settings > Number Format
5. **Remove blanks**: Design tab > Report Layout > Show in Tabular Form
6. **Sort intelligently**: More Options > Sort by values
7. **Use calculated fields**: For custom metrics
8. **Group data**: Dates, numbers for better analysis

## Data Cleaning

### Q9: Remove Duplicates and Handle Blanks

**Remove Duplicates**:
- Data tab > Remove Duplicates
- Select columns to check for duplicates

**Find Duplicates**:
```excel
=COUNTIF($A$2:$A$100, A2)>1  // Mark duplicates
```

**Handle Blanks**:
```excel
=IF(ISBLANK(A2), "Missing", A2)
=IF(A2="", "Empty", A2)
```

**Fill blanks with value above**:
1. Select range
2. Ctrl+G > Special > Blanks
3. Type =A1 (cell above)
4. Ctrl+Enter

### Q10: Text to Columns

**Split data by delimiter**:
1. Select column
2. Data tab > Text to Columns
3. Choose Delimited (comma, space, etc.) or Fixed Width
4. Set delimiter and data types
5. Finish

**Formula alternative**:
```excel
// Excel 365
=TEXTSPLIT(A2, " ")  // Split by space

// Older Excel
=LEFT(A2, FIND(" ", A2)-1)   // First word
=RIGHT(A2, LEN(A2)-FIND(" ", A2))  // After first space
```

## Advanced Formulas

### Q11: Array Formulas (Ctrl+Shift+Enter)

**SUMPRODUCT**: Multiply arrays and sum
```excel
=SUMPRODUCT((A2:A100="Electronics")*(B2:B100))
// Sum sales for Electronics category
```

**Array SUM**:
```excel
{=SUM(IF(A2:A100="Electronics", B2:B100, 0))}
// Ctrl+Shift+Enter for curly braces
```

**Unique values count**:
```excel
=SUMPRODUCT(1/COUNTIF(A2:A100, A2:A100))
```

### Q12: Dynamic Arrays (Excel 365)

**FILTER**: Filter data based on conditions
```excel
=FILTER(A2:C100, B2:B100>1000)
// Return rows where column B > 1000
```

**SORT**: Sort data
```excel
=SORT(A2:C100, 2, -1)  // Sort by column 2, descending
```

**UNIQUE**: Get unique values
```excel
=UNIQUE(A2:A100)
```

**SEQUENCE**: Generate number sequence
```excel
=SEQUENCE(10)         // 1 to 10
=SEQUENCE(5, 3)       // 5 rows, 3 columns
```

**RANDARRAY**: Random numbers
```excel
=RANDARRAY(10, 1, 1, 100, TRUE)  // 10 random integers 1-100
```

### Q13: Power Query Basics

**What is Power Query?**
- ETL tool in Excel (Extract, Transform, Load)
- Clean and transform data before loading to Excel
- Repeatable and refreshable

**Common transformations**:
1. Remove columns
2. Filter rows
3. Change data types
4. Split columns
5. Merge queries (like SQL JOIN)
6. Append queries (like UNION)
7. Group by (like SQL GROUP BY)
8. Pivot/Unpivot columns

**Access**: Data tab > Get Data > From File/Database/Web

**M Language basics**:
```m
// Filter rows
= Table.SelectRows(Source, each [Sales] > 1000)

// Add custom column
= Table.AddColumn(Source, "Profit", each [Revenue] - [Cost])

// Group by
= Table.Group(Source, {"Category"}, {{"Total", each List.Sum([Sales]), type number}})
```

## Data Visualization

### Q14: Chart Types and When to Use

**Column/Bar Chart**: Compare categories
- Use when: Comparing values across categories
- Example: Sales by region

**Line Chart**: Show trends over time
- Use when: Time series data
- Example: Monthly revenue trend

**Pie Chart**: Show composition (use sparingly!)
- Use when: Parts of a whole, <7 categories
- Example: Market share

**Scatter Plot**: Show correlation
- Use when: Relationship between two variables
- Example: Price vs. Sales

**Combo Chart**: Multiple metrics with different scales
- Use when: Comparing metrics with different units
- Example: Revenue (bars) and Profit Margin % (line)

**Waterfall Chart**: Show cumulative effect
- Use when: Breaking down changes
- Example: Revenue bridge (starting revenue + increases - decreases = ending revenue)

### Q15: Chart Best Practices

**Interview answers**:
1. **Choose right chart type** for the data story
2. **Remove chart junk**: Gridlines, 3D effects, unnecessary labels
3. **Use consistent colors**: Brand colors, color-blind friendly
4. **Label axes clearly**: Include units
5. **Add data labels** when needed for precision
6. **Sort data logically**: Descending for bars, chronological for lines
7. **Use appropriate scale**: Start at 0 for bars, not always for lines
8. **Add title and source**: Context is key
9. **Highlight key insights**: Use color or annotations
10. **Keep it simple**: One message per chart

## Conditional Formatting

### Q16: Common Conditional Formatting Rules

**Highlight cells**:
- Greater than / Less than
- Between
- Equal to
- Text that contains
- Dates occurring

**Top/Bottom rules**:
- Top 10 items
- Above average
- Below average

**Data bars**: Visual bars in cells
**Color scales**: Gradient based on values
**Icon sets**: Traffic lights, arrows, etc.

**Custom formula**:
```excel
// Highlight entire row if status is "Complete"
=$E2="Complete"  // Apply to range A2:F100

// Highlight duplicates
=COUNTIF($A$2:$A$100, A2)>1

// Highlight weekends
=WEEKDAY(A2, 2)>5
```

## Keyboard Shortcuts

### Q17: Essential Excel Shortcuts

**Navigation**:
- Ctrl+Home: Go to A1
- Ctrl+End: Go to last used cell
- Ctrl+Arrow: Jump to edge of data
- Ctrl+Page Up/Down: Switch sheets

**Selection**:
- Ctrl+Shift+Arrow: Select to edge
- Ctrl+Space: Select entire column
- Shift+Space: Select entire row
- Ctrl+A: Select all

**Editing**:
- F2: Edit cell
- Ctrl+D: Fill down
- Ctrl+R: Fill right
- Ctrl+; : Insert today's date
- Ctrl+Shift+; : Insert current time
- Alt+Enter: New line in cell

**Formatting**:
- Ctrl+1: Format cells dialog
- Ctrl+Shift+$: Currency format
- Ctrl+Shift+%: Percentage format
- Ctrl+Shift+#: Date format

**Formulas**:
- F4: Toggle absolute/relative references
- Ctrl+`: Show formulas
- Alt+=: AutoSum
- Ctrl+Shift+Enter: Array formula

## Performance & Best Practices

### Q18: Optimize Large Excel Files

**Interview answers**:
1. **Avoid volatile functions**: NOW(), TODAY(), RAND(), OFFSET()
2. **Use tables**: Structured references, auto-expand
3. **Limit formatting**: Conditional formatting can slow down
4. **Use Power Query**: Instead of formulas for transformations
5. **Remove unused cells**: Ctrl+End should be near actual data
6. **Convert formulas to values**: When calculation not needed
7. **Use 64-bit Excel**: For large datasets
8. **Disable automatic calculation**: Formulas tab > Calculation Options > Manual
9. **Use INDEX-MATCH**: Instead of VLOOKUP for large datasets
10. **Split large files**: Separate data and analysis

### Q19: Data Validation

**Create dropdown lists**:
1. Select cells
2. Data tab > Data Validation
3. Allow: List
4. Source: =A1:A10 or "Option1,Option2,Option3"

**Custom validation**:
```excel
// Allow only emails
=AND(ISNUMBER(FIND("@", A2)), ISNUMBER(FIND(".", A2)))

// Allow dates in future only
=A2>TODAY()

// Allow numbers between 1-100
=AND(A2>=1, A2<=100)
```

**Input message and error alert**:
- Input Message: Show hint when cell is selected
- Error Alert: Show message when invalid data entered

### Q20: Common Interview Scenarios

**Scenario 1: Calculate YoY growth**
```excel
=(This Year - Last Year) / Last Year
=B2/B1-1  // Format as percentage
```

**Scenario 2: Rank with ties**
```excel
=RANK.EQ(A2, $A$2:$A$100, 0)  // 0 for descending
=RANK.AVG(A2, $A$2:$A$100, 0) // Average rank for ties
```

**Scenario 3: Remove leading zeros**
```excel
=VALUE(A2)  // Convert text to number
```

**Scenario 4: Extract domain from email**
```excel
=MID(A2, FIND("@", A2)+1, LEN(A2))
```

**Scenario 5: Count unique values**
```excel
=SUMPRODUCT(1/COUNTIF(A2:A100, A2:A100))
// Or in Excel 365
=COUNTA(UNIQUE(A2:A100))
```

## Key Takeaways

1. **Master VLOOKUP/INDEX-MATCH**: Most common lookup questions
2. **Know Pivot Tables**: Essential for data analysis
3. **Understand formulas**: IF, SUMIFS, COUNTIFS, TEXT functions
4. **Data cleaning**: Remove duplicates, handle blanks, text to columns
5. **Conditional formatting**: Highlight insights
6. **Charts**: Choose right type, follow best practices
7. **Shortcuts**: Show efficiency
8. **Power Query**: Modern data transformation
9. **Performance**: Optimize large files
10. **Practical scenarios**: Practice real-world problems
