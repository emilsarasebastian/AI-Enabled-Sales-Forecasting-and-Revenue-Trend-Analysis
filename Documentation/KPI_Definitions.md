# KPI Definitions

## 1. Total Revenue
- **Definition:** Total sales revenue generated from all transactions.
- **Calculation:** Sum of `Revenue_INR`.
- **Purpose:** Measures overall business sales performance.

## 2. Total Profit
- **Definition:** Total profit earned from all transactions.
- **Calculation:** Sum of `Profit_INR`.
- **Purpose:** Evaluates the overall profitability of the business.

## 3. Total Orders
- **Definition:** Total number of unique transactions.
- **Calculation:** Distinct count of `Transaction_ID`.
- **Purpose:** Measures sales transaction volume.

## 4. Total Units Sold
- **Definition:** Total quantity of products sold.
- **Calculation:** Sum of `Units_Sold`.
- **Purpose:** Measures product demand and sales volume.

## 5. Average Revenue
- **Definition:** Average revenue generated per transaction.
- **Calculation:** Average of `Revenue_INR`.
- **Purpose:** Understands the average transaction value.

## 6. Year-over-Year (YoY) Growth %
- **Definition:** Percentage change in revenue compared with the same period in the previous year.
- **Calculation:** (Current Revenue − Previous Year Revenue) / Previous Year Revenue × 100.
- **Purpose:** Evaluates annual revenue growth.

## 7. Month-over-Month (MoM) Growth %
- **Definition:** Percentage change in revenue compared with the previous month.
- **Calculation:** (Current Month Revenue − Previous Month Revenue) / Previous Month Revenue × 100.
- **Purpose:** Tracks short-term revenue performance.

## 8. Forecast Revenue
- **Definition:** A baseline revenue estimate calculated using the average revenue over the latest three months.
- **Calculation:** Latest three-month revenue / 3.
- **Purpose:** Provides a simple reference for revenue planning. It is not a predictive machine-learning model.

## 9. Power BI Built-in Forecast
- **Definition:** A statistical forecast generated from historical monthly revenue using Power BI's forecasting feature.
- **Forecast Horizon:** 3 months.
- **Seasonality:** Auto.
- **Confidence Interval:** 95%.
- **Purpose:** Helps visualize potential future revenue trends.

---

## Conclusion
These KPIs support sales performance monitoring, revenue trend analysis, profitability evaluation, and future revenue planning.