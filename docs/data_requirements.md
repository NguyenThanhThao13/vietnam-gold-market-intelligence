# Data Requirements

| Field | Meaning | Unit | Frequency | Candidate source | History available? | License/access |
|---|---|---|---|---|---|---|
| date | Trading/posting date of the price | YYYY-MM-DD | Daily | All sources | ? | ? |
| sjc_buy_price | Price at which SJC buys gold back from customers | vnd/luong | Daily (time of price: ?) | sjc.com.vn | ? | ?|
| sjc_sell_price | Price at which SJC sells gold to customers | vnd/luong | Daily (time of price: ?) | sjc.com.vn | ?  | ? |
| world_gold_price | International gold spot price | usd/oz | Daily (time of price: ?) | LBMA; World Bank Pink Sheet (monthly only) | ? | ? |
| usd_vnd_rate | Exchange rate: VND per 1 USD | vnd/usd | Daily (time of price: ?) | SBV (sbv.gov.vn); commercial banks | ? | ? |
## Notes
- SJC history available from 2009-07-22 (checked 2026-12-09).
- Saturday: prices may be updated. Sunday: no update, page repeats last price.
- The "+/-" column is the change vs the last update, not vs the previous day → compute changes ourselves.
- Open question: several "Ho Chi Minh" rows per day (2009) — intraday updates or different products?