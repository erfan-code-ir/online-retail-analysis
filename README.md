# Online Retail Sales Analysis
Analysis of sales and customer behavior using Python, pandas and matplotlib.

## Dataset
- Source file: Online Retail.xlsx
- Size: 541,909 rows and 8 columns
- Period: December 2010 to December 2011 (December 2011 ends on day 9)

## Data Cleaning
- Removed 5,268 duplicate rows (assumed to be repeated entries)
- Kept only rows with positive quantity and positive price
- Removed non-product rows (postage, bank charges, manual entries, etc.)
- Removed two very large orders that were later cancelled
- For customer analysis, removed rows without CustomerID
- Limitation: other returns and cancellations are not subtracted from sales

## Analysis
- Monthly sales
- Top 10 products by sales
- Sales by country
- Top customers and purchase frequency

## Key Findings
- Total sales: about 10.0 million GBP
- November 2011 had the highest monthly sales
- The United Kingdom made about 85% of sales
- About 35% of identified customers bought only once
- Repeat customers made about 93.5% of sales with a CustomerID

## Recommendation
Encourage first-time customers to buy again, for example with a discount on their second order, and measure whether it increases repeat purchases.

## How to Run
1. Install: pip install pandas matplotlib openpyxl
2. Put Online Retail.xlsx in the data folder
3. Open sales_analysis_clean.ipynb and click Run All
