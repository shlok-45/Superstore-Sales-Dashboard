# Superstore Sales Analysis Dashboard (SQL & Power BI)

## Project Overview
An end-to-end retail business intelligence project utilizing **SQL** for data cleaning and preparation, followed by **Power BI** for interactive visualization of sales performance, profitability, customer segments, and regional trends across the Superstore dataset.

## Tools & Technologies Used
* **SQL (MySQL):** Data cleaning, handling missing/null values, duplicate removal, date standardization, and exploratory queries before BI modeling.
* **Power BI Desktop:** Interactive KPI cards, maps, trend charts, slicers, and drill-down visuals.
* **Power Query:** Additional schema formatting and data transformations.
* **DAX (Data Analysis Expressions):** Custom measures for Total Sales, Total Profit, Profit Margin %, and Order Count.
* **Microsoft Excel:** Initial dataset review and validation.

## Data Cleaning & Preparation (SQL)
* **Duplicate & Null Handling:** Identified and removed duplicate order records and handled missing postal code/customer attributes.
* **Data Type Standardization:** Converted string-formatted order and ship dates into standard `DATE` formats and validated numeric precision for Sales, Discount, and Profit columns.
* **Feature Engineering:** Created calculated fields in SQL for shipping duration (`DATEDIFF` between Order Date and Ship Date) and profit margin flags.

## Key Dashboard Insights
* **Executive KPIs:** Real-time tracking of Total Sales, Total Profit, Quantity Sold, and Average Delivery Days.
* **Category & Sub-Category Performance:** Comparative breakdown across Technology, Furniture, and Office Supplies to identify high-revenue and low-margin products.
* **Regional & State-Wise Analysis:** Geographic distribution of sales and profit across West, East, Central, and South regions.
* **Customer & Shipping Insights:** Evaluation of purchasing patterns across Consumer, Corporate, and Home Office segments alongside preferred shipping modes.

## Repository Contents
* `.sql` – SQL queries for data cleaning, transformation, and validation *(agar file upload kar rahe hain toh)*
* `.pbix` – Interactive Power BI dashboard file
* `.pdf` – Exported visual report of the dashboard

## Dashboard Preview
![Page 1](Screenshot%202026-11-30%20035217.png)
