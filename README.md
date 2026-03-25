#Superstore Sales Analysis Dashboard

##Project Overview

This project involves creating a comprehensive, single-page executive dashboard using a Superstore Sales Dataset. 
The goal is to provide business insights into sales performance, profitability, and customer behavior while utilizing advanced forecasting techniques.

##Cleaning Approach

Before building the visuals, a rigorous data cleaning process was performed in Power Query to ensure data integrity:
1.Handling Nulls & Missing Values: Critical fields like Sales and Profit were checked for nulls. Inconsistent categorical data (e.g., missing Regions) were replaced with "Unknown" to prevent data loss in charts.
2.Data Type Standardization: Converted Order Date and Ship Date from Text to Date using Locale (English US) to fix regional formatting errors.
3.Ensured Sales, Profit,and Discount were set to Decimal/Fixed Decimal to enable mathematical aggregations (SUM).
4.Set Postal Code as Text to prevent accidental summation and categorized it as a "Geographic" data type for map accuracy.
5.Text Normalization: Applied Trim and Clean functions to remove leading/trailing spaces in City and State names to ensure correct grouping.
6.Row Deduplication: Removed duplicate Order IDs to avoid inflating total revenue metrics.

##Visual Documentation & Logic

The dashboard is divided into specific analytical sections:
1. Sales & Profit Trends (Line/Area Charts)
Visual used: Area Charts with Year-over-Year (YoY) legends.
Why: These show seasonality. By overlaying 2014–2017, we can identify that sales consistently peak in September and December, helping the business plan for inventory.
2. Geographic Performance (Map Visual)
Visual used: Bubble Map.
Why: It provides an instant view of market saturation. Larger bubbles in California and New York indicate these are primary revenue hubs.
3. Category & Segment Analysis (Donut & Bar Charts)
Visual used: Donut Charts for Segment and Bar Charts for Sub-Category.
Why: Donut charts effectively show the market share (e.g., the Consumer segment making up ~50% of the business). Bar charts allow for easy comparison of the top-selling items like Chairs and Phones.
4. Shipping & Logistics (Horizontal Bar Chart)
Visual used: Clustered Bar Chart.
Why: This monitors operational efficiency. Seeing that "Standard Class" is the most used mode helps in negotiating bulk shipping contracts.
5. Advanced Forecasting (Page 2)
Visual used: Line Chart with Forecast overlay.
Why: Using Power BI’s built-in exponential smoothing, a 15-day sales forecast was generated to predict future cash flow and demand.

##Key Insights

1.High Value, Low Volume: Certain segments show high total sales but low order counts, suggesting larger individual transaction sizes.
2.Profit Leaders: While Technology generates high revenue, Office Supplies often provide more consistent profit margins.
