# Business Requirements Document (BRD)
## Project: Supermart Grocery Sales Dashboard (SapphireIQ Internship Project)

### 1. Project Context & Stakeholder Goal
**Ram** is building a **Supermart Grocery Sales Dashboard** as part of his **Data Science Internship at SapphireIQ**. The management team wants a clear, accessible dashboard that consolidates **sales, profit, products, discounts, and geographic performance** in one place so leadership can make informed decisions without manually scanning thousands of raw rows.

### 2. Scope & Dataset
* **Source Dataset:** `Supermart Grocery Sales - Retail Analytics Dataset.csv` (**9,994** order records, **14** raw columns, covering **Jan 3, 2015 – Dec 30, 2018** across **Tamil Nadu**).
* **Primary Deliverable:** `SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx` containing an Executive Dashboard, 6 native Excel PivotTables, dynamic formula summary sheets, an Insights & Recommendations tracker, and an enriched Raw Data tab.

### 3. Objectives & Functional Requirements

#### Objective 1: Understand Overall Sales Performance
* **Business Question:** *How is the overall grocery business performing?*
* **Required Outputs:**
  1. Total Sales and Total Profit (alongside supporting KPIs such as Profit Margin %, Total Orders, Average Order Value, and Average Discount).
  2. Category share of total sales across all product categories.
  3. Sales movement over time (annual trajectory and monthly/seasonal patterns).
  4. Regional sales comparison across regions (`West`, `East`, `Central`, `South`, `North`).

#### Objective 2: Understand Product Performance
* **Business Question:** *Which products and categories are driving sales and profit?*
* **Required Outputs:**
  1. Top-performing categories and sub-categories ranked by sales.
  2. Identification of high-sales items/sub-categories with comparatively lower profit margins requiring attention.

#### Objective 3: Understand Profit and Discount
* **Business Question:** *How are discounts and profit related to business performance?*
* **Required Outputs:**
  1. Highest-profit categories and regions.
  2. Evaluation of the relationship between discount rates and profit / profit margin across discount bands.

#### Objective 4: Understand Geographic Performance
* **Business Question:** *Which locations are contributing most to the business?*
* **Required Outputs:**
  1. State (`Tamil Nadu`) and top cities generating the highest sales.
  2. Identification of high-sales locations with comparatively lower profit margins.

### 4. Non-Functional & Presentation Requirements
* **Clarity for Non-Technical Readers:** Clean visual hierarchy, intuitive chart types (including pie charts, trend lines, and ranked bars), custom supermarket/grocery visual badges, and plain-language takeaways.
* **Dynamic Integrity:** Key totals and ratios driven by Excel formulas and native PivotTables referencing `Raw Data`.