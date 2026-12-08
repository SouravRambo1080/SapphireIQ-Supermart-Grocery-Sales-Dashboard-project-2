# Supermart Grocery Sales Dashboard — SapphireIQ Internship Project

An end-to-end retail analytics and executive dashboard project built for **Ram** during his **Data Science Internship at SapphireIQ**. Starting from **9,994** grocery sales transactions (`Jan 3, 2015 – Dec 30, 2018`), this project transforms raw order records into an interactive, management-ready Excel workbook (`SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx`) backed by 6 native Excel PivotTables, dynamic KPI scorecards, 8 embedded charts (including pie charts and custom supermarket/grocery icons), and complete analytical documentation.

> **Internship Context:** Developed as part of a **Data Science Internship at SapphireIQ** (`Brilliant Minds. Intelligent Solutions.`), focused on answering core business questions around overall sales performance, product and margin drivers, discount-to-profit behavior, and geographic performance without requiring the management team to inspect raw rows.

---

## Executive Snapshot (2015–2018)

| KPI Metric | Value | Business Takeaway |
| :--- | :--- | :--- |
| **Total Sales** | **₹1,49,56,982.00** (~₹1.50 Cr) | Steady multi-year growth from **₹29.76L** (2015) to **₹49.78L** (2018), up **+67.28%** |
| **Total Profit** | **₹37,47,121.20** (~₹37.47L) | Healthy overall profitability across all 7 grocery categories |
| **Profit Margin %** | **25.05%** | Consistent margin profile across discount tiers (**24.84%–25.60%**) |
| **Total Orders** | **9,994** | All orders recorded in **Tamil Nadu** across 24 cities |
| **Average Order Value (AOV)** | **₹1,496.60** | Stable basket value across promotional brackets |
| **Average Discount** | **22.68%** | Ranges from **10.0%** to **35.0%**, with near-zero linear correlation with profit |

---

## Project Objectives Covered

1. **Objective 1 — Understand Overall Sales Performance:** Tracks total sales and profit, category share of revenue, chronological sales trends (annual growth and Q3–Q4 seasonality), and regional sales distribution.
2. **Objective 2 — Understand Product Performance:** Identifies top-performing categories and sub-categories by sales and highlights high-revenue sub-categories with comparatively lower profit margins (`Spices`, `Masalas`, `Cakes`, `Chicken`, `Atta & Flour`).
3. **Objective 3 — Understand Profit and Discount:** Compares profit across categories and regions and evaluates whether discounts (`10%–35%`) drive higher profit or erode margins.
4. **Objective 4 — Understand Geographic Performance:** Summarizes state-level (`Tamil Nadu`) and city-level performance (`Bodi`, `Tenkasi`, `Vellore`, etc.) and flags high-sales cities with lower profit margins (`Salem`, plus low-margin pockets in Central/Kanyakumari and Pudukottai).

---

## Workbook Architecture (`SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx`)

1. **`Executive Dashboard`**: 7 live formula KPI cards, 7 custom supermarket/grocery icons, 8 charts (including 2 pie charts for Category Share and Regional Share), and a management takeaway banner.
2. **`Pivot Tables`**: 6 native Excel PivotTables (`PT_Category`, `PT_Region`, `PT_Discount`, `PT_SubCategory`, `PT_City`, `PT_Monthly`) connected to `Raw Data` (`A1:P9995`), ready for one-click Excel Slicers.
3. **`KPI Summary`**: Formula-driven scorecard (`SUM`, `COUNTA`, `AVERAGE`, and ratio formulas) with business context notes.
4. **`Monthly Trend`**: 48-month time series (`2015-01` to `2018-12`) with sales, profit, order counts, profit margin %, and color-scale conditional formatting.
5. **`Category Analysis`**: Breakdown across all 7 grocery categories (`Eggs, Meat & Fish`, `Snacks`, `Food Grains`, `Bakery`, `Beverages`, `Fruits & Veggies`, `Oil & Masala`).
6. **`Sub-Category Analysis`**: All 23 sub-categories with a formula-driven `Margin Watch` flag below the `24.5%` threshold.
7. **`Discount Analysis`**: Performance across 5 discount bands (`10%–15%`, `16%–20%`, `21%–25%`, `26%–30%`, `31%–35%`).
8. **`Geographic Analysis`**: Regional totals and all 24 Tamil Nadu cities ranked by total sales.
9. **`Insights & Recommendations`**: Objective-by-objective findings, recommendations, and an interactive `Action Status` tracker (`Planned`, `In Progress`, `Approved`, `Completed`).
10. **`Raw Data`**: All **9,994** rows with frozen headers, auto-filters, formatted currencies/dates/percentages, and 5 helper columns (`Year`, `Quarter`, `Month_Year`, `Profit_Margin_Pct`, `Discount_Band`).

---

## Recommended Repository Structure

```text
supermart-grocery-sales-dashboard/
├── README.md
├── .gitignore
├── data/
│   └── Supermart Grocery Sales - Retail Analytics Dataset.csv
├── excel/
│   └── SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx
├── docs/
│   ├── BUSINESS_REQUIREMENTS.md
│   ├── DATA_DICTIONARY.md
│   ├── EXECUTIVE_SUMMARY.md
│   └── INSIGHTS_AND_RECOMMENDATIONS.md
└── assets/
    ├── dashboard_overview.png
    └── category_and_discount_charts.png
```

---

## How to Use & Refresh in Excel

1. Open `excel/SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx` in Microsoft Excel.
2. Review KPIs and charts on **`Executive Dashboard`**.
3. Go to **`Pivot Tables`**, click inside any PivotTable, and select **PivotTable Analyze → Insert Slicer** (`Category`, `Region`, `Year`, `City`, `Discount_Band`) for interactive filtering.
4. Whenever `Raw Data` is updated, click **Data → Refresh All** to update all PivotTables and formulas.