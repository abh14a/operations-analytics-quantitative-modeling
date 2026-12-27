# Operations Analytics & Quantitative Modeling Portfolio

[![Excel](https://img.shields.io/badge/Excel-8%20Tabs%20%7C%201%2C080%20Formulas-1D6F42?logo=microsoftexcel&logoColor=white)]()
[![Optimization](https://img.shields.io/badge/Solver-Simplex%20LP%20%2B%20SciPy%20HiGHS-1B365D)]()
[![Regression](https://img.shields.io/badge/OLS-n%20%3D%20199%20%7C%20R%C2%B2%20%3D%2033.9%25-2B7A9E)]()
[![Status](https://img.shields.io/badge/Cached%20Values-100%25%20%7C%200%20Errors-0D9488)]()

A structured, portfolio-grade **Operations Research & Quantitative Modeling** Excel workbook covering five applied business-analytics cases: **descriptive statistics**, **multiple linear regression (OLS)**, **linear programming profit maximization (Simplex LP)**, **Critical Path Method (CPM)**, **time-series forecasting** (moving average & exponential smoothing), and **network optimization** (shortest path & minimum spanning tree).

All **1,080 formulas** are live, error-free, and pre-cached with verified values cross-checked in Python (`pandas`, `statsmodels`, and `scipy.optimize.linprog` / HiGHS).

---

## Executive KPI Snapshot

| Case | Method / Technique | Key Output / Headline Result |
| :--- | :--- | :--- |
| **Case 1** | Descriptive & OLS Regression (`n = 199`) | **R² = 33.9%**, Adj. R² = **31.9%**, F = **16.43** (*p* < 0.001); bathrooms strongest driver (+$259,740, *p* < 0.001) |
| **Case 2** | Linear Programming (Simplex LP) | Optimal mix: **40 Sofas, 0 Tables, 0 Chairs** → **AED 16,000/wk** profit; Labor binding (SP: **AED 66.67/hr**) |
| **Case 3** | Critical Path Method (CPM) | Problem 1: **27 months** (`B→D→H→K→N`) · Problem 2: **100 hours** (`A→C→E→F→G→H`) |
| **Case 4 (P1)** | Moving Average (`3-MA` vs. `5-MA`) | **3-MA wins** (MAD **1.889** full / **2.143** matched vs. **2.429**); Jan forecast: **13.33** motorcycles |
| **Case 4 (P2)** | Exponential Smoothing (`α = 0.30` vs. `0.50`) | **α = 0.50 wins** (MAD **129.25** std `n=9` / **116.32** incl. `n=10`); Aug forecast: **977.86** units |
| **Case 5** | Shortest Path & Minimum Spanning Tree | Jackson routes: avg **355.0 mi**, max **539 mi** (Tallahassee) · MST: **2,700 yards** (7 edges / 8 nodes) |

---

## Case Highlights & Visual Diagnostics

### Case 1 — Housing Market Descriptive & OLS Regression (`n = 199`)

![Housing Price Distribution and OLS Actual vs. Predicted](assets/opmt_case1_ols_diagnostics.png)

* **Right-skewed pricing:** Mean price (**$578,539**) exceeds median (**$488,000**) by **$90,539** (range: $153,000–$3,345,000; SD: $395,158; 30 waterfront homes = 15.1%).
* **Complete-sample OLS estimation:** Estimated on all **199 complete observations** (reconciled side-by-side in the workbook against an `n = 198` baseline), explaining **33.9%** of price variance (*F* = 16.43, *p* = 3.00×10⁻¹⁵).
* **Significant predictors:** `bathrooms` (+$259,740 per extra bathroom, *t* = 6.25, *p* < 0.001; bivariate *r* = 0.545) and `floors` (−$116,031 holding other variables fixed, *t* = −2.56, *p* = 0.011).

---

### Case 2 — RAK Furniture Linear Programming (`Simplex LP`)

![RAK Furniture LP Utilization and Profit per Labor Hour](assets/opmt_case2_lp_optimization.png)

* **Optimal production plan:** **40 Sofas/week** (0 Tables, 0 Chairs), generating **AED 16,000/week** in contribution profit.
* **Bottleneck economics:** Labor (**240/240 hr**, 0 slack) is the sole binding constraint, with a shadow price of **AED 66.67/hr**—matching Sofa's return per labor hour (`AED 400 ÷ 6 hr`), which beats Chairs (`AED 38.00/hr`) and Tables (`AED 30.56/hr`).
* **Unused slack capacity:** Wood (**1,970 board ft** unused; 12.4% used), Upholstery (**520 yd** unused; 48.0% used), and Warehouse (**610 units** unused; 6.2% used). Independently cross-checked with Python `scipy.optimize.linprog` (`HiGHS`).

---

### Case 4 — Time-Series Forecasting (`Moving Average` & `Exponential Smoothing`)

![Moving Average and Exponential Smoothing Forecasts](assets/opmt_case4_forecasting.png)

* **Problem 1 (`Moving Average`):** `3-MA` outperforms `5-MA` across both the full available windows (**MAD = 1.889** vs. 2.429) and an apples-to-apples matched Jun–Dec window (**MAD = 2.143** vs. 2.429), tracking the late-year sales uptrend more closely.
* **Problem 2 (`Exponential Smoothing`):** Both `α₁ = 0.30` and `α₂ = 0.50` are editable blue input cells. `α = 0.50` wins under both the standard evaluation excluding the initialized first period (`n = 9`: **129.247** vs. 142.540) and the inclusive convention (`n = 10`: **116.322** vs. 128.286).

---

### Cases 3 & 5 — Project Scheduling (`CPM`) & Network Optimization

![CPM Critical Paths and Shortest Path Distances](assets/opmt_cases3_5_networks.png)

* **Case 3 (CPM):** Automated `MAX()` slack calculations flag **Path 4 (`B → D → H → K → N`, 27 months)** in Problem 1 and **Path 4 (`A → C → E → F → G → H`, 100 hours)** in Problem 2 as zero-slack critical paths.
* **Case 5 (Shortest Path & MST):** From origin Jackson (Node 1), optimal routes span **180 mi** (Baton Rouge) to **539 mi** (Tallahassee), averaging **355.0 mi**. The 8-node communication network's **Minimum Spanning Tree** uses 7 edges totaling **27 units × 100 = 2,700 yards**.

---

## Repository Structure

```text
operations-analytics-quantitative-modeling/
├── README.md
├── Operations_Analytics_Portfolio_Model.xlsx     # 8 tabs | 1,080 live formulas (cached) | 8 Excel charts
└── assets/
    ├── opmt_case1_ols_diagnostics.png            # Price distribution + OLS actual vs. predicted
    ├── opmt_case2_lp_optimization.png            # LP resource utilization + profit per labor hour
    ├── opmt_case4_forecasting.png                # 3-MA/5-MA & Exponential Smoothing comparisons
    └── opmt_cases3_5_networks.png                # CPM critical paths + Shortest Path & MST summary
```

## Workbook Architecture (`Operations_Analytics_Portfolio_Model.xlsx`)

| Tab | Purpose | Formulas | Charts |
| :--- | :--- | :---: | :---: |
| **`Overview`** | Live-linked KPI strip, navigation hyperlinks, & methodology notes | 6 | 0 |
| **`Case1_Housing_Data`** | 199 property records, summary stats, correlations & price buckets | 78 | 1 |
| **`Case1_OLS_Regression`** | Full `n = 199` OLS model, ANOVA, live *t*/*p*/CI, residuals & baseline check | 864 | 1 |
| **`Case2_RAK_Furniture_LP`** | Simplex LP model, profit/labor-hr, slack, shadow prices & Solver summary | 21 | 1 |
| **`Case3_CPM_Networks`** | Two CPM network path tables with automated slack & critical-path flags | 18 | 2 |
| **`Case4_Forecast_MA`** | 3-MA vs. 5-MA forecasts, full & matched MADs, & recommendation | 38 | 1 |
| **`Case4_Forecast_ES`** | Dynamic α₁/α₂ smoothing model with dual MAD reporting (`n = 9` & `n = 10`) | 45 | 1 |
| **`Case5_Network_Models`** | Shortest Path table (9 cities) & 8-node MST table with dynamic totals | 10 | 1 |

*Color convention: Blue font on cream cells = editable inputs/parameters · Black font = live Excel formulas · Green/Amber badges = optimal/binding status.*

---

## Author

**Abdulla Alshehhi** — Business Analytics (BSBA)  
GitHub: [@abh14a](https://github.com/abh14a)
