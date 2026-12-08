# Insights & Recommendations — Supermart Grocery Sales Dashboard

This document translates the analytical findings from `SapphireIQ_Supermart_Grocery_Master_Dashboard_v2.xlsx` into prioritized, actionable recommendations for each objective in the SapphireIQ project brief.

---

## 1. Overall Sales Performance
* **Finding 1A (Growth & Seasonality):** Total sales reached **₹1,49,56,982** and total profit reached **₹37,47,121.20** (**25.05%** margin across **9,994** orders). Sales rose every year (**₹29.76L** in 2015 → **₹31.32L** in 2016 → **₹38.72L** in 2017 → **₹49.78L** in 2018), with strong spikes during September–December.
  * **Recommendation:** Plan seasonal inventory buffers and staffing **25–30%** above baseline ahead of Q3–Q4 peaks, and establish a **+18% to +20%** forward revenue target (~₹58.7L–₹59.7L) anchored on multi-year momentum.
* **Finding 1B (Category & Regional Concentration):** **Eggs, Meat & Fish** (**₹22,67,401** / **15.16%**) and **Snacks** (**₹22,37,546** / **14.96%**) lead category sales, while **West** (**₹47,98,743** / **32.08%**) and **East** (**₹42,48,368** / **28.40%**) drive over **60%** of total revenue (**North** has only 1 order / **₹1,254**).
  * **Recommendation:** Maintain core replenishment SLAs in **West** and **East** while auditing whether the single **North** record (`OD1`) reflects a data-entry/tagging anomaly rather than an active market.

---

## 2. Product Performance
* **Finding 2A (Top Revenue Sub-Categories):** **Health Drinks** (**₹10,51,439**), **Soft Drinks** (**₹10,33,874**), **Cookies** (**₹7,68,213**), **Breads & Buns** (**₹7,42,586**), and **Noodles** (**₹7,35,435**) generate the highest sub-category sales.
  * **Recommendation:** Feature high-velocity beverages and bakery/snack staples in prominent end-cap and cross-merchandising placements to lift basket size above **₹1,496.60**.
* **Finding 2B (High Sales, Comparatively Low Profit):** Among top-10 sales sub-categories, **Spices** (**₹6,72,876** sales, **23.82%** margin), **Masalas** (**₹6,97,480** sales, **24.23%** margin), and **Cakes** (**₹6,85,612** sales, **24.56%** margin) trail the **25.05%** overall margin (alongside **Chicken** at **23.83%** and **Atta & Flour** at **23.92%**).
  * **Recommendation:** Renegotiate supplier cost rates, introduce value/house-brand SKUs on **Spices** and **Masalas**, and pair lower-margin volume drivers with higher-margin items (such as **Noodles** at **26.34%** margin).

---

## 3. Profit and Discount
* **Finding 3A (Top Profit Generators):** **Snacks** (**₹5,68,178.85**, **25.39%** margin) and **Eggs, Meat & Fish** (**₹5,67,357.22**, **25.02%** margin) lead category profit; **West** (**₹11,92,004.61**) and **East** (**₹10,74,345.58**) lead regional profit.
  * **Recommendation:** Protect promotional availability and freshness standards in **Snacks** and **Eggs, Meat & Fish** so core profit pools remain uninterrupted.
* **Finding 3B (Weak Relationship Between Discount and Profit):** Discounts range from **10.0%** to **35.0%** (mean **22.68%**) with near-zero linear correlation with profit ($r \approx 0.00002$) or profit margin ($r \approx 0.008$). Profit margins stay between **24.84%** and **25.60%** across bands, and average order value shows no meaningful lift from steeper discounts.
  * **Recommendation:** Cap broad-based promotional discounts around **20%–25%** and restrict **26%–35%** discounts to targeted stock clearance or seasonal campaigns rather than blanket storewide promotions.

---

## 4. Geographic Performance
* **Finding 4A (State & Leading Cities):** All **9,994** orders are in **Tamil Nadu**, led by **Bodi** (**₹2,47,873**), **Tenkasi** (**₹2,25,701**), **Vellore** (**₹2,25,617**), **Dharmapuri** (**₹2,20,077**), and **Tirunelveli** (**₹2,19,492**).
  * **Recommendation:** Benchmark store execution and stock availability in top-performing cities like **Bodi** (**26.43%** margin) to replicate best practices across peer cities.
* **Finding 4B (High Sales, Comparatively Low Profit Locations):** Among top-10 sales cities, **Salem** (**₹2,17,467** sales, #6) posts a lower profit margin (**22.61%**, avg discount **23.39%**), while **Kanyakumari (Central)** (**21.37%** margin) and **Pudukottai** (**22.16%** margin) sit at the lower end of profitability.
  * **Recommendation:** Conduct a localized cost and discount audit in **Salem**, **Kanyakumari (Central)**, and **Pudukottai**—examining delivery/handling costs, product mix, and discount frequency—to lift margins closer to the **25.05%** benchmark.