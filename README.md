# Retail Performance & Executive Dashboard

An end-to-end Power BI analytics project analyzing **$282.4M** in retail revenue (**4.54M** orders, **7.1M** units sold) across stores, basket efficiency (UPT), profit margins (**66.5%**), and return rates (**4.8%**) covering **2023 Q1 – 2025 Q1** to evaluate revenue concentration, branch performance, profitability, and return risk.

---

## Project Overview & Business Context
Retail leadership needs a single executive view that connects top-line revenue and quarterly profit momentum with store-level basket economics and return drag. This report structures the analysis into three focused pages:
1. **Executive Sales Overview:** Revenue scale, growth vs. prior period, store/sub-category concentration, and quarterly profit trajectory.
2. **Basket Analytics & Branch Efficiency:** Unit volume, basket size (UPT), average order value (AOV), and volume-vs-margin positioning.
3. **Profitability & Returns:** Total profit, returned units, return rate distribution across stores, and conditional risk flagging across sub-categories.

---

## Executive KPI Summary
| KPI | Value | Context / Benchmark |
| :--- | :--- | :--- |
| **Total Revenue** | $282.4M | +2.7% vs. previous period |
| **Total Profit** | $187.9M | 66.5% overall profit margin |
| **Total Orders** | 4.54M | Avg. Order Value (AOV): $62.2 |
| **Total Units Sold** | 7.1M | Units Per Transaction (UPT): 1.6 |
| **Return Rate (%)** | 5.3% | Returned Units: 373.9K (Returned Units / Total Units Sold)

---

## Data Engineering & ETL Pipeline (Power Query)
- **Fact Table Grain:** Line-item transaction records in `Fact_Transactions` (`Invoice ID (PK)` + `Line`), capturing `Date (FK)`, `DateTime`, `Customer ID (FK)`, `Employee ID (FK)`, `Product ID (FK)`, `Store ID (FK)`, `Quantity`, `Unit_Price_USD`, `Cost_USD`, `Discount`, `Net_Price_USD`, `Total_NetSales_USD`, `Payment Method`, and `Transaction Type`.
- **Transformations & Shaping:** Applied multi-stage Power Query cleanup (`Changed Type`, `Renamed Columns`, `Merged Queries`, `Expanded Dim_Products`, `Added Custom`, and `Removed Columns`), including dropping redundant/pre-normalized columns (`Production Cost`, `Exchange_Rate_To_USD`, `Size`, `Currency`) in `Removed Columns4`.
- **Data Quality Profile:** Column profiling on `Fact_Transactions` shows **100% Valid**, **0% Error**, and **0% Empty** across the inspected transaction keys and numeric fields.

![Power Query ETL Pipeline](./Images/Power%20Query.png)

---

## Data Modeling & Star Schema
Organized around a central `Fact_Transactions` table with one-to-many (`1:*`) relationships to core dimensions and a dedicated measures table (`_key Measures`):
- **Fact Table:** `Fact_Transactions`
- **Dimension Tables:**
  - `Dim_Calender` (`Date` hierarchy: Year, Quarter, Month, Day)
  - `Dim_Products` (`Product ID (PK)`, `Category`, `Sub Category`, `Production Cost`)
  - `Dim_Stores` (`Store ID (PK)`, `Store Name`, `City`, `Country`, `Number of Employees`)
  - `Dim_Customers` (`Customer ID (PK)`, `Name`, `City`, `Country`)
  - `Dim_Employees` (`Employee ID (PK)`, `Name`, `Position`, `Store ID (FK)`)
- **Supporting / Disconnected Table:** `Dim_Products_CrossSell` (`Sub Category`) used for cross-category / basket-affinity analysis without active join clutter.

![Star Schema Data Model](./Images/Data%20Model.png)

---

