# ACCT3112 Final Project: Director Tenure and Board Turnover with Next-Year Accruals and Stock Returns

## Research Question
This project examines whether average director tenure (`avg_tenure`) and annual board turnover (`turnover`) are associated with next-year accruals (`next_acc`) and next-year stock returns (`next_ret_w`).

## Data Source
Built from three WRDS datasets covering U.S. publicly listed firms from 2007 to 2024 (26,982 firm-years across 2,674 firms):
- **ISS Directors** (board composition, tenure, and turnover)
- **Compustat North America** (financial statements, accruals, and firm controls)
- **CRSP Monthly Stock File** (12-month compounded stock returns)
*(Raw datasets are not included in this repository.)*

## Methods
- Linked ISS to Compustat via `cusip6` and year (removing 59 duplicate `cusip6`–`gvkey` firm-years) and matched to CRSP `PERMNO` (historical CUSIP first, with header CUSIP fallback for 70 firm-years).
- Winsorized continuous outcomes and controls at the 1st and 99th percentiles, resulting in **20,936** firm-years for the accruals sample and **20,711** for the return sample (**20,544** overlapping).
- Estimated OLS regressions with six firm-level controls and year fixed effects, plus a robustness check excluding the 70 header-CUSIP fallback observations (N = 20,641).

## Main Findings
- `avg_tenure` is positively associated with `next_acc` (beta = 0.0013, p < 0.01; supported at the 5% level).
- `avg_tenure` on `next_ret_w` is positive (0.0011, p = 0.083) but only significant at the 10% level (not supported at the 5% level).
- `turnover` is not significantly associated with `next_acc` (-0.0003) or `next_ret_w` (-0.0017).
- Results show associations rather than causation.
