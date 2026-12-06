# E-Commerce Sales Analysis Using Power BI

An interactive business intelligence project developed using **Microsoft Power BI**, **DAX**, and data visualization techniques to analyse e-commerce sales performance, profitability, order distribution, and sales target achievement.

## Project Overview

This project focuses on analysing an e-commerce sales dataset to generate meaningful business insights through data cleaning, data modelling, DAX calculations, and interactive visualizations.

The dashboard provides an overview of sales performance across product categories, sub-categories, months, and geographical locations. It also enables users to compare actual sales against targets and examine order and profit patterns.

## Project Objectives

- Clean and transform the supplied datasets.
- Establish appropriate relationships between data tables.
- Create calculated columns using DAX.
- Develop measures for sales and profitability analysis.
- Compare actual sales with sales targets.
- Analyse monthly sales trends and geographical distribution.
- Build an interactive dashboard for business performance monitoring.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI | Data modelling and dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Calculated columns and measures |
| CSV | Source datasets |
| GitHub | Project documentation and version control |

## Dataset Description

The project uses three supplied datasets:

### 1. List of Orders
Contains order-level information, including:
- Order ID
- Order Date
- Customer Name
- State
- City

### 2. Order Details
Contains transaction-level information, including:
- Order ID
- Amount
- Profit
- Quantity
- Category
- Sub-Category

### 3. Sales Target
Contains monthly sales targets by category:
- Category
- Month of Order Date
- Target

## Data Preparation and Transformation

The datasets were imported into Power BI and prepared using Power Query and calculated columns.

Key preparation activities included:

- Removing blank records from the List of Orders dataset.
- Reviewing column names and data types.
- Preparing month-level date fields for time-based analysis.
- Creating supporting Category and Month dimension tables.
- Establishing relationships between the relevant tables.

## Data Modelling

The data model uses dimension and fact tables with active, one-to-many relationships and single-direction filtering.

The relationships include:

- List of Orders → Order Details
- Category → Order Details
- Category → Sales Target
- Month → List of Orders
- Month → Sales Target

No direct relationship was created between the two fact tables.

## DAX Calculations

### Calculated Columns

**1. Category Type**

Combines Category and Sub-Category into a single descriptive field.

**2. Revenue per Order**

Calculates revenue using Amount multiplied by Quantity.

**3. Sales Category**

Classifies records as Above Average or Below Average based on the Amount value compared with the average Amount.

### Measures

**1. Order Count**

Calculates the distinct number of orders.

**2. Average Profit in Delhi**

Calculates the average profit for orders placed in Delhi.

**3. YTD Sales**

Calculates cumulative sales from the earliest order date up to the current order date.

**Additional Measures**

- Total Sales
- Total Sales Target
- Max Profit Margin
- Minimum Target

## Dashboard Visualizations

The report contains the following nine analytical visualizations:

1. **Sales Target Achievement by Category** – Compares actual sales and sales targets across product categories.
2. **Max Profit Margin by Sub-Category** – Displays the maximum row-level profit margin across sub-categories.
3. **Monthly Sales Trend** – Illustrates the monthly movement of sales.
4. **Comparison of Profit and Quantity by Sub-Category** – Examines the relationship between quantity and profit.
5. **Comparison of Total Sales Amount and Target** – Presents total sales and total sales target using KPI cards.
6. **Sales Performance Matrix** – Compares actual sales and targets across categories and months.
7. **Geographic Sales Analysis** – Displays sales distribution by city on a map.
8. **Sales Distribution by Sub-Category** – Presents the contribution of sub-categories using a treemap.
9. **Order Count Analysis by State** – Displays order distribution across states using a funnel chart.

## Key Performance Indicators

The dashboard includes the following KPI cards:

- Order Count
- Total Sales
- Total Sales Target
- YTD Sales
- Average Profit in Delhi

## Interactive Features

The dashboard includes:

- Category slicer
- Month range slicer
- Interactive charts and visual filtering
- Category-wise and month-wise performance analysis

## Important Dataset Limitation

The supplied datasets do not contain a Segment field. Therefore, the minimum sales target is presented by Category as an alternative grouping. This limitation is disclosed rather than creating unsupported segment classifications.

## Project Files

| File | Description |
|---|---|
| `PowerBI/Power BI Assignment 2 DAX.pbix` | Complete Power BI report |
| `Screenshots/Dashboard_Screenshot.png` | Dashboard preview |

## Conclusion

This project demonstrates the application of Power BI for data preparation, data modelling, DAX-based calculations, and interactive business intelligence reporting.

The dashboard brings together sales, targets, profitability, order distribution, and geographical analysis to support a structured understanding of e-commerce performance.

## Dashboard Preview

![E-Commerce Sales Performance Dashboard](Screenshots/Dashboard_Screenshot.png)

---

**Project:** E-Commerce Sales Analysis  
**Platform:** Microsoft Power BI  
**Repository:** Power-BI-Ecommerce-Sales-Analysis
