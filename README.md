# Sales / E-commerce Power BI Project (Ready-to-build)

**What's included (Sales_Dashboard.zip):**
- `sales_data.csv` — synthetic India-style sales dataset (sample 2500 rows)
- `README.md` — this file with instructions, DAX measures, and visuals list
- `pbi_theme.json` — a modern dark theme you can import into Power BI
- `sample_screenshot.png` — placeholder chart you can use for GitHub README

## Quick steps to open in Power BI Desktop (free)
1. Download and unzip the ZIP file.
2. Open Power BI Desktop (latest free version).
3. **Get data → Text/CSV** and select `sales_data.csv` (or just open a .pbix if you already have one).
4. In Power Query Editor: ensure `OrderDate` is detected as Date, `Sales` and `Profit` as Decimal Number, `Quantity` as Whole Number.
5. Close & Apply.
6. Import theme: `View → Themes → Browse for themes` → choose `pbi_theme.json` for the modern dark look.
7. Create visuals listed below (or copy-paste DAX measures into your report).

## Recommended DAX measures (copy these into Power BI)
- **Total Sales**
```
Total Sales = SUM('sales_data'[Sales])
```
- **Total Profit**
```
Total Profit = SUM('sales_data'[Profit])
```
- **Total Orders**
```
Total Orders = DISTINCTCOUNT('sales_data'[OrderID])
```
- **Average Order Value (AOV)**
```
AOV = DIVIDE([Total Sales],[Total Orders],0)
```
- **Return Rate (%)**
```
Return Rate = DIVIDE(CALCULATE(COUNTROWS('sales_data'), 'sales_data'[ReturnFlag]=1), COUNTROWS('sales_data')) * 100
```
- **Sales YoY Growth**
```
Sales YoY = 
VAR PrevYear = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('sales_data'[OrderDate]))
RETURN DIVIDE([Total Sales] - PrevYear, PrevYear, 0)
```

## Suggested visuals to build (layout idea)
- Top-left: KPI cards — Total Sales, Total Profit, Total Orders, AOV, Return Rate
- Top-center: Slicer bar — Year, Month, State, Category, Segment
- Main: Time series — Monthly Sales Trend (line chart)
- Left pane: Bar chart — Sales by Category (stacked by Segment)
- Right pane: Map or Treemap — Sales by State (or filled map)
- Bottom: Table / Matrix — Top 10 Products (with Sales, Quantity, Profit)
- Additional: Top 5 Customers (bar chart), Sales vs Profit scatter, Return count gauge

## Styling tips
- Use `pbi_theme.json` to import colors, fonts, and backgrounds.
- Use card visuals for KPIs; set units (K / L) using display units in formatting.
- Add bookmarks & buttons to toggle between overview and product-level pages.

## GitHub-ready
When uploading to GitHub, create a repo folder `Sales_Dashboard/` and add:
- `Sales_Dashboard.zip` (or unzip contents into repo)
- `README.md` with screenshots (use `sample_screenshot.png` or replace with your own)
- `screenshots/` folder (optional) — add 2-3 screenshots of the report

---
If you want, I can now:
- Generate **a .pbix file** for you by exporting a Power BI template — *Note: I cannot create a real .pbix in this environment*, but I can provide exact step-by-step instructions + a complete theme + sample visuals and DAX so you can open the CSV and have a working interactive report in under ~15 minutes.
- Or I can instead create a Power BI Desktop friendly `.pbit` template text (limited) and more advanced step-by-step with exact formatting values for each visual so you (or I) can reproduce the PBIX quickly.
