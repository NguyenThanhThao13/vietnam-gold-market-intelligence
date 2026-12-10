# Data Requirements

| Field | Meaning | Unit | Monthly (average) | Candidate source | History available? | License/access |
|---|---|---|---|---|---|---|
| date | Trading/posting date of the price | YYYY-MM-DD | Daily | All sources | ? | ? |
| sjc_buy_price | Price at which SJC buys gold back from customers | vnd/luong | Daily (time of price: ?) | sjc.com.vn | From 2009-07-22 | robots allows; terms ?|
| sjc_sell_price | Price at which SJC sells gold to customers | vnd/luong | Daily (time of price: ?) | sjc.com.vn | From 2009-07-22 | robots allows; terms ? |
| world_gold_price | International gold spot price | usd/oz | Decision 2026-12-10: monthly frequency for MVP; daily as extension (world daily source needs license). | LBMA; World Bank Pink Sheet (monthly only) | ? | ? |
| usd_vnd_rate | Exchange rate: VND per 1 USD | vnd/usd | Daily (time of price: ?) | SBV (sbv.gov.vn); commercial banks | ? | ? |
## Notes
- SJC history available from 2009-07-22 (checked 2026-12-09).
- Saturday: prices may be updated. Sunday: no update, page repeats last price.
- The "+/-" column is the change vs the last update, not vs the previous day → compute changes ourselves.
- Open question: several "Ho Chi Minh" rows per day (2009) — intraday updates or different products?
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
| datasets/gold-prices (GitHub / datahub.io) | Public Domain (PDDL) | Yes (World Bank Pink Sheet from 1960) | 1960 → 2026-11 | Monthly (average; "YYYY-MM-01" is a month label) | 2 months checked, consistent with monthly averages | **use** – aligned with the requirements of the current project |

Note: a GitHub world gold price dataset was found → evaluate in task 2.2 (world price).