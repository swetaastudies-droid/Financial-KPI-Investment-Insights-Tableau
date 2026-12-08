# Financial KPI Monitoring & Investment Insights Dashboard

## Project Overview

The **Financial KPI Monitoring & Investment Insights Dashboard** is a Tableau-based financial analytics project designed to monitor financial performance and evaluate investment efficiency across different business units, products, and geographical regions.

The dashboard provides insights into revenue, profitability, investment returns, cash flow, and financial performance through interactive visualizations and scenario analysis.

## Objectives

- Monitor key financial performance indicators.
- Analyze revenue and profit across business units and regions.
- Evaluate investment performance using ROI and Investment Yield.
- Understand expense distribution and cash flow.
- Perform revenue forecasting through What-If analysis.
- Support strategic financial decision-making through interactive dashboards.

## Tools & Technologies

- Tableau Public
- Microsoft Excel
- Data Visualization
- Financial Analytics
- What-If Analysis

## Dataset Description

The project uses a synthetic dataset containing 500 financial transaction records.

**Dataset fields:**
- Transaction ID
- Date
- Business Unit
- Region
- Product
- Revenue
- Expense
- Profit
- Investment Amount
- Return Amount
- Cash Flow

## Key Performance Indicators (KPIs)

| KPI | Calculation |
|---|---|
| Total Revenue | SUM(Revenue) |
| Total Profit | SUM(Profit) |
| Profit Margin % | Profit / Revenue × 100 |
| ROI % | (Return − Investment) / Investment × 100 |
| Operating Expense Ratio | Expense / Revenue × 100 |
| Investment Yield % | Return / Investment × 100 |
| Net Cash Flow | SUM(Cash Flow) |

## Dashboard Visualizations

1. **KPI Cards:** Total Revenue, Total Profit, ROI and Net Cash Flow.
2. **Revenue Trend:** Revenue performance over time.
3. **Revenue by Business Unit:** Business unit comparison using a bar chart.
4. **Expense Distribution:** Expense distribution using a pie chart.
5. **Investment vs Return:** Scatter plot for investment analysis.
6. **ROI Heatmap:** ROI comparison across regions and products.
7. **Revenue Growth Analysis:** Year-over-year revenue growth.
8. **Revenue Scenario Analysis:** Base revenue versus forecast revenue.

## Interactive Features

- Year filter
- Quarter filter
- Business Unit filter
- Region filter
- Product filter
- Investment Threshold parameter
- Investment Performance Status highlighting
- Business Unit → Product → Transaction drill-down
- Revenue Growth What-If parameter

## Scenario & What-If Analysis

A user-adjustable Revenue Growth parameter (0%–20%) is used to simulate forecasted revenue.

**Forecast Revenue Formula:**

```tableau
SUM([Revenue]) * (1 + [Revenue Growth %] / 100)
```

The scenario analysis compares base revenue with adjusted forecast revenue.

## Key Learning Outcomes

- Financial KPI analysis
- Tableau calculated fields and parameters
- Interactive dashboard development
- Financial performance monitoring
- Investment analysis
- Scenario modelling and forecasting
- Data visualization and business intelligence

## Conclusion

This project demonstrates how Tableau can transform financial transaction data into meaningful business insights. It provides an interactive approach to financial performance monitoring, investment evaluation, and revenue scenario analysis.

**Note:** The dataset contains synthetic sample financial records created for learning and demonstration purposes.
