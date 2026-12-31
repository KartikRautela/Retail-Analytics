# Retail-Analytics
Retail inventory analytics project built in Microsoft Excel and Power BI, covering data cleaning, closing-stock reconciliation, DC vs. Store shrink and stockout audits, supplier lead-time risk analysis, and revenue/channel performance visualization.
> *Note: Built on a simulated retail inventory dataset for portfolio demonstration of reconciliation, audit logic, and dashboarding.*

## What This Covers
- **Data Hygiene & Imputation:** Standardized raw entries, imputed missing unit costs via median logic, and separated raw inputs from cleaned analysis layers.
- **Reconciliation & Audits:** Verified closing stock against expected balances, isolating negative stock, shrink, and stockout exceptions across DC and store locations.
- **Supply & Commercial Views:** Tracked supplier lead-time exposure alongside sales, returns, and channel performance.

## Key Highlights
- **Orders & Volume:** 2,448 total orders | 51,442 units sold | 36,976 units received
- **Revenue:** ₹24,85,701 gross | ₹24,13,118 net | ₹46.91 avg order value per unit
- **Returns & Shrink:** 3,672 units returned (7.14% overall return rate) | 1,162 damaged/shrink units (DC: 0.53% vs. Store: 1.45%)
- **Channel Split:** DC 56.01% vs. Store 43.99%

## Files & Downloads
- **Excel Workbook (`Retail-Analysis.xlsx`):** [Download for Desktop Excel](https://github.com/KartikRautela/Retail-Analytics/raw/main/Retail-Analysis.xlsx) — 5 tabs (`Raw_Data`, `Cleaned_Data`, `Executive_Summary`, `Sales_&_Returns`, `Operations_&_Supply`)
- **Power BI Report (`DASHBOARD.pbix`):** [Download for Power BI Desktop](https://github.com/KartikRautela/Retail-Analytics/raw/main/DASHBOARD.pbix) ## Visuals

## Workbook Map (`Retail-Analysis.xlsx`)
- `Raw_Data` — Unmodified source records
- `Cleaned_Data` — Imputed, validated fields ready for modeling
- `Executive_Summary` — High-level KPIs and reconciliation rollups
- `Sales_&_Returns` — Revenue, return rates, and channel pivot views
- `Operations_&_Supply` — Stock audits, lead-time risk, and fulfillment pivots

Power BI Dashboard
![Power BI Dashboard](Dashboard.png.png)

### Excel Executive Summary
![Excel Executive Summary](excel_exec_summary.png.png)

### Sales & Returns Pivot Tables
![Sales and Returns Pivots](excel_sales_returns_pivots_v2.png.png)

### Operations & Supply Pivot Tables
![Operations and Supply Pivots](excel_operations_supply_pivots.png.png)



## Usage & Rights
© 2026 Kartik Rautela. All rights reserved. Shared for portfolio review and reference only; please do not copy, redistribute, or reuse without permission.

