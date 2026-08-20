# Swiggy-Sales-Analytics-Dashboard
An interactive sales performance dashboard built to analyze Swiggy order data — covering revenue trends, customer ratings, food category mix, and city/state-level performance.
📌 Overview

This project transforms raw order-level data into an executive dashboard with KPI summaries, time-series trends, category breakdowns, and geographic visualization, enabling quick, data-driven decisions on sales performance.

📊 Dashboard Preview

(Add a screenshot of your dashboard here, e.g. ![Dashboard](<img width="1285" height="771" alt="image" src="https://github.com/user-attachments/assets/f92e829e-5e43-41af-90c5-9a668144d0d8" />
))

🔑 Key Metrics (KPIs)
Metric	Value
Total Sales	₹53.01M
Average Rating	4.34
Avg Order Value	₹268.51
Rating Count	5.59M
Total Orders	197.43K
📈 Features / Visuals
Monthly Sales Trend — line chart tracking sales Jan–Aug, highlighting seasonal dips (Feb–Mar, Jul) and a May peak
Daily Sales Trend — bar chart by day of week; Saturday is the strongest day, Tuesday the weakest
Weekly Sales Trend — 36-week rolling view of sales consistency
Sales by Food Type — donut chart: Veg (65%, ₹34.6M) vs Non-Veg (35%, ₹18.4M)
Sales by State — India choropleth map showing regional sales concentration
Total Sales, Rating & Orders by Quarter — Q1–Q3 breakdown table
Top 5 Cities by Sales — Bengaluru, Lucknow, Hyderabad, Mumbai, New Delhi
Interactive Filters — slice by Month, Category, and Restaurant Name
🔍 Key Insights
Sales are fairly evenly distributed across weekdays, with only a ~6% gap between the best (Saturday) and worst (Tuesday) day — demand isn't purely weekend-driven.
Veg orders significantly outpace Non-Veg, nearly 2:1.
Bengaluru alone contributes more sales than Lucknow and Hyderabad combined, making it the clear priority market.
Q3 figures are notably lower than Q1/Q2 — likely reflects a partial quarter in the underlying data rather than a genuine decline, worth validating against the raw dataset.
Monthly trend shows recovery patterns after each dip, suggesting seasonal or promotional cycles worth investigating further.
🛠️ Tools & Tech
Microsoft Excel / Power BI
Pivot Tables & DAX measures
Interactive slicers and geo-mapping visuals
swiggy_dashboard.xlsx — source dashboard file
README.md — this file
🚀 Future Improvements
Add delivery time vs rating correlation analysis
Customer retention / repeat order cohort analysis
Restaurant-level performance drill-down
Automate refresh with live data connection
📬 Contact

Feel free to connect or share feedback on how this analysis could be extended!
