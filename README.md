📊 Sales Analytics Dashboard – Power BI
📌 Project Overview

This project demonstrates an end-to-end Power BI Sales Analytics solution, starting from business requirement understanding to data modeling, DAX calculations, and interactive dashboard development.

The goal of the project is to consolidate sales data from multiple sources, clean and transform it, build a robust data model, and deliver actionable business insights through a single-page Power BI dashboard.

🧾 Business Requirement

The business requires a Quarterly Business Review (QBR) sales report that:

Combines sales data from multiple data sources

Handles dynamic file additions/removals

Provides insights on:

Revenue

Gross Profit

Units Sold

MoM and QoQ growth

Product and Sales Representative performance

Supports Row-Level Security (RLS)

The dashboard should visually represent key KPIs and trends to support decision-making.

🗂️ Data Sources

The dataset was collected from multiple heterogeneous sources, as defined in the BRD:

Dataset	Source Type
Sales (by Year)	Folder (multiple files)
Categories	Excel
SubCategories	Excel
Geography	Excel
Product	CSV / Database
SalesRep	Excel

🔹 Folder-based ingestion ensures:

Removing a file does not break refresh

Adding new yearly sales files is automatically handled

🔄 Data Preparation & Transformation (Power Query)

Key data cleaning and transformation steps:

Combined multiple yearly sales files into a single Sales fact table

Split Location column into Country and City

Set proper data types for geo-mapping

Standardized and formatted Date fields

Created GeoKey to link Sales and Geography tables

Cleaned ID columns (removed "ID - " prefix) using a reusable Power Query function

Ensured all dimensions are clean and optimized for modeling

✔️ Data cleansing was a critical step — clean input data leads to accurate business insights.

🧩 Data Modeling

Star schema implemented

Fact table: Sales

Dimension tables:

Product

Category

SubCategory

Geography

SalesRep

Calendar (pre-built)

Relationships created using surrogate keys (GeoKey, ProductKey, DateKey)

📐 DAX Measures & Calculations

Key DAX measures implemented:

Total Revenue = Units × Product Retail Price

Total Cost = Units × Product Standard Cost

Gross Profit = Total Revenue − Total Cost

Average Sales per Day

MoM Gross Profit Growth %

QoQ Growth (QBR requirement)

Increase / Decrease Breakdown Analysis by Product

DAX plays a crucial role in deriving business-critical KPIs beyond raw data.

📊 Dashboard Features

The Power BI report includes:

🔢 KPI Cards

Total Revenue

Gross Profit

Units Sold

📈 Visuals

Total Revenue by Product & Subcategory

Revenue trend by Year and Product

QoQ Revenue Growth by Quarter

Gross Profit & MoM Growth by Month

Top 5 Sales Representatives

Daily Average Revenue table

🎛️ Interactivity

Country slicer

Year slicer

Month slicer

Drill-down and cross-filtering enabled

🔐 Row-Level Security (RLS)

Static RLS implemented

Restricts data visibility based on Sales Representative / Role

Ensures secure and role-specific reporting

🛠️ Tools & Technologies

Power BI Desktop

Power Query (M Language)

DAX

Excel, CSV, Folder-based ingestion
🚀 How to Use

Download the .pbix file

Open in Power BI Desktop

Refresh data (folder-based source auto-loads new files)

Explore insights using slicers and visuals

🔮 Future Enhancements

Dynamic RLS

Incremental refresh

Deployment to Power BI Service

Performance optimization using aggregation tables

Additional drill-through pages

📎 Acknowledgements

This project was developed based on a real-world Business Requirement Document (BRD/FRD) to simulate an industry-level Power BI reporting solution.
