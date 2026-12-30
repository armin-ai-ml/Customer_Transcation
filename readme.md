# 📊 Customer Transaction Intelligence — Executive Sales & RFM Analytics

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Tool](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat-square&logo=microsoft-excel)
![Dataset](https://img.shields.io/badge/Dataset-250%20Transactions-blue?style=flat-square)
![Customers](https://img.shields.io/badge/Unique%20Customers-50-orange?style=flat-square)
![Revenue](https://img.shields.io/badge/Audited%20Revenue-%24229%2C192.47-success?style=flat-square)

**Role:** Data Analyst / MIS Executive  
**Tools:** Microsoft Excel (Dynamic Formulas, Pivot Tables, Conditional Formatting, What-If / Scenario Analysis, Linear Regression, RFM/Pareto Modeling, Data QA)  
**Dataset Period:** April 2024 – April 2025  

## 🎥 Project Explanation

For a detailed explanation of this Customer Transaction Analysis project, including data cleaning, Excel formulas, Pivot Tables, KPI analysis, and dashboard development, please watch the project presentation below.

🔗 **[Watch Project Explanation](https://drive.google.com/file/d/1IknodHq9-90HXsJjMxAl95mn7vXvJNYI/view?usp=sharing)**
---

## 🎯 1. Executive Summary (30-Second Interview Pitch)

Audited an end-to-end retail transaction workbook containing **250 transactions (\$229,192.47 total revenue)** across **50 unique customers**. During data QA, I identified and resolved a critical legacy **19-row dashboard scoping bug** that understated KPIs by **92.7%** (\$16,669.41 vs. \$229,192.47). I rebuilt the workbook into a dynamic, formula-driven executive dashboard featuring **RFM/Pareto customer concentration**, **driver-based revenue scenario modeling**, and **actionable business recommendations**.

---

## 🔄 2. Project Workflow & Architecture Flowchart

```mermaid
flowchart LR
    A[📥 Raw Data\ntbl_Transactions\n250 Rows] --> B[🔍 Data QA & Audit\n0 Nulls | 0 Dupes\nMath Verified]
    B --> C[⚠️ Bug Detected\nLegacy Sheets Scoped\nto Only 19 Rows]
    C --> D[🛠️ Dynamic Rebuild\nSUMIF / COUNTIF / Pivot\nRFM & Scenario Models]
    D --> E[📊 Executive Dashboard\nKPIs, Trends & Charts]
    E --> F[💡 Business Insights\nCross-Sell & Regional\nGrowth Playbook]
```

### Data Audit Pipeline

```mermaid
flowchart TD
    S[Start Audit] --> R1{Row Count == 250?}
    R1 -- Yes --> R2{Missing Values == 0?}
    R2 -- Yes --> R3{Qty × Unit_Price == Total_Amount?}
    R3 -- Yes --> R4[✅ Verified Full Dataset: $229,192.47]
    R4 --> R5[📈 Upgraded KPIs, Regression & RFM Tabs]
    R5 --> R6[🚀 Recruiter-Ready Portfolio]
```

---

## 🔍 3. Business Problem & Data Audit

* **🚨 Critical Issue Identified:** Legacy analysis sheets (`KPI Analysis`, `Dashboard`, `Linear Regression`, `High Value Customers`) referenced only the first **19 rows** instead of the complete **250-row dataset** (`tbl_Transactions`).
* **✅ Data Quality Verification:**
  * **Row Count:** 250 unique transactions (0 duplicate `Transaction_ID`s)
  * **Completeness:** 0 missing/null values across all 14 columns
  * **Math Integrity:** Verified `Quantity × Unit_Price = Total_Amount` with **\$0.00 discrepancy**

---

## 📊 4. Key KPIs & Metrics (Before vs. After Audit)

| Metric | Legacy Dashboard (19 Rows) | Audited Full Dataset (250 Rows) | Impact |
| :--- | :---: | :---: | :---: |
| **Total Revenue** | \$16,669.41 | **\$229,192.47** | +1,275% (Fixed) |
| **Total Transactions** | 19 | **250** | +231 txns recovered |
| **Average Order Value (AOV)** | \$877.34 | **\$916.77** | +4.5% |
| **Highest Single Transaction** | \$3,599.96 | **\$4,499.95** | +\$899.99 |
| **Lowest Transaction** | \$119.98 | **\$59.99** | Full range captured |
| **Regression (Qty → Revenue)** | Slope 139.77, $R^2 = 0.028$ | **Slope 353.79, Intercept -148.85, $R^2 = 0.210$** | 7.5× stronger fit |

---

## 💡 5. Key Business Insights

1. **💻 Category Concentration:** **Electronics** dominates total sales with **\$171,756.05 (74.9% of revenue)** across 131 transactions, followed by **Furniture** (\$49,097.68) and **Appliances** (\$8,338.74).
2. **🗺️ Regional Performance:** **East (\$59,288.39)** and **North (\$50,808.31)** are the top revenue-generating regions, while **South (\$36,398.75)** has the lowest contribution.
3. **🏆 Top Products:** **Laptop** (\$67,499.25) and **Smartphone** (\$67,199.04) drive the highest revenue; **Bookshelf** leads in transaction frequency (35 orders, 102 units).
4. **🛍️ Cross-Sell Potential:** **82.0% of customers** purchase across 2 or more product categories.
5. **👑 Top Customers:** Mark Carter (`CUST025`) leads total spend at **\$9,399.86**, followed by Edward Mitchell (`CUST029`) at **\$8,799.86**.

---

## 🖼️ 6. Project Visual Gallery (All 26 Screenshots)

> **📁 GitHub Setup Tip:** Place all 26 image files inside a `screenshots/` folder in the same directory as `README_Case_Study.md` so GitHub renders every preview automatically.

### A. Executive Dashboard & Raw Data Foundation
![Dashboard](screenshots/Dashboard.png)
![Transactions Part 1](screenshots/tbl_transcation%201.png)
![Transactions Part 2](screenshots/tbl_transcation%202.png)
![Analysis](screenshots/analysis.png)
![Timestamp Analysis](screenshots/Timestamp%20analysis.png)

### B. Filtering, Validation & Conditional Formatting
![Filter Analysis 1](screenshots/filter%20analysis%201%20.png)
![Filter Analysis 2](screenshots/filter%20analysis%202.png)
![Conditional Formatting](screenshots/conditional%20formatting%20.png)
![List Comparison](screenshots/list%20comparison%20.png)

### C. KPI, Customer & Statistical Analysis
![KPI Analysis](screenshots/KPI%20analysis%20.png)
![High Value Customers](screenshots/high%20value%20customers.png)
![Linear Regression Analysis](screenshots/linear%20regression%20analysis.png)
![Scenario Analysis](screenshots/scenario%20analysis.png)

### D. Pivot Tables & Breakdowns
![Pivot Analysis 1](screenshots/pivot%20analysis%201.png)
![Pivot Analysis 2](screenshots/pivot%20analysis%202.png)
![Pivot Analysis 3](screenshots/pivot%20analysis%203.png)
![Regional Analysis](screenshots/regional%20analysis.png)
![Product Analysis](screenshots/product%20analysis.png)

### E. Pivot Charts & Visualizations
![Pivot Chart 1](screenshots/pivot%20chart%201.png)
![Pivot Chart 2](screenshots/pivot%20chart%202.png)
![Pivot Chart 3](screenshots/pivot%20chart%203.png)
![Pivot Chart 4](screenshots/pivot%20chart%204.png)
![Pivot Chart 5](screenshots/pivot%20chart%205.png)
![Pivot Chart 6](screenshots/pivot%20chart%206.png)
![Pivot Chart 7](screenshots/pivot%20chart%207.png)
![Pivot Chart 8](screenshots/pivot%20chart%208.png)

---

## 🚀 7. Actionable Business Recommendations

* **🎁 Cross-Sell Bundling:** Pair high-margin **Furniture** and **Appliances** add-ons with **Laptop** and **Smartphone** purchases to lift order value from the existing 82% multi-category buyer base.
* **📍 Targeted Regional Growth:** Replicate **East/North** promotional strategies in **South** and **Central** regions to close the revenue gap.
* **📉 Driver-Based Forecasting:** Replace static Goal Seek snapshots with dynamic scenario modeling using **Growth %**, **Discount %**, and **Return %** levers.

---

## 🗂️ 8. Workbook Structure

* `README_Case_Study` — Executive summary, audit story, insights, and recommendations
* `Executive_Dashboard` — Dynamic KPI cards, category & monthly trend tables, native Excel charts
* `RFM_Pareto` — Customer-level Recency, Frequency, Monetary segmentation & Pareto share
* `Scenario_Simulator` — Interactive net revenue forecasting across Conservative, Base, Growth, and Aggressive cases
* `tbl_Transactions` — Clean, validated 250-row source dataset

---

## 👤 9. Author

**Prepared by:** Armin Khareghat

**Role:** Aspiring Data Analyst / MIS Executive 

**Location:** Vansda, Gujarat, India 

**Connect:** 

[Linkedin](https://www.linkedin.com/in/armin-khareghat-278486264) 

[Github](https://github.com/armin-ai-ml)

[Email](arminkhareghat95@gmail.com) 

---
⭐ *If you found this case study helpful, feel free to star the repository and connect on LinkedIn!*
