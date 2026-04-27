# Sales Data Analysis & Business Insights Dashboard

## Project Overview
This project analyzes sales data to identify business trends, evaluate product and regional performance, and generate actionable insights for decision-making.  
The goal is to transform raw sales records into meaningful business intelligence through data analysis, visualization, and dashboard reporting.

---

## Objective
The objective of this project is to:

- analyze sales performance across products, categories, and regions
- identify top-performing and underperforming business segments
- track monthly sales trends
- generate actionable business insights
- build an interactive dashboard for decision-making

---

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- :contentReference[oaicite:0]{index=0}
- Git & GitHub

---

## Dataset Description
The dataset contains transactional sales records with the following fields:

- **Date** → transaction date
- **Region** → sales region
- **Product** → product sold
- **Category** → product category
- **Quantity** → units sold
- **UnitPrice** → unit selling price
- **Sales** → total transaction revenue

This dataset was used to evaluate revenue performance, customer demand patterns, and sales trends.

---

## Key Performance Indicators (KPIs)
The following KPIs were calculated to evaluate business performance:

- **Total Sales** → total revenue generated
- **Total Orders** → total number of transactions
- **Average Order Value** → average revenue per transaction

These KPIs provide a high-level view of overall business performance.

---

## Visualizations
The project includes the following visualizations:

- Sales by Product
- Sales by Region
- Sales by Category
- Monthly Sales Trend

These charts help highlight revenue distribution, performance gaps, and sales trends over time.

---

## Business Insights
Key findings from the analysis:

- Laptop was the top revenue-generating product and the strongest contributor to overall sales.
- The North region delivered the highest sales performance and represented the strongest market.
- Electronics outperformed Accessories in total revenue contribution.
- Sales showed a positive upward trend and reached their peak in March.
- Lower-performing products and regions indicate opportunities for targeted improvement.

These insights help identify where the business performs best and where improvements can be made.

---

## Key Recommendations
Based on the analysis, the following actions are recommended:

- Prioritize high-performing products such as Laptop and Phone in inventory and promotions.
- Replicate successful sales strategies from the North region in weaker-performing regions.
- Improve Accessories sales through bundled offers and promotional campaigns.
- Monitor monthly sales trends to identify seasonal opportunities and demand changes.
- Review weak-performing products and regions to improve pricing and sales strategy.

---

## Dashboard Preview
Below is a preview of the interactive dashboard built in :contentReference[oaicite:4]{index=4}:

![Dashboard Preview](outputs/charts/dashboard_preview.png)

The dashboard provides an interactive business view of sales performance with KPI tracking, product analysis, regional comparison, and monthly trend monitoring.

---

## Project Structure
```text
sales-data-analysis-dashboard/
│
├── data/
│   └── sales.csv
├── notebooks/
│   └── analysis.ipynb
├── src/
│   └── analysis.py
├── outputs/
│   └── charts/
├── dashboard/
│   └── powerbi_dashboard.pbix
└── README.md
