# Vietnam Gold Market Intelligence

> **Status:** work in progress — data collection stage (December 2026)

## Problem

Why does the price of gold in Vietnam differ from the global gold price?

To make this question concrete, this project uses **SJC gold bars** as the benchmark for the Vietnamese market and compares them with the international gold price after converting both to the same currency and unit. The goal is to measure this gap (the *domestic gold premium*), see how it has changed over time — including its widest and narrowest periods — and examine which factors, such as the USD/VND exchange rate, are related to it.

## Research questions

- **RQ1 — Price transmission:** How does the domestic gold price respond to increases or decreases in the international gold price? Do the two markets move together, and in which periods?
- **RQ2 — Domestic gold premium:** How large is the price gap once both prices are in the same currency and unit of weight? How does it evolve over time?
- **RQ3 — Time lag:** Is there evidence of a delayed response between the two markets?
  *Note: with monthly data this can only be answered partially — short lags of a few days are hidden by monthly averages.*
- **RQ4 — Predictive modelling:** Can macroeconomic data and/or historical patterns forecast next month's premium better than a naive baseline?
  *Note: the original idea of a 7-day forecast was dropped because the free, licence-compatible international gold series is monthly.*

## Data

| Variable | Source | Frequency | Licence / access |
|---|---|---|---|
| International gold price (USD/troy oz) | World Bank Commodity Price Data (Pink Sheet), via [datasets/gold-prices](https://github.com/datasets/gold-prices) | Monthly average | Public Domain (PDDL) |
| SJC gold bar price, buy & sell (VND/tael) | webgia.com (republishes SJC prices), spot-checked against sjc.com.vn | Daily → aggregated to monthly average | No terms found yet; robots.txt allows crawling |
| USD/VND exchange rate | IMF Exchange Rates (ER), Viet Nam, period average | Monthly average | Public (Unrestricted) |

Raw data is stored locally and **not redistributed** in this repository. Full source evaluation: [`docs/data_requirements.md`](docs/data_requirements.md).

## Method (planned)

- **Sample:** 2009-08 → 2026-08 (≈ 205 months; the period covered by all three sources).
- **SJC price:** midpoint = (buy + sell) / 2, averaged per month. Buy and sell prices are used as robustness checks.
- **World price in VND per tael:**

  `world_price_vnd = gold_usd_per_oz × usd_vnd × (37.5 / 31.1034768)`

  (1 tael = 37.5 g, 1 troy ounce = 31.1034768 g)
- **Premium:**

  `premium_vnd = sjc_mid_price − world_price_vnd`

  `premium_pct = premium_vnd / world_price_vnd × 100`
- **Forecasting (later):** chronological train/test split, naive baseline first.

## Progress

- [x] Development environment (Python, virtual environment, Jupyter)
- [x] Research questions and data requirements
- [x] Evaluated candidate datasets and chose sources for all three variables
- [x] Chose monthly frequency for the MVP
- [x] Loaded and plotted the IMF USD/VND series
- [ ] Collect SJC daily prices and aggregate to monthly
- [ ] Clean data and compute the premium
- [ ] Exploratory data analysis
- [ ] Forecasting with a naive baseline and one simple model
- [ ] Final write-up of findings

## Limitations (known so far)

- **Monthly averages** hide short-term reactions (days), so lags can only be studied partially.
- **Methodology change:** the World Bank gold series changed definition in June 2025 (from the London afternoon fixing to a spot average of daily rates); a jump around that month may be a measurement artefact.
- **Purity difference:** SJC bars are 99.99% gold, the benchmark refers to 99.5% fine gold — estimated effect of at most ≈ 0.5 percentage points on the premium.
- **Secondary source for SJC:** prices are collected from a site that republishes SJC data; it matched SJC's own lookup on the dates checked, but not every date can be verified.
- **Approximation:** the average of a product is not exactly the product of averages (monthly gold price × monthly exchange rate), which introduces a small error.

## Disclaimer

This is a research and learning project. It is **not investment advice**.
