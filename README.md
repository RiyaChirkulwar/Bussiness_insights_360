# Business_insights_360

## 📌 Project Overview

Business Insights 360 is a Business Intelligence project developed for AtliQ Hardware, a global computer hardware and accessories company.

The objective of this project is to provide a comprehensive view of business performance by integrating data from different departments, including Finance, Sales, Marketing and Supply Chain.

The solution helps stakeholders monitor KPIs, identify business trends, analyse profitability, evaluate customer performance and make data-driven decisions through interactive Power BI dashboards.

## 🏢 Business Problem

AtliQ Hardware experienced unexpected losses after expanding its business into the American market based on surveys, intuition and basic Excel analysis.

Meanwhile, competitors were leveraging analytics to make informed business decisions.

To overcome these challenges, AtliQ Hardware decided to implement a data analytics solution to understand business performance and make better strategic decisions.

**Project Goal:** Build an interactive Power BI dashboard that provides insights across major business functions.

## 🎯 Project Objectives

- Analyse overall business and financial performance.
- Monitor sales trends across different markets and customers.
- Evaluate product and customer profitability.
- Understand marketing performance.
- Analyse supply chain efficiency and forecast accuracy.
- Provide actionable insights to support business decisions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| SQL | Database connectivity and data exploration |
| Power BI Desktop | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPIs |
| Excel | Data understanding and preliminary analysis |
| DAX Studio | DAX query analysis and optimization |
| Power BI Service | Report publishing and sharing |

## 📂 Dataset Understanding

The project uses two database schemas: `gdb041` and `gdb056`.

### 1. gdb041 – Sales and Operational Data

| Table | Description |
|---|---|
| dim_customer | Customer details across different markets |
| dim_market | Market, region and sub-zone information |
| dim_product | Product categories, divisions and variants |
| fact_sales_monthly | Actual monthly sales quantity |
| fact_forecast_monthly | Forecasted monthly demand |

### 2. gdb056 – Financial and Cost Data

| Table | Description |
|---|---|
| freight_cost | Freight and transportation costs |
| gross_price | Product gross pricing information |
| manufacturing_cost | Manufacturing costs by product and year |
| pre_invoice_deductions | Pre-invoice deduction percentages |
| post_invoice_deductions | Post-invoice and other deductions |

### Dataset Highlights

- 27 distinct markets
- 75 distinct customers
- 7 sub-zones
- 4 geographical regions
- Multiple product divisions and categories
- Retailer, Direct and Distributor sales channels
- Brick & Mortar and E-commerce platforms

## 🗂️ Data Modelling

The project uses a **Snowflake Schema** to establish relationships between fact and dimension tables.

- Dimension tables contain descriptive information about customers, products and markets.
- Fact tables contain transactional information such as sales and forecast quantities.
- Supporting financial tables provide pricing, deductions and cost information.

A well-structured data model helps ensure accurate calculations, efficient filtering and meaningful analysis.

## 📊 Dashboard Overview

The dashboard consists of four major analytical views.

### 1. Finance View

Provides insights into the company's financial health and profitability.

### 2. Sales View

Helps analyse sales performance across customers and products.

### 3. Marketing View

Provides insights into marketing and product performance.

### 4. Supply Chain View

Focuses on demand forecasting and supply chain performance.

## ⚙️ Power BI Techniques Implemented

- Data cleaning and transformation using Power Query.
- Creating calculated columns.
- Developing DAX measures.
- Data modelling and relationships.
- Creating a date table using Power Query M language.
- Using bookmarks to switch between visuals.
- Page navigation using buttons.
- Dynamic titles based on applied filters.
- Using the DIVIDE function to handle division-by-zero scenarios.
- KPI indicators and conditional formatting.
- Data validation techniques.
- Publishing reports through Power BI Service.
- Setting up a personal gateway for scheduled refresh.
- Workspace management and access permissions.
- DAX query analysis and optimization using DAX Studio.

## 📖 Business Terminologies

| Term | Meaning |
|---|---|
| Gross Price | Original selling price before deductions |
| Pre-Invoice Deductions | Deductions applied before invoice generation |
| Post-Invoice Deductions | Deductions applied after invoice generation |
| Net Invoice Sales | Invoice sales after applicable deductions |
| Net Sales | Sales revenue after applicable deductions |
| COGS | Cost of Goods Sold |
| Gross Margin | Net Sales minus COGS |
| YTD | Year to Date |
| YTG | Year to Go |
| Retailer | Business selling products to end customers |
| Distributor | Business purchasing and distributing products |
| Direct | Direct sales channel |

## 📈 Project Outcome

Business Insights 360 provides an interactive reporting solution that enables stakeholders to:

- Monitor business performance across multiple departments.
- Understand revenue and profitability trends.
- Identify high-performing and underperforming products.
- Evaluate customer and market contributions.
- Compare actual sales with forecasted demand.
- Make informed business decisions using interactive reports.

The project demonstrates how Business Intelligence and data visualization can transform raw business data into meaningful insights.

## 🔗 Project Links

- **Live Power BI Dashboard:** [View Business Insights 360](https://app.powerbi.com/view?r=eyJrIjoiNjk2OWJkMDItMWFkOC00MjRlLTlhZGQtYjg1OTRmYjQyZGQwIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)

## 📚 Learning Outcomes

- Understanding business requirements before dashboard development.
- Working with multiple datasets and database tables.
- Building relationships using data modelling.
- Developing business KPIs using DAX.
- Designing interactive dashboards.
- Understanding financial, sales, marketing and supply chain metrics.
- Converting business data into meaningful insights.


