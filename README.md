# Amazon Sales Analysis Dashboard

An interactive Excel dashboard that analyzes Amazon sales data across product categories, customer regions, payment methods, customer segments and ratings.

![Dashboard](images/dashboard.png)

## Project Objective

To turn order-level sales data into a single view that shows overall performance and compares revenue, orders, quantity, discounts and ratings across business segments.

## Tools Used

- Microsoft Excel
- Pivot Tables and Pivot Charts
- Slicers for interactive filtering

## Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | ₹3,28,66,574 |
| Total Orders | 50,000 |
| Total Quantity | 1,49,970 |
| Average Discount | 13.3% |
| Average Rating | 3.00 |

## Interactive Filters

- **Product Category:** Beauty, Books, Electronics, Fashion, Home & Kitchen, Sports
- **Payment Method:** Cash on Delivery, Credit Card, Debit Card, UPI and others
- **Customer Region:** Asia, Europe, Middle East, North America

## Analysis Performed

1. **Revenue by Category:** compares total revenue across six product categories.
2. **Revenue by Customer Segment:** splits revenue among Low-Range, Mid-Range and Premium customers.
3. **Average Order Value by Segment:** compares order value with total revenue for each segment.
4. **Payment Method Distribution:** shows the share of orders for each payment method.
5. **Regional Analysis:** compares total quantity and average discount by region.
6. **Top 10 Products:** ranks product IDs by revenue.
7. **Rating Category Distribution:** groups orders into Poor, Average, Good and Excellent.

## Key Insights

- **Categories are evenly balanced.** Beauty leads (about ₹55.5 lakh) and Sports is lowest (about ₹54.1 lakh), a gap of under 3%.
- **Mid-Range customers drive the most revenue** (48%), followed by Premium (36%) and Low-Range (16%).
- **Premium customers have the highest average order value.**
- **Payment methods are evenly used,** at about 20% of orders each.
- **Regions perform similarly.** The Middle East has the highest quantity and Europe the lowest, but the difference is only about 1%.
- **Ratings need attention.** 51% of orders fall in the Poor rating category, while only 24% are Good or Excellent.
- **Product 1931 is the top earner** among the Top 10 products.

## Possible Future Improvements

- Monthly and yearly sales trends
- Profit and margin analysis (if cost data is available)
- Revenue by region
- Effect of discounts on quantity and revenue
- Ratings by product category
- Order status and returns analysis

## Workbook Contents

The Excel workbook includes:
- `amazon_sales_dataset`: the source dataset (50,000 records).
- `DashBoard`: the interactive dashboard.
- `Measures`: supporting measures and analysis tables.

## Project Files

- `Amazon_Sales_Dashboard.xlsx` — original Excel workbook with the dashboard and supporting sheets.
- `data/amazon_sales_dataset.csv` — CSV export of the source-data worksheet.
- `images/dashboard.png` — dashboard preview.
- `images/pivot_tables_and_measures.png` — preview of pivot tables and measures.
- `README.md` — project overview, analysis performed and key findings.

## How to Use

1. Download or clone this repository.
2. Open `Amazon_Sales_Dashboard.xlsx` in Microsoft Excel.
3. Open the `DashBoard` sheet to explore the dashboard.
4. Use the slicers to filter the dashboard by product category, payment method and customer region.

