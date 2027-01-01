# Vietnam Gold Market Intelligence

This project measures and analyses the monthly premium of SJC gold bars over the world gold price from 10/2009 to 08/2026. SJC follows the world gold price only partially (about 0.66% for every 1%), mostly within the same month. Forecasting next month's premium proved difficult: a simple regression was not clearly more accurate than a naive baseline. A Power BI dashboard lets bank analysts and gold buyers compare the premium year by year alongside major Vietnamese gold policies.

## Dashboard

![Power BI dashboard](dashboard/dashboard.png)

Built in Power BI. The template (`dashboard/gold_premium_dashboard.pbit`) contains the layout, data model and DAX measures but no data; see *How to run*.

## Key findings

**RQ1 – Does SJC follow the world gold price?**
- Yes, but not fully. Monthly changes are strongly correlated (r = 0.71), but SJC moves only about 0.66% for every 1% change in the world price (β = 0.66), so it under-reacts.

**RQ2 – How has the premium changed, and does it line up with policy milestones?**
- The premium peaked in 10/2022.
- Two large SJC price moves (2024-06 and 2025-04) coincide with policy milestones, but this does not prove that policy alone caused them, because external factors were not controlled for.

**RQ3 – Does SJC react with a delay?**
- SJC reacts mainly within the same month (r = 0.71 at lag 0); the correlation fades quickly at longer lags (0.41, 0.11, 0.06).

**RQ4 – Can next month's premium be forecast?**
- On the last 24 months (2024-09 to 2026-08), a naive forecast ("next month = this month") has a mean absolute error of 2.79 percentage points; a regression on last month's premium and world price change reaches 2.71. The difference is too small to say the regression is better: the premium is hard to forecast beyond its own persistence.

**RQ5 – How long did the effect of Decree 24 last?**
- The 24-month rolling correlation fell from ~0.9 to ~0.5 after Decree 24, but rose again in 2019–2021 under the same policy and hit its low (~0.28) in mid-2024; policy is not the only driver. The recovery after Decree 232 is preliminary (fewer than 24 months of data).
**Overall:** SJC follows the world gold price, but only partially, and the reaction happens mostly within one month.

## Problem

Why does the price of gold in Vietnam differ from the global gold price?

To make this question concrete, this project uses **SJC gold bars** as the benchmark for the Vietnamese market and compares them with the international gold price after converting both to the same currency and unit. The goal is to measure this gap (the *domestic gold premium*) and see how it has changed over time — including its widest and narrowest periods.

## Research questions

- **RQ1 — Price transmission:** How does the domestic gold price respond to increases or decreases in the international gold price? Do the two markets move together, and in which periods?
- **RQ2 — Domestic gold premium:** How large is the price gap once both prices are in the same currency and unit of weight? How does it evolve over time?
- **RQ3 — Time lag:** Is there evidence of a delayed response between the two markets?
  *Note: with monthly data this can only be answered partially — short lags of a few days are hidden by monthly averages.*
- **RQ4 — Forecasting:** Can a simple regression on last month's premium and world price change forecast next month's premium better than a naive baseline?
- **RQ5 — Policy persistence:** How did the co-movement between SJC and world prices change over time, and how long did the effect of Decree 24 last?
  *Note: the original idea of a 7-day forecast was dropped because the free, licence-compatible international gold series is monthly.*

## Data

