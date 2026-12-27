# Data Dictionary

## Project Dataset
**File Name:** Sales_Forecasting_Dataset.csv

**Total Records:** 360 transactions

**Time Period:** 24 months (2025–2026)

**Regions:** North, South, East

**Products:** Product A, Product B, Product C, Product D, Product E

## Column Descriptions

| Column Name | Description |
|---|---|
| Transaction_ID | Unique transaction identifier |
| Order_Date | Date of the sales transaction |
| Year | Year of transaction |
| Month_Number | Numeric month value |
| Month_Name | Name of the transaction month |
| Region | Geographical sales region |
| Product | Product associated with the transaction |
| Units_Sold | Number of units sold |
| Unit_Price_INR | Selling price per unit in INR |
| Discount_Percent | Discount percentage applied |
| Gross_Sales_INR | Sales value before discount |
| Discount_Amount_INR | Total discount amount |
| Revenue_INR | Revenue after discount |
| Cost_INR | Total cost associated with the transaction |
| Profit_INR | Profit earned from the transaction |

## Data Preparation
- Imported the CSV dataset into Power BI.
- Checked and assigned appropriate data types.
- Created a separate date table named `Dim_Date`.
- Established a relationship between the date table and sales dataset.
- Created calculated measures using DAX for business analysis.