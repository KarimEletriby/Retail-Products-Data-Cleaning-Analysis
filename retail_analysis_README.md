# 📊 Retail Products — Data Cleaning & Analysis Report

A professional data cleaning and analysis project on a retail products dataset
covering 5 product categories across 6 Egyptian cities.

---

## 📌 Project Overview

The client requested:
- Clean a CSV dataset containing retail product records
- Handle data quality issues (duplicates, missing values, pricing errors)
- Perform exploratory analysis on product and city performance
- Deliver 4 professional visualizations
- Export a clean, structured Excel file for review

---

## 📂 Deliverables

| File | Description |
|------|-------------|
| `analysis_notebook.ipynb` | Full documented notebook (8 sections) |
| `ChefLink_Clean_Report.xlsx` | Clean Excel file with 4 sheets |
| `charts/chart1_category_profit.png` | Total Profit by Product Category |
| `charts/chart2_city_profit.png` | Total Profit by Store City |
| `charts/chart3_discount_vs_margin.png` | Discount Level vs Profit Margin |
| `charts/chart4_demand_comparison.png` | High Demand vs Normal Comparison |
| `README.md` | This file |

---

## 📊 Dataset Description

| Property | Value |
|----------|-------|
| Original rows | 10,000 |
| Rows after cleaning | 8,310 |
| Columns (original) | 7 |
| Columns (after engineering) | 9 |
| Product categories | 5 |
| Cities covered | 6 |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| `Product_Category` | Text | Type of product (Furniture, Appliances, etc.) |
| `Store_City` | Text | City where the store is located |
| `Cost_Price_EGP` | Numeric | Product cost price in Egyptian Pounds |
| `Discount_Percent` | Numeric | Discount percentage applied (0–30%) |
| `Customer_Rating` | Numeric | Customer rating (1.0–5.0) |
| `Selling_Price_EGP` | Numeric | Actual selling price in Egyptian Pounds |
| `High_Demand` | Binary | 1 = High demand product, 0 = Normal |
| `Profit_EGP` *(engineered)* | Numeric | Selling Price − Cost Price |
| `Profit_Margin_%` *(engineered)* | Numeric | (Profit / Cost) × 100 |

---

## 🧹 Data Cleaning Steps

| # | Issue Found | Fix Applied |
|---|-------------|-------------|
| 1 | 1,690 rows where `Selling_Price < Cost_Price` (16.9%) | Removed — business logic violation (data entry errors) |
| 2 | No missing values found | No action needed |
| 3 | No duplicate rows found | No action needed |
| 4 | City and category names were consistent | No action needed |
| 5 | Added `Profit_EGP` column | Derived: Selling − Cost |
| 6 | Added `Profit_Margin_%` column | Derived: (Profit / Cost) × 100 |

### Before / After

```
Original records  : 10,000
Removed (errors)  :  1,690  (16.9%)
Final clean rows  :  8,310
Missing values    :      0
Duplicate rows    :      0
Price violations  :      0
```

---

## 📈 Excel File Structure

| Sheet | Content |
|-------|---------|
| `Clean_Data` | Full cleaned dataset — 8,310 rows × 9 columns |
| `Category_Analysis` | Aggregated performance by product category |
| `City_Analysis` | Aggregated performance by store city |
| `Insights_Summary` | Key business findings in readable text format |

---

## 💡 Key Business Insights

### 1. Product Category Performance
- 🏆 **Furniture** → highest total profit: **812,323 EGP**
- 🏆 **Home Decor** → highest average margin: **18.99%**
- 📉 **Appliances** → lowest total profit: **749,133 EGP**
- All 5 categories perform similarly — no dominant outlier

### 2. City Performance
- 🏆 **Alexandria** → highest total profit: **685,600 EGP**
- 🏆 **Cairo** → highest profit margin: **19.08%**
- 🏆 **Giza** → best customer rating: **3.04 ⭐**
- 📉 **Asyut** → lowest on all metrics — needs operational review

### 3. Discount Strategy (Most Critical Finding)
| Discount Level | Avg Profit Margin | Status |
|---------------|:-----------------:|--------|
| Low (0–10%) | **28.26%** | ✅ Healthy |
| Mid (10–20%) | **14.50%** | ⚠️ Moderate |
| High (20–30%) | **6.59%** | 🔴 Danger Zone |

> Customer rating is **identical** across all discount levels (~2.99).
> Deep discounts destroy margins with **zero improvement** in customer satisfaction.

### 4. High Demand vs Normal Products
| Type | Avg Margin | Avg Rating |
|------|:----------:|:----------:|
| Normal Products | 19.71% | 2.77 ⭐ |
| High Demand Products | 15.66% | 3.60 ⭐ |

> High-demand products earn **lower margins** but have **better ratings** —
> suggesting they are sold at heavy discounts to drive volume.

---

## 🎯 Top 3 Recommendations

1. **🔴 Fix the data entry process** — 1,690 records had selling prices below
   cost price. This needs immediate attention at the operational level.

2. **💸 Reduce deep discounts (20–30%)** — they cut margins by 77% compared
   to low-discount items with zero improvement in customer satisfaction.

3. **📈 Re-price high-demand products upward** — customers are already highly
   satisfied (3.60 ⭐ rating), indicating strong willingness to pay more.
   A 5% price increase on high-demand items would significantly boost profitability.

---

## 🗂️ Notebook Structure

| Section | Phase |
|---------|-------|
| 1 | Setup & Imports |
| 2 | Load Data & First Inspection |
| 3 | Data Quality Assessment |
| 4 | Data Cleaning & Standardization |
| 5 | EDA & Analysis |
| 6 | Visualizations (4 charts) |
| 7 | Business Insights Summary |
| 8 | Export Clean Excel File |

---

## 🚀 How to Run

1. Open `analysis_notebook.ipynb` in **Google Colab** or **Jupyter Notebook**
2. Install dependencies if running locally:
```bash
pip install pandas numpy matplotlib seaborn openpyxl
```
3. Upload the raw CSV file when prompted in Section 2
4. Run all cells sequentially from top to bottom
5. The Excel file and charts will be generated and downloaded automatically

---

## ⚠️ Notes & Limitations

- The original dataset did not contain a funding status column
  (Approved / Rejected / Pending) as described in the brief.
  Analysis was adapted to the actual available data.
- 16.9% of records were removed due to pricing errors.
  The source data entry process should be reviewed to prevent this.
- Analysis covers a single snapshot — no date column was available
  for time-series or trend analysis.

---

## 👤 Author

End-to-end Data Cleaning & Analysis project —
from raw messy data to a clean, structured Excel report
with professional visualizations and actionable business insights.