| Variable | Source | Frequency | Licence / access |
|---|---|---|---|
| International gold price (USD/troy oz) | World Bank Commodity Price Data (Pink Sheet), via [datasets/gold-prices](https://github.com/datasets/gold-prices) | Monthly average | Public Domain (PDDL) |
| SJC gold bar price, buy & sell (VND/tael) | webgia.com (republishes SJC prices), spot-checked against sjc.com.vn | Daily → aggregated to monthly average | No terms found yet; robots.txt allows crawling |
| USD/VND exchange rate | IMF Exchange Rates (ER), Viet Nam, period average | Monthly average | Public (Unrestricted) |

**What is in this repository:** processed monthly files for the world gold price (`data/processed/world_gold_monthly.csv`) and the exchange rate (`data/processed/exchange_rate_monthly.csv`), both from public sources.

**What is not:** raw files and any file with SJC prices (`sjc_monthly.csv`, `gold_premium_monthly.csv`), because the terms of use of the SJC price source are unclear. These files can be rebuilt locally (see *How to run*).

Full source evaluation: [`docs/data_requirements.md`](docs/data_requirements.md). Download steps and processing details: [`data/README.md`](data/README.md).

## Method

- **Sample:** 2009-10 → 2026-08 ( 203 months; the period covered by all three sources).
- **SJC price:** midpoint = (buy + sell) / 2, averaged per month. Buy and sell prices are used as robustness checks.
- **World price in VND per tael:**

  `world_price_vnd = gold_usd_per_oz × usd_vnd × (37.5 / 31.1034768)`

  (1 tael = 37.5 g, 1 troy ounce = 31.1034768 g)
- **Premium:**

  `premium_vnd = sjc_mid_price − world_price_vnd`

  `premium_pct = premium_vnd / world_price_vnd × 100`
- **Descriptive statistics (notebook 04):** premium by two-year period (mean, median, quartiles), boxplots, policy milestones marked by announcement date.
- **SQL layer (notebook 05):** SQLite tables queried with GROUP BY, JOIN and the window function LAG to compute monthly % changes.
- **Co-movement (notebook 05):** correlation of monthly % changes (not price levels), split before/after Decree 24; lag correlation for 0–3 months; simple linear regression (OLS) of SJC % change on world % change.
- **Forecasting (notebook 06):** target `premium_pct`; chronological split (train 2009-12 to 2024-08, test the last 24 months); naive baseline vs. OLS regression on last month's premium and world price change; evaluated by mean absolute error (MAE).
- **Dashboard (Power BI):** KPI cards written as DAX measures, year slicer, policy table linked to the main table.

## Repository structure

| Path | Content |
|---|---|
| `notebooks/01_gold_price_exploration.ipynb` | Clean IMF exchange rate and World Bank gold price; aggregate SJC daily prices to monthly |
| `notebooks/02_sjc_collection.ipynb` | Collect SJC daily prices (web) |
| `notebooks/03_premium.ipynb` | Merge sources, convert units, compute the premium |
| `notebooks/04_eda.ipynb` | Descriptive statistics and policy milestones |
| `notebooks/05_sql.ipynb` | SQL analysis, correlation, lag, regression, key findings |
| `notebooks/06_forecast.ipynb` | Naive and regression forecasts |
| `dashboard/` | Power BI template and screenshot |
| `data/` | Processed public data; data documentation |
| `docs/` | Data source evaluation |

## How to run

1. Create a virtual environment and install the packages:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Download the two public raw files into `data/raw/` as described in [`data/README.md`](data/README.md).
3. Run `02_sjc_collection.ipynb` to collect SJC daily prices (slow; sends many requests to the source site).
4. Run `01` → `03` → `04` → `05` → `06` in this order.
5. Open `dashboard/gold_premium_dashboard.pbit` in Power BI Desktop. If it cannot find the data, go to **Transform data → Data source settings** and point it to your local `data/processed/gold_premium_monthly.csv`.

## Limitations

- **Monthly averages** hide short-term reactions (days), so lags can only be studied partially.
- **Methodology change:** the World Bank gold series changed definition in June 2025 (from the London afternoon fixing to a spot average of daily rates); a jump around that month may be a measurement artefact.
- **Purity difference:** SJC bars are 99.99% gold, the benchmark refers to 99.5% fine gold — estimated effect of at most ≈ 0.5 percentage points on the premium.
- **Secondary source for SJC:** prices are collected from a site that republishes SJC data; it matched SJC's own lookup on the dates checked, but not every date can be verified.
- **Approximation:** the average of a product is not exactly the product of averages (monthly gold price × monthly exchange rate), which introduces a small error.
- **Exchange-rate source:** the IMF USD/VND rate differs from Vietnamese bank rates (−1.6% to +4.6% vs. Vietcombank on the dates checked). In recent months it is lower, so the premium may be overstated (a press report on 26/08/2026 puts the gap at ~0.4% using the Vietcombank rate vs. ~6% in this project).
- **Short post-policy window:** only about 10 months of data exist after Decree 232 took effect (10/2025), too few for firm conclusions about its effect on gold prices and the premium.
- **Timing is not causation:** some premium changes coincide with policy milestones, but this does not show that the policies were the main cause.
- **Small forecast test set:** the test set covers only 24 months (2024-09 to 2026-08) and the model is trained only up to 08/2024, so the MAE comparison is not conclusive.

## Disclaimer

This is a research and learning project. It is **not investment advice**.
