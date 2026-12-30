# Retail Sales Analytics Dashboard (Tableau Public)

> An interactive BI dashboard turning raw retail transaction records from MySQL into visual insights on revenue trends, customer spending, and city-level performance.

## Overview
Built as part of **Week 4** of the **Codomax internship**, this project brings together data preparation and visual analytics in **Tableau Public**. Using a dataset exported directly from the **Week 3 MySQL database**, the dashboard makes it easy to track overall sales health, spot top customers, and compare how different product categories and cities performed from **January to June 2026**.

## Objectives
- Monitor core business KPIs at a glance
- Track monthly revenue ups and downs across the six-month window
- Compare revenue share across product categories
- Highlight the top-spending customers and best-performing cities
- Provide interactive filters so anyone can slice the data without touching SQL

## Tech Stack
- **BI & Visualization:** Tableau Public
- **Data Source & Prep:** MySQL, Microsoft Excel, CSV
- **Version Control:** GitHub

## Dataset Summary
The dashboard runs on a fictional retail dataset of **30 sales transactions** spanning **January–June 2026**, covering customer details, product categories, sale dates, city locations, quantities sold, and selling prices.

## Core KPIs
- **Total Revenue:** ₹5,39,800
- **Total Transactions:** 30
- **Total Units Sold:** 62
- **Active Customers:** 9

## Dashboard Views & Controls
| Component | Chart Type / Control | What It Shows |
| :--- | :--- | :--- |
| **KPI Cards** | BAN Cards | Snapshot of revenue, transactions, units sold, and active customers |
| **Monthly Revenue Trend** | Line Chart | Month-over-month revenue movement |
| **Revenue by Category** | Pie Chart | Percentage share of revenue across product categories |
| **Top 5 Customers** | Horizontal Bar Chart | Highest-spending buyers ranked by total revenue |
| **Revenue by City** | Horizontal Bar Chart | Sales comparison across cities |
| **Global Filters** | Dropdowns | Interactive slicing by **Category**, **City**, and **Month** |

## Notable Insights
1. **Category Leader:** **Electronics** drove **74.56%** of total revenue, well ahead of **Furniture** (**18.71%**) and **Accessories** (**6.72%**).
2. **Top Region:** **Chennai** led all cities with **₹3,04,000** in total sales.
3. **Top Customer:** **Sneha** was the biggest spender, contributing **₹1,72,400**.
4. **Peak vs. Slow Month:** Revenue hit its highest mark in **May** and dipped to its lowest point in **February**.

## Actionable Recommendations
- **Prioritize Core Inventory:** Keep high-demand Electronics consistently stocked to avoid missed sales during peak periods.
- **Invest in Customer Retention:** Build loyalty incentives or tailored offers to retain top spenders.
- **Grow Underperforming Regions:** Test localized promotions in cities outside Chennai to balance regional revenue.
- **Account for Seasonality:** Review what caused the May peak and February dip to plan inventory and campaigns more effectively.

## Dashboard Preview
![Dashboard Preview](dashboard_preview.png)

## Live Link
[Explore the Interactive Dashboard on Tableau Public](PASTE_YOUR_TABLEAU_LINK_HERE)

## Files in This Repository
- `retail_sales.csv` — Retail transaction dataset exported from MySQL
- `Retail_Sales_Dashboard.twbx` — Packaged Tableau workbook
- `dashboard_preview.png` — Static preview image of the dashboard
- `README.md` — Project overview and documentation

## Getting Started
1. Download `Retail_Sales_Dashboard.twbx` from this repo.
2. Open it using **Tableau Public** or **Tableau Desktop**.
3. Use the **Category**, **City**, and **Month** filters to explore the views interactively.

## Key Takeaways
Working through this project strengthened hands-on skills in preparing relational exports for BI tools, writing calculated fields, designing readable dashboard layouts, wiring up interactive filters, and communicating business metrics visually.

---

**Author:** Akshaya K 
*Week 4 – Codomax Internship*
