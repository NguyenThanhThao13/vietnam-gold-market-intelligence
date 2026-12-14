# Data Requirements

Decision (2026-12-10): **monthly frequency (monthly averages) for the MVP**; daily data kept as a possible extension (a free daily world gold source needs a licence).

| Field | Meaning | Unit | Frequency (MVP) | Candidate source | History available? | License/access |
|---|---|---|---|---|---|---|
| date | Month of the observation (label `YYYY-MM-01` = whole month) | YYYY-MM | Monthly | All sources | — | — |
| sjc_buy_price | Price at which SJC buys gold back from customers | VND/luong (site shows thousand VND) | Monthly average of one daily price (rule: last update of the day) | webgia.com (primary for collection), sjc.com.vn (spot-checks) | From 2009-07-22 | robots allows; terms ? |
| sjc_sell_price | Price at which SJC sells gold to customers | VND/luong (site shows thousand VND) | Same as above | Same as above | From 2009-07-22 | robots allows; terms ? |
| sjc_mid_price | Midpoint = (buy + sell) / 2 → main price; buy/sell used for robustness checks | VND/luong | Monthly | Derived | From 2009-07-22 | — |
| world_gold_price | International gold price, World Bank Pink Sheet monthly average | USD/troy oz | Monthly (average) | datasets/gold-prices (World Bank Pink Sheet) | 1960 → 2026-11 | Public Domain (PDDL) |
| usd_vnd_rate | Exchange rate: VND per 1 USD, period average (midpoint of banks' buying/selling rates) | VND/USD | Monthly (period average) | IMF Exchange Rates (ER) | 1983-01 → 2026-08 | IMF terms ? |

**Common sample: 2009-10 → 2026-08 ( 203 months).** July 2009 is dropped because SJC data starts on 2009-07-22 (not a full-month average); the exchange rate ends in 2026-08 (publication lag).

## Notes
- SJC history available from 2009-07-22 (checked 2026-12-09).
- Saturday: prices may be updated. Sunday: no update, page repeats last price.
- The "+/-" column is the change vs the last update, not vs the previous day → compute changes ourselves.
- Open question: several "Ho Chi Minh" rows per day (2009) — intraday updates or different products?
- World gold price definition (World Bank Pink Sheet): "spot average of daily rates" from June 2025; before: "(UK), 99.5% fine, London afternoon fixing, average of daily rates".
  → Methodology change in June 2025: check for a jump around 2025-06 during EDA.
- Purity: SJC 99.99% vs benchmark 99.5% → max effect ≈ 0.5 pp on premium (limitation).
- IMF note for Vietnam: "Data refer to the midpoint of the average buying and selling rates quoted by the commercial banks authorized to deal in the organized foreign exchange market." Standard source: State Bank of Vietnam, General Statistics Office.
- Approximation: average of a product ≠ product of averages (world price in VND uses monthly averages) → small error, limitation.
- Raw data is stored locally in `data/raw/` and is not pushed to GitHub.
- IMF Exchange Rates (ER) downloaded range 2001-01 → 2026-08.
- Months with fewer than 15 SJC price days are excluded (2009-09 has 9)

## Candidate datasets (evaluated 2026-12-10)

| Name / link | License | Source stated? | Date range | Frequency | Validation | Verdict |
|---|---|---|---|---|---|---|
| webgia.com SJC daily pages | No terms found yet; robots.txt allows all | Yes ("data from SJC") | 2009-07-22 → today | Daily (intraday updates) | Matches SJC on 3 dates | **use** – primary for collection |
| sjc.com.vn price lookup | Terms not checked; robots allows crawling; ai-input/ai-train = no | Primary source | 2009-07-22 → today | Daily (intraday updates) | — (primary) | **use** – fill gaps, spot-checks |
| Kaggle: Vietnamese gold price (COVID study) | Unknown | Academic study | 2017–2021 | Monthly | Not done | **reject** – monthly, short range, unknown license |
| goldindex (data analysis project) | Not checked | ? | ? | ? | Not done | **backup** – cross-check only, after license check |
| Other GitHub/Kaggle VN gold datasets | Mostly none | No | — | — | — | **reject** – low reliability, not maintained |
| FRED gold series (Export/Import Price Index, CBOE Gold Volatility Index) | Public (some series copyrighted) | Yes (BLS, CBOE) | 1984/1992 → 2026 | Monthly / Daily | — | **reject** – price indexes (Dec 2024 = 100), not USD/oz; volatility index is not a price (possible feature later) |
| LBMA Gold Price (AM/PM, USD) | Usage licence required from IBA | Yes (official benchmark) | Long history | Daily | — | **restricted** – view only; no download/republish without licence |
| datasets/gold-prices (GitHub / datahub.io) | Public Domain (PDDL) | Yes (World Bank Pink Sheet from 1960) | 1960 → 2026-11 | Monthly (average; "YYYY-MM-01" is a month label) | Matches Pink Sheet for 2025-11, 2025-12, 2026-01 | **use** – aligned with the requirements of the current project |
| FRED: Exchange Rate to USD for Vietnam | Public | Yes (Penn World Table) | 1970 → 2023 | Annual | — | **reject** – annual only |
| HDBank exchange rate tool | Terms ? | Bank's own rates | Has history | Daily | — | **backup** – check terms before use |
| IMF Exchange Rates (ER), Viet Nam, period average | IMF terms ? | Yes (SBV, GSO; midpoint of banks' rates) | 1983-01 → 2026-08 | Monthly | Recent values ≈ 25,000–27,000 VND/USD (sanity check) | **use** – official, monthly average, same midpoint logic as SJC |
