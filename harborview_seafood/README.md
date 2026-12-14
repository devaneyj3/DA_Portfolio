# Harborview Seafood Distributors – Synthetic Dataset

**Industry:** B2B Wholesale Seafood Distribution  
**Focus:** Pacific Northwest (WA, OR, ID, Northern CA)  
**Time Period:** January 2023 – December 2026  
**Purpose:** Practice SQL, Python/Pandas, and Excel analytics skills with realistic business cases suitable for a data analytics portfolio.

## Business Context

Harborview Seafood Distributors is a regional B2B seafood wholesaler supplying fresh and frozen seafood, shellfish, smoked products, and value-added items to restaurants, hotels, grocery stores, specialty markets, caterers, and institutional buyers.

The company operates through a field sales force organized by geographic territories. Key strategic priorities include:

- Growing profitable accounts while managing concentration risk
- Improving product mix and margins
- Reducing returns and quality-related claims
- Aligning sales effort with seasonal demand
- Optimizing discounting and territory performance

This synthetic dataset is designed to support classic analytics use cases that appear in real distribution and wholesale businesses.

## Files Included

| File | Description |
|------|-------------|
| `sales_reps.csv` | 18 sales representatives with territories and quotas |
| `customers.csv` | ~950 customers (restaurants, hotels, grocers, etc.) |
| `products.csv` | 180 SKUs across 5 categories with cost and list price |
| `orders.csv` | ~10,500 orders with status, dates, and totals |
| `order_items.csv` | ~30,000 line items with quantity, price, discount, and cost |
| `returns.csv` | ~640 returns/claims with reasons and refund amounts |
| `Harborview_Seafood_Dataset.xlsx` | Excel workbook containing all tables + Summary Metrics, Data Dictionary, and Business Cases |

## Key Metrics (Approximate)

- Total completed revenue: **~$34.2 million**
- Average completed order value: **~$3,700**
- Return rate: **~7%** of completed orders
- Active customers: **~800**

## Suggested Portfolio Projects / Business Cases

See the **Business Cases** sheet in the Excel file for 10 detailed questions. High-impact examples include:

1. **Sales Rep Performance vs. Quota** – Who is over/underperforming?
2. **Customer Concentration & Pareto Analysis** – What % of revenue comes from the top accounts?
3. **Product & Category Profitability** – Which SKUs and categories drive the most gross profit?
4. **Returns Root Cause Analysis** – Which products, reps, or customer types have elevated return rates?
5. **Seasonal Demand Patterns** – How does volume and mix change by month/quarter?
6. **Customer Lifetime Value & Retention** – Which segments are most valuable and sticky?
7. **Discount Effectiveness** – Are deeper discounts driving profitable volume?
8. **Operational Cycle Time** – Order-to-ship performance and its relationship to returns.
9. **Territory & Segment Opportunity** – Where is the company underpenetrated?
10. **True Customer Profitability** – Net of returns, refunds, and shipping.

## Recommended Skills to Practice

**SQL**
- Multi-table joins (orders → items → products → customers → reps)
- Window functions (running totals, rank, YoY growth)
- Cohort / retention analysis
- Conditional aggregation and pivot-style queries

**Python / Pandas**
- Data cleaning and feature engineering (margin, seasonality flags)
- GroupBy aggregations and pivot tables
- RFM or customer segmentation
- Visualization (matplotlib/seaborn or Plotly)

**Excel**
- PivotTables and PivotCharts
- SUMIFS / COUNTIFS / XLOOKUP
- Data validation and dashboards
- What-if analysis on pricing and discount scenarios

## How to Use

1. Load the CSVs into your preferred tool (SQL database, Pandas, Power Query, etc.).
2. Start with the Business Cases sheet.
3. Build a clean analysis or dashboard that answers 2–3 of the cases.
4. Document your approach, insights, and recommendations as if presenting to the VP of Sales or CFO.
5. Add the project to your portfolio with clear business context and quantified impact.

## Notes

- All data is **synthetic** and generated for educational purposes only.
- Names, companies, and figures are fictional.
- Cost and margin figures are approximate and intended for practice; treat `cost_total` in order_items as the source of truth for product-level margin analysis.
- Feel free to extend the dataset (add inventory, marketing campaigns, weather data, etc.) for more advanced projects.

Happy analyzing!

— Created for data analytics portfolio practice
