# Hardware-Sales-Performance-Customer-Analytics-Dashboard-power-Bi-
This project provides a comprehensive analysis of hardware sales performance and customer demographics using Excel as the primary data source and Power BI for advanced visualization. By transforming flat CSV/Excel files into an interactive dashboard, the project tracks over 5,000 transactions to provide actionable business insights regarding revenue, brand market share, and customer behavior.

🛠️ Tech Stack
Data Source: Microsoft Excel / CSV.

ETL & Cleaning: Power Query (M Language) within Power BI.

Data Modeling: Power BI Desktop.

Calculations: DAX (Data Analysis Expressions).

🔍 Key Features
1. Advanced Customer Segmentation
Used DAX to bin raw Excel data into meaningful categories for targeted analysis:

Age Groups: Categorized using SWITCH(TRUE()) logic to identify the highest-spending demographics (e.g., 20-30, 30-40, 40-50+).

Income Brackets: Segmented customers into Low, Medium, and High income levels to analyze purchasing power across different hardware categories.

2. Sales & Brand Intelligence
Brand Performance: A donut chart visualizes market share across major brands like Intel, Samsung, and Dell.

Product Breakdown: Bar charts identify top-selling categories, including Monitors, CPUs, and GPUs.

KPI Scorecard: Real-time tracking of Total Sales ($99M), Total Cost ($76M), and Transaction Volume (5093).

3. Time-Series Analysis
Weekly Trends: Tracked revenue across weeks (Week-1 to Week-10+) using custom sorting logic to ensure chronological order.

Trend Visualization: Integrated a line/area chart to monitor monthly sales goals against actual costs.

🚀 Challenges & Solutions
Data Cleaning in Power Query: Handled "missing weeks" issues by troubleshooting Excel source ranges and ensuring all rows from Week-1 to Week-10 were properly loaded.

DAX Table Referencing: Resolved syntax errors by correctly wrapping Excel-imported table names in single quotes (e.g., 'public customer_detail').

Sorting Text-Based Weeks: Corrected alphabetical sorting issues (where Week-10 might follow Week-1) by creating a numeric index column for a logical flow.

📈 Business Insights
Identified the 40-50 age group as a primary driver for high-value hardware components.

Discovered that Intel and Samsung lead the brand market share, accounting for a significant portion of the $99M total sales.

Tracked quantity by category to determine that Monitors and Mice are the highest-volume items.
