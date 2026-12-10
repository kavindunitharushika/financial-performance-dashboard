# Financial Performance Dashboard | Power BI

## Project Overview

This project presents an interactive Financial Performance Dashboard developed using Microsoft Power BI to analyse revenue, costs, profitability, sales trends, and customer segment performance.

The dashboard provides a comprehensive overview of financial performance across different countries, products, and customer segments, supporting data-driven business decision-making.

## Dashboard Preview

## Dashboard Preview

![Financial Performance Dashboard](./Dashboard_Preview.png)

## Project Objectives

- Analyse overall financial performance using key financial indicators.
- Evaluate monthly revenue trends.
- Identify the most profitable countries and products.
- Analyse revenue contributions across customer segments.
- Enable interactive financial analysis through dynamic filtering.

## Dataset Description

- **Source:** Microsoft Financial Sample Dataset
- **Dataset file:** [Financial Sample.xlsx](./Financial%20Sample.xlsx)
- **Reporting Period:** September 2013 – December 2014
- **Number of Records:** 700
- **Number of Variables:** 16
- **Countries:** 5
- **Products:** 6
- **Customer Segments:** 5

Dataset source: [Microsoft Financial Sample Dataset](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download)

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Microsoft Excel
- Data Visualisation
- Financial Analysis

## Data Cleaning and Preparation

Data preparation was performed using Power Query Editor.

- Imported the financial dataset from Microsoft Excel.
- Examined column quality, distribution, and profiles.
- Checked for missing values and errors.
- Checked for duplicate records.
- Verified column data types.
- Prepared the dataset for financial analysis and visualisation.

## Financial Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Revenue | $118.73M |
| Total Cost of Goods Sold | $101.83M |
| Total Profit | $16.89M |
| Profit Margin | 14.23% |
| Total Units Sold | 1.13M |
| Total Discounts | $9.21M |

## DAX Measures

The following DAX measures were developed to calculate dynamic financial indicators.

### Total Revenue

```dax
Total Revenue = SUM(financials[ Sales])
```

### Total Cost

```dax
Total Cost = SUM(financials[COGS])
```

### Total Profit

```dax
Total Profit = SUM(financials[Profit])
```

### Profit Margin

```dax
Profit Margin = DIVIDE([Total Profit], [Total Revenue], 0)
```

### Total Units Sold

```dax
Total Units Sold = SUM(financials[Units Sold])
```

### Total Discounts

```dax
Total Discounts = SUM(financials[Discounts])
```

## Dashboard Features

### Financial KPI Cards

Six dynamic KPI cards provide a summary of revenue, cost, profit, profit margin, units sold, and discounts.

### Monthly Revenue Trend

A line chart illustrates monthly revenue fluctuations throughout the reporting period.

### Profit by Country

A horizontal bar chart compares profitability across five countries.

### Profit by Product

A column chart identifies the most profitable products.

### Revenue by Segment

A donut chart illustrates the revenue contribution of each customer segment.

### Interactive Filters

Four interactive slicers enable users to customise the financial analysis by:

- Year
- Country
- Product
- Customer Segment

The KPI cards and financial charts dynamically respond to selected filters.

## Key Financial Insights

- The business generated total revenue of approximately $118.73 million and total profit of $16.89 million during the reporting period.
- The overall profit margin was 14.23%.
- France was the most profitable country, generating approximately $3.8 million in profit.
- Paseo was the most profitable product, generating approximately $4.8 million in profit.
- Government was the largest revenue-generating customer segment, contributing 44.22% of total revenue.
- Government and Small Business together accounted for approximately 79.96% of total revenue.
- Total revenue for 2014 was approximately $92.31 million, with a profit margin of 14.10%.

## Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis
- Financial Performance Analysis
- DAX Measure Development
- KPI Development
- Interactive Dashboard Development
- Data Visualisation
- Business Insight Generation
- Analytical Thinking

## Repository Structure

```text
financial-performance-dashboard/
│
├── Financial_Performance_Dashboard.pbix
├── Financial Sample.xlsx
├── Dashboard_Preview.png
└── README.md
```

## How to Use

1. Download [Financial_Performance_Dashboard.pbix](./Financial_Performance_Dashboard.pbix) and, if needed, [Financial Sample.xlsx](./Financial%20Sample.xlsx).
2. Open the file using Microsoft Power BI Desktop.
3. Explore the financial KPI cards and visualisations.
4. Use the interactive slicers to filter financial performance.
5. Clear the slicer selections to return to the overall financial overview.
6. To refresh the data, update the Excel source path in Power Query to point to your downloaded `Financial Sample.xlsx`, then select Close & Apply.

## Conclusion

This project demonstrates the practical application of Power BI, Power Query, and DAX in financial data analysis and business intelligence.

The interactive dashboard transforms financial data into meaningful insights, enabling users to evaluate revenue trends, profitability, product performance, and customer segment contributions.

## Acknowledgement

The financial dataset used in this project was provided by Microsoft as a sample dataset for Power BI learning and development.

This project was developed for educational and professional portfolio purposes.
