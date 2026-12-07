# Online-retail-store-analysis
🛒 Online Retail Store: Sales & Returns Analysis

A two-page interactive Power BI report that turns over a million retail transaction rows into sales, customer, product and return insights.

📌 Short Description
This project analyses the Online Retail II dataset to track sales over time, explore product and customer patterns, and identify returned quantities. The data was inspected for quality issues, cleaned in Power Query, and visualised in Power BI with KPI cards, charts and filters.

🛠️ Tech Stack
📊 Power BI Desktop: Report pages and interactive visuals
🔄 Power Query: Data cleaning and preparation
🧮 DAX: Measures such as Total Sales, Average Order Value and Return Rate %
🗂️ Data Model: A transaction table (online_retail) and a separate date table (Date_Table)
📂 Data Source

Source: Kaggle, Online Retail II dataset

Size: 1,067,371 rows and 8 columns (original CSV)
Period: December 2009 to December 2011
Columns: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country
Level of detail: Each row is one product line within an invoice

🧹 Data Cleaning
Issue found         	     Count in original data	             Action
Exact duplicate rows	     34,335	                             Removed
Missing Customer ID	       243,007 (22.75%)	                   Kept for product-level analysis
Missing Description	       4,382 (0.41%)	                     Filled with "Unknown Product"
Negative quantity	         22,950	                             Kept for returns analysis
Invoice starting with "C"	 19,494	                             Flagged as cancellation-related

Data types were also corrected where needed.

✨ Features and Highlights
Business problem Raw transaction data makes it hard to see how sales are performing and which products are being returned.
Goal To build an interactive report that shows sales performance and returns in one place.
Page 1: Sales Overview
*🔢 KPI cards: Total Sales, Total Orders, Total Customers, Average Order Value
*📊 Top 10 products
*📈 Monthly sales trend
*🥧 Total customers by country
*🍩 Sales by transaction type
*🎛️ Filters: Country, Month, and a "Clear all slicers" button

Page 2: Returns and Revenue Analysis
*🔢 KPI cards: Total Returned Quantity, Return Rate %
*📦 Top 5 returned products
*🍩 Top 5 revenue-generating items
*🎛️ Filters: Year, Transaction Type, Country, Month

Business value
* Helps identify products with high returned quantities
* Allows filtering of results by country
* Shows how sales change month by month

💡 Key Insights
* Overall performance: About 20M in total sales from 42K orders and 6K customers, with an average order value of 484.46
* Seasonality: November has the highest sales (nearly 3M) and February the lowest (about 1M), with all years combined
* Market concentration: About 91% of customers are in the United Kingdom
* Top product: Regency Cakestand 3 Tier is the leading product by revenue (about 314K)
* Returns: 569K units appear as returned, with a return rate of 2.21%
* Data quality: Entries such as "given away", "missing" and "thrown away" appear among the top returns, suggesting that stock adjustments are mixed in with customer returns

🖼️ Dashboard Preview

Page 1: Sales Overview

Page 2: Returns and Revenue Analysis

screenshots

page1: https://github.com/abhirami-7ie/Online-retail-store-analysis/blob/main/online_retail_store.png

page2: https://github.com/abhirami-7ie/Online-retail-store-analysis/blob/main/online_retail_store%20(2).png

