# Sales & Revenue Analysis Dashboard

A browser-based interactive sales analytics dashboard inspired by the supplied Power BI reference image.

## Features
- KPI cards: total sales, profit, orders, customers, and quantity
- Monthly sales and profit chart
- Sales by category and segment
- Top 5 products and customers
- Sales vs. profit by city
- Interactive month, category, segment, and city filters
- Import CSV and Excel (`.xlsx` / `.xls`) files
- Included sample dataset (`sales_data.csv`)

## Run in VS Code
1. Extract the ZIP file.
2. Open the `sales-revenue-analysis-dashboard` folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `index.html` and select **Open with Live Server**.

You can also run a local server from the project folder:
```bash
python -m http.server 5500
```
Then open `http://localhost:5500`.

Internet is required on first load for Chart.js, SheetJS, and Google Fonts CDN resources.

## Import your own data
Click **Import data** and choose a CSV or Excel file. The first worksheet is used for Excel files. Use these column names for the best results:

| Column | Required |
|---|---|
| Order ID | Recommended |
| Order Date or Month | Recommended |
| City | Optional |
| Category | Optional |
| Segment | Optional |
| Product | Optional |
| Customer | Optional |
| Quantity | Optional |
| Sales (or Revenue) | Recommended |
| Profit | Optional |

The dashboard accepts common alternatives such as `Date`, `OrderID`, `Product Name`, `Customer Name`, `Qty`, and `Amount`.

## Notes
- The included 300-row dataset is synthetic sample data for demonstration, not real company data.
- Currency is displayed as USD by default. Change the `money()` formatter in `app.js` if you need another currency.
- This is a web dashboard project, not a native Power BI `.pbix` file.
