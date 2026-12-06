# E-Commerce Sales Analysis Using Power BI

## 1. Project Overview

This project focuses on analysing e-commerce sales data using Microsoft Power BI. It involves data preparation, data modelling, DAX calculations and interactive data visualisation to evaluate sales performance, profitability and target achievement.

The objective is to transform raw sales data into meaningful business insights through an interactive dashboard.

## 2. Project Objectives

- Clean and transform the supplied datasets.
- Establish appropriate relationships between data tables.
- Create calculated columns using DAX.
- Develop measures to analyse sales and profitability.
- Compare actual sales against sales targets.
- Analyse monthly sales trends and geographical sales distribution.
- Build an interactive dashboard for business analysis.

## 3. Dataset Description

Three CSV files were used:

| Dataset | Description |
|---|---|
| List of Orders | Order dates, customer names, states and cities |
| Order Details | Product categories, sub-categories, quantities, amounts and profits |
| Sales Target | Monthly sales targets by category |

## 4. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Visualization

## 5. Data Modelling

The data model was developed using dimension and fact tables with appropriate one-to-many relationships.

Key relationships include:

- List of Orders → Order Details
- Category → Order Details
- Category → Sales Target
- Month → List of Orders
- Month → Sales Target

Separate Category and Month dimension tables were created to support consistent filtering and analysis.

## 6. Calculated Columns

The following calculated columns were created in the Order Details table.

### Category Type
Combines Category and Sub-Category.

```DAX
Category Type =
'Order Details'[Category] & " - " &
'Order Details'[Sub-Category]
```

### Revenue per Order
Calculates revenue using Amount multiplied by Quantity.

```DAX
Revenue per Order =
'Order Details'[Amount] *
'Order Details'[Quantity]
```

### Sales Category
Classifies sales amounts as Above Average or Below Average.

```DAX
Sales Category =
VAR AverageAmount =
    AVERAGE('Order Details'[Amount])
RETURN
    IF(
        'Order Details'[Amount] > AverageAmount,
        "Above Average",
        "Below Average"
    )
```

## 7. DAX Measures

### Order Count

```DAX
Order Count =
DISTINCTCOUNT('Order Details'[Order ID])
```

### Average Profit in Delhi

```DAX
Average Profit in Delhi =
CALCULATE(
    AVERAGE('Order Details'[Profit]),
    'List of Orders'[City] = "Delhi"
)
```

### YTD Sales

Calculates cumulative sales from the earliest order date through the current order date.

```DAX
YTD Sales =
VAR CurrentDate =
    MAX('List of Orders'[Order Date])
RETURN
    CALCULATE(
        SUM('Order Details'[Amount]),
        FILTER(
            ALL('List of Orders'[Order Date]),
            'List of Orders'[Order Date] <= CurrentDate
        )
    )
```

### Total Sales

```DAX
Total Sales =
SUM('Order Details'[Amount])
```

### Total Sales Target

```DAX
Total Sales Target =
SUM('Sales target'[Target])
```

### Max Profit Margin

```DAX
Max Profit Margin =
MAXX(
    'Order Details',
    DIVIDE(
        'Order Details'[Profit],
        'Order Details'[Amount]
    )
)
```

## 8. Dashboard Visualizations

The interactive dashboard includes the following visualisations:

1. **Sales Target Achievement by Category** – Clustered column chart comparing actual sales with sales targets.
2. **Max Profit Margin by Sub-Category** – Donut chart analysing maximum profit margins.
3. **Monthly Sales Trend** – Line chart showing monthly sales performance.
4. **Comparison of Profit and Quantity by Sub-Category** – Scatter chart examining the relationship between profit and quantity.
5. **Total Sales Amount and Target** – KPI cards comparing total sales and sales targets.
6. **Minimum Sales Target by Category** – Table displaying the minimum target for each category.
7. **Sales Performance Matrix** – Matrix comparing actual sales and targets across categories and months.
8. **Geographic Sales Analysis by City** – Map visualising geographical sales distribution.
9. **Sales Distribution by Sub-Category** – Treemap representing sales distribution.
10. **Order Count Analysis by State** – Funnel chart showing order distribution across states.

## 9. Interactive Dashboard Features

- Category slicer
- Month slicer
- KPI cards
- Interactive charts and visualisations
- Category-wise and monthly sales comparisons

## 10. Dataset Limitation

The supplied datasets do not contain a Segment field. Therefore, the minimum sales target analysis was presented by Category as an alternative to the requested Segment-based analysis.

## 11. Project Outcome

The project demonstrates the application of Power BI, data modelling, Power Query and DAX to perform e-commerce sales analysis.

The final dashboard provides an interactive overview of sales performance, profitability, order distribution, geographical patterns and target achievement.

---

**Project:** Power BI Assignment 2 – DAX & Data Visualization  
**Domain:** E-Commerce Sales Analysis  
**Tool:** Microsoft Power BI Desktop
