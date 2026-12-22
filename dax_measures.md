# Week 3 — Day 2: DAX Basics

## Objective
To learn DAX expressions and create calculated columns and measures for business reporting using Power BI.

## 1. Total Sales Measure

```dax
Total Sales = SUM(financials[Sales Amount])
```

**Explanation:** Calculates the total sales amount from all rows in the financials table.

## 2. USA Sales Using CALCULATE()

```dax
USA Sales =
CALCULATE(
    SUM(financials[Sales Amount]),
    financials[Country] = "United States of America"
)
```

**Explanation:** CALCULATE applies a filter and calculates sales only for the United States of America.

## 3. Year-to-Date Sales Using DATESYTD()

```dax
YTD Sales =
CALCULATE(
    SUM(financials[Sales Amount]),
    DATESYTD(financials[Date])
)
```

**Explanation:** Calculates sales from the beginning of the year up to the current date in the evaluation context.

## 4. Running Total Using EARLIER()

```dax
Running Total =
CALCULATE(
    SUM(financials[Sales Amount]),
    FILTER(
        financials,
        financials[Date] <= EARLIER(financials[Date])
    )
)
```

**Explanation:** Calculates a cumulative sales total up to the current row's date. This expression is created as a calculated column because EARLIER uses row context.

## 5. Profit Margin Percentage

```dax
Profit Margin % =
DIVIDE(
    financials[Profit],
    financials[Sales Amount],
    0
) * 100
```

**Explanation:** Calculates profit as a percentage of sales. DIVIDE safely handles division by zero.

## Important DAX Concepts

### Measure
A measure calculates values dynamically based on filters and selections in a report.

Example: Total Sales.

### Calculated Column
A calculated column calculates a value for each row in a table and stores the result.

Example: Profit Margin %.

### Row Context
Row context means DAX evaluates an expression for the current row.

### Filter Context
Filter context means DAX calculates results based on applied filters, such as country, date, or product.

### Context Transition
Context transition happens when CALCULATE converts an existing row context into filter context.

## Conclusion
I practised DAX functions such as SUM(), CALCULATE(), DATESYTD(), FILTER(), EARLIER(), and DIVIDE(). I learned how to create measures and calculated columns for business reporting in Power BI.