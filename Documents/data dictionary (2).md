# Data Dictionary — Supermart Grocery Sales Workbook

This document defines the original source columns in `Supermart Grocery Sales - Retail Analytics Dataset.csv` (`A1:N9995`) and the engineered helper columns added in `Raw Data` (`O1:S9995`) of `SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx`.

## 1. Original Source Fields (`A:N` — 9,994 Records)

| Column | Field Name | Data Type | Description & Analytical Role |
| :--- | :--- | :--- | :--- |
| **A** | `Order ID` | Text | Unique identifier for each order record (e.g., `OD1`–`OD9994`). |
| **B** | `Customer Name` | Text | Name of the customer placing the order. |
| **C** | `Category` | Text | High-level grocery category (7 categories: `Eggs, Meat & Fish`, `Snacks`, `Food Grains`, `Bakery`, `Beverages`, `Fruits & Veggies`, `Oil & Masala`). |
| **D** | `Sub Category` | Text | Granular product sub-category (23 sub-categories such as `Health Drinks`, `Soft Drinks`, `Cookies`, `Spices`, `Masalas`, `Cakes`). |
| **E** | `City` | Text | Delivery city within Tamil Nadu (24 cities such as `Bodi`, `Tenkasi`, `Vellore`, `Dharmapuri`, `Tirunelveli`, `Salem`). |
| **F** | `Order Date` | Date | Date on which the order was placed (`2015-01-03` to `2018-12-30`). |
| **G** | `Region` | Text | Operational region label (`West`, `East`, `Central`, `South`, `North`). |
| **H** | `Sales` | Currency (₹) | Order sales value in INR. |
| **I** | `Discount` | Decimal / % | Discount rate applied to the order (`0.10` to `0.35`, i.e., `10%` to `35%`). |
| **J** | `Profit` | Currency (₹) | Net profit earned on the order in INR. |
| **K** | `State` | Text | State of transaction (`Tamil Nadu` across all 9,994 records). |

*(Note: Columns `L:N` in the raw CSV represent trailing/auxiliary fields preserved in the source table without null-row loss.)*

---

## 2. Engineered Helper Columns (`O:S` in `Raw Data`)

| Column | Field Name | Formula / Logic | Purpose |
| :--- | :--- | :--- | :--- |
| **O** | `Year` | `=YEAR(F2)` | Extracts the 4-digit calendar year (`2015`–`2018`) for annual trends and slicers. |
| **P** | `Quarter` | `="Q"&ROUNDUP(MONTH(F2)/3,0)&"-"&YEAR(F2)` | Groups orders into fiscal/calendar quarters (`Q1-2015` to `Q4-2018`). |
| **Q** | `Month_Year` | `=TEXT(F2,"yyyy-mm")` | Chronological monthly key (`2015-01` to `2018-12`) for trend charts and PivotTables. |
| **R** | `Profit_Margin_Pct` | `=IF(H2>0,J2/H2,0)` | Order-level net profit margin ratio (`Profit / Sales`). |
| **S** | `Discount_Band` | `=IF(I2<=0.15,"10% - 15%",IF(I2<=0.20,"16% - 20%",IF(I2<=0.25,"21% - 25%",IF(I2<=0.30,"26% - 30%","31% - 35%"))))` | Buckets discount rates into 5 management-friendly tiers for comparative analysis. |

---

## 3. Core Dashboard KPI Formulas (`KPI Summary` & `Executive Dashboard`)

* **Total Sales:** `=SUM('Raw Data'!H2:H9995)` → **₹1,49,56,982.00**
* **Total Profit:** `=SUM('Raw Data'!J2:J9995)` → **₹37,47,121.20**
* **Profit Margin %:** `=Total_Profit / Total_Sales` → **25.05%**
* **Total Orders:** `=COUNTA('Raw Data'!A2:A9995)` → **9,994**
* **Average Order Value (AOV):** `=Total_Sales / Total_Orders` → **₹1,496.60**
* **Average Discount:** `=AVERAGE('Raw Data'!I2:I9995)` → **22.68%**