## DAX Measures Catalog (`_key Measures`)
The semantic layer centralizes **23 measures** inside `_key Measures`:
- **Core Financials & Volume:** `Total Revenue`, `Total Cost`, `Total Profit`, `Profit Margin %`, `Total Orders`, `Total Units Sold`, `Avg. Order Value`, `Units Per Transaction (UPT)`.
- **Period-over-Period Growth:** `Prev. Month Sales`, `MOM Sales Growth (%)`, `Sales vs PM %`, `Revenue vs PM Label`.
- **Returns & Basket Affinity:** `Returned Units`, `N. of Transactions_Return`, `Return Rate (%)`, `Orders Bought Together`, `Cross Selling Score`.
- **Dynamic Titles:** `AOV by Store Dynamic Title`, `Dynamic Store Donut Title`, `Quarterly Profit Dynamic Title`, `Return Rate Store Title`, `SubCategory Dynamic Title`, `Units Margin Scatter Title`.

Key documented logic:
```dax
Returned Units = ABS(CALCULATE(SUM('Fact_Transactions'[Quantity]), 'Fact_Transactions'[Transaction Type] = "مرتجع"))
```

![DAX Measures Catalog](./Images/Measures.png)

---

## Page-by-Page Breakdown & Insights

### 1. Executive Sales Overview
Supports interactive filtering by **Store Name** and **Year**, combining KPI cards, a donut chart, a horizontal bar chart, a quarterly column chart, and an executive commentary box.
- **Top 5 Stores by Revenue (Share of Shown Top 5 = $93.2M; 33.0% of Total $282.4M):** 
  - `USA - Branch 001` ($21.2M, 22.8% of Top 5)
  - `USA - Branch 002` ($20.2M, 21.7% of Top 5)
  - `China - Branch 006` ($18.5M, 19.9% of Top 5)
  - `China - Branch 008` ($18.1M, 19.4% of Top 5)
  - `China - Branch 009` ($15.2M, 16.3% of Top 5)
- **Top Sub-Categories by Revenue:**
  - `Coats and Blazers`: $38.4M (17.5% of visible Sub-Category scope via ALLSELECTED; ~13.6% of total $282.4M revenue)
  - `Pants and Jeans`: $35.9M
  - `Suits and Blazers`: $27.1M
  - `Suits and Sets`: $26.7M
  - `Sportswear`: $25.4M
  - `Dresses and Jumpsuits`: $17.7M
  - `Sweaters and Sweatshirts`: $13.0M
  - `Sweaters and Knitwear`: $13.0M
  - `Shirts and Blouses`: $11.5M
  - `T-shirts and Polos`: $11.1M
- **Quarterly Profit Trajectory:**
  - `2023`: Q1 ($14.1M), Q2 ($19.2M), Q3 ($18.3M), Q4 ($29.7M)
  - `2024`: Q1 ($16.9M), Q2 ($21.7M), Q3 ($21.7M), Q4 (**$34.5M** peak)
  - `2025`: Q1 (**$11.8M** latest reported quarter)
- **Recommended Actions:** Prioritize inventory availability and promotional execution on top-performing categories while auditing margin drivers and Q1 2025 volume/branch variances.

![Executive Sales Overview](./Images/Executive%20Sales%20Overview.png)

### 2. Basket Analytics & Branch Efficiency
Connects unit volume (**7.1M**), basket depth (**1.6 UPT**), and return rate (**4.8%**) to branch pricing/basket power and sub-category margin balance.
- **Avg. Order Value (AOV) by Store (Top 10):**
  - `China - Branch 008`: $69.0
  - `China - Branch 007`: $69.0
  - `China - Branch 010`: $68.9
  - `China - Branch 006`: $68.3
  - `China - Branch 009`: $68.1
  - `USA - Branch 004`: $63.2
  - `USA - Branch 003`: $62.9
  - `USA - Branch 001`: $62.8
  - `USA - Branch 005`: $62.7
  - `USA - Branch 002`: $62.6
- **Units vs. Profit Margin by Sub-Category:**
  - Most sub-categories cluster between **62% and 70%** profit margin.
  - Leading volume anchor: `Pants and Jeans` (**686.8K** units, **67.0%** profit margin).
- **Recommended Actions:** Benchmark lower-AOV stores against top-performing branches, investigate drivers behind store outperformance, and review sub-categories with elevated return rates or compressed margins to lift net basket efficiency.

![Basket Analytics & Branch Efficiency](./Images/Basket%20Analytics%20%26%20Branch%20Efficiency.png)

### 3. Profitability & Returns
Isolates return exposure against total profit (**$187.9M**) and returned volume (**373.9K** units) using dynamic titles, inline data bars, and rule-based conditional formatting.
- **Return Rate (%) by Store (Top 10):**
  - `Spain - Branch 027`: 5.5%
  - `Portugal - Branch 032`: 5.4%
  - `France - Branch 021`: 5.4%
  - `UK - Branch 017`: 5.4%
  - `UK - Branch 019`: 5.4%
  - `Spain - Branch 028`: 5.4%
  - `Germany - Branch 011`: 5.4%
  - `Spain - Branch 030`: 5.4%
  - `France - Branch 024`: 5.4%
  - `Spain - Branch 026`: 5.4%
- **Sub-Category Profitability & Return Watchlist:**
  - **Core Margin Anchors (5.3% return rate):** `Coats and Blazers` ($38.4M revenue, $25.7M profit), `Pants and Jeans` ($35.9M revenue, $24.0M profit), `Suits and Blazers` ($27.1M revenue, $18.6M profit), `Suits and Sets` ($26.7M revenue, $17.5M profit).
  - **Elevated Return Watchouts (5.4% — flagged via Rules):** `Sportswear` ($25.4M revenue, $17.4M profit) and `Sweaters and Knitwear` ($13.0M revenue, $8.5M profit).
  - **Table Total:** $282.4M revenue | $187.9M profit | 5.3% return rate.
- **Recommended Actions:** Audit sizing accuracy and product quality in `5.3%` stores and `5.4%` sub-categories first to protect high-margin core lines from margin erosion.

![Profitability & Returns](./Images/Profitability%20%26%20Returns.png)

---

## Design System & Formatting Standards
- **Cards & Containers:** `#FFFFFF` backgrounds, `#E2E8F0` borders, `8px` rounded corners, and `#1E293B` typography.
- **Visual Hierarchy:** Quiet navy bars for rankings, `M` display units for large currency/volume figures, subtle data bars on revenue, minimal table styling, and conditional formatting rules applied to `Values only` so the `Total` row stays clean.

---

## Data Quality & Model Notes
- **Disconnected Helper Table:** `Dim_Products_CrossSell` intentionally remains unjoined in the diagram view to support cross-category logic without circular dependencies.
- **Return Root-Cause Scope:** Current return metrics flag store and sub-category exposure (`4.8%`–`5.0%`), while granular return reason codes require upstream POS/ERP enrichment.
- **Language Note:** Executive commentary inside report screenshots is in Arabic; documentation and metric definitions are standardized in English.

---

## Repository Structure
```text
Retail-Performance-Executive-Dashboard/
├── Retail-Performance-Executive-Dashboard.pbix
├── Images/
│   ├── Executive Sales Overview.png
│   ├── Basket Analytics & Branch Efficiency.png
│   ├── Profitability & Returns.png
│   ├── Data Model.png
│   ├── Measures.png
│   └── Power Query.png
└── README.md
```
> **Download the Power BI File (`.pbix`):** Due to GitHub's 25MB file size limit, the interactive dashboard file is hosted in the [Releases (`v1.0`)]
> (https://github.com/Alaa-Fouad5/Retail-Performance-Executive-Dashboard/releases/latest) section.
---

## Tools & Stack
- **Power BI Desktop** (Power Query ETL, Star Schema modeling, 23 DAX measures, dynamic titling, conditional formatting)
- **GitHub** (Versioned portfolio documentation and visual assets)
