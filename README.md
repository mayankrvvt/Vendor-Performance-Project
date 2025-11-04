# Vendor Performance Project
This project presents a data analytics solution designed to evaluate vendor efficiency, cost management, and reliability. It integrates SQL for data extraction, Python for data processing and analysis, and Power BI for visualization to deliver actionable insights for procurement and operations teams.

# Overview
The objective of this project is to develop a performance monitoring system for vendors by combining database management, analytical computation, and interactive reporting. It helps in identifying the best-performing suppliers, optimizing procurement decisions, and improving inventory turnover through data-driven insights.

# Repository Structure
├── sql/             # SQL scripts for table creation, data loading, and queries
├── python/          # Python scripts and Jupyter notebooks for analysis
├── BI_Dashboard/    # Power BI dashboard files and visuals
└── README.md        # Project documentation

# Objectives
• Analyze on-time delivery versus delayed vendors

• Track cost efficiency through freight and purchase variance

• Measure quality metrics such as defects and rejection rates

• Build Power BI dashboards for visual comparison of vendor KPIs

• Provide actionable insights for vendor selection and procurement decisions

# Tech Stack
• SQL: Table creation, data extraction, and transformations

• Python: Data cleaning, KPI calculation, and exploratory analysis using Pandas, NumPy, Matplotlib, and Seaborn

• Power BI: Dashboard creation, KPI visualization, and reporting

• DAX: Custom measures and calculated columns within Power BI

# Workflow
1. SQL Layer

Created relational database tables for vendor, inventory, purchase, and sales data.

Loaded CSV data using bulk import commands for efficient processing.

Wrote SQL queries to extract, summarize, and join datasets to prepare for analysis.

2. Python Layer

Cleaned and preprocessed data fetched from SQL.

Computed KPIs such as delivery percentage, gross profit, sales margin, stock turnover, and cost per unit.

Performed exploratory data analysis (EDA) to uncover trends and outliers.

Exported cleaned datasets for dashboard integration.

3. Power BI Layer

Built interactive dashboards using Power BI to visualize key performance metrics.

Created KPI cards, bar charts, and trend visuals to highlight vendor performance.

Used slicers and filters for time, vendor, and product-level comparisons.

# Key Metrics (Python Analysis)
Metric                            	Description
Gross Profit	                      Difference between total sales and purchase cost
Sales Margin (%)	                  Gross profit as a percentage of sales
Stock Turnover                    	Ratio of sales quantity to purchase quantity
Unit Cost                          	Average purchase cost per unit
Unsold Inventory Value            	Value of unsold stock at purchase cost

These KPIs were computed and visualized using Pandas, NumPy, Matplotlib, and Seaborn in Python notebooks.

# Data Model and Loading

The database schema is designed to capture multiple aspects of vendor and product data, including inventory snapshots, transactional purchases, sales, and vendor invoices.

Data is stored in normalized tables such as:

• begin_inventory, end_inventory

• purchase_prices

• purchases, sales

• vendor_invoice

CSV files are imported using SQL COPY commands for scalability and consistency. The normalized schema supports complex analytical queries and smooth integration with Python and Power BI.

# Python EDA and Analysis

The Python scripts connect to the PostgreSQL database using SQLAlchemy, retrieve relevant data, and perform data transformations for vendor performance evaluation.

Major steps:

• Connect to the database and load purchase, sales, and invoice data.

• Join data to compute gross profit, sales margin, and stock turnover.

• Identify vendors with high unsold inventory or negative margins.

• Visualize key distributions and outliers using box plots and Pareto charts.

• Export final summaries to CSV for Power BI dashboards.

Key observations include:

• Some vendors show negative gross profits due to high costs or low sales.

• Bulk purchasing tends to reduce unit price variability.

• A small number of vendors contribute the majority of total purchases.

• Unsold stock highlights slow-moving products and potential inefficiencies.

# Vendor Performance Dashboard

The Power BI dashboard consolidates data from the Python output and provides a comprehensive view of vendor and product performance.

# Main Features:

• Overview of total sales, purchases, gross profit, and unsold capital

• Vendor-wise and brand-wise performance comparison

• Identification of low-performing vendors with poor turnover ratios

• Scatter plots for analyzing relationships between sales margin and total sales

• Interactive filters for product, time, and vendor segments

# Key Insights:

• A few vendors contribute to a large portion of total purchases.

• Certain brands need promotional or pricing adjustments.

• Vendors with low inventory turnover can be targeted for process improvements.

# Learnings

Working on this project provided hands-on experience across the complete analytics pipeline, from database management to visualization. Key learnings include:

• Designing normalized schemas for structured analysis

• Extracting and transforming large datasets efficiently using SQL and Python

• Computing and interpreting KPIs that reflect vendor and inventory performance

• Building professional dashboards for executive-level insights

• Understanding how analytical outcomes can support procurement decisions

# Future Enhancements

• Integrate predictive models to forecast vendor performance trends

• Automate the ETL workflow using Apache Airflow or Prefect

• Add alert systems for underperforming vendors

• Expand Power BI dashboard with drilldowns and time-series forecasting

# Contribution

Contributions and suggestions are welcome.
If you wish to improve the analysis, add visualizations, or optimize the workflow, feel free to raise an issue or submit a pull request.
