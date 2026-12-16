# Data

## 1. USD/VND exchange rate (IMF)
- **Source & link:**
    https://data.imf.org/en/datasets/IMF.STA:ER
- **How to download:** 
     - Download dataset from IMF named Exchange Rates (ER)
     - Filter :
      - Country (Viet Nam)
      - Indicator(Domestic currency per US Dollar)
      - Type of Transformation (Period average)
      - Frequency(monthly)
      - Time Period (1/1/2001-31/8/2026)
     - File format: CSV
     - Downloaded on 2026-12-10
- **File name in data/raw/ and download date:**         
     - dataset_2026-12-10T16_55_59.761860632Z_DEFAULT_INTEGRATION_IMF.STA_ER_4.0.1.csv
- **Structure (raw file):**
  - Wide format: Timeseries per row  ( 7701 rows × 472 columns).
  - Key columns: `SERIES_CODE`, Time columns named like 2001-M01 (YYYY-Mmm), plus annual (2001) and quarterly (2001-Q1) columns, `COUNTRY`, `FREQUENCY`, `TYPE_OF_TRANSFORMATION`, `INDICATOR`.
  - The row for Viet Nam is identified by `SERIES_CODE = VNM.XDC_USD.PA_RT.M`.
  - Watch out: the file contains **all countries**, not only the one selected on the website.
  - Watch out: the value for **2025-08 is missing** at the source (IMF).
  - annual, quarterly and monthly columns are mixed.
- **Processing (in notebook 01):**
  - Keep only `SERIES_CODE = VNM.XDC_USD.PA_RT.M`.
  - Keep only monthly columns
  - Transpose from wide format to long format
  - Rename the long column: usd_vnd
  - usd_vnd: Vietnamese dong per US dollar
  - Convert `YYYY-Mmm` from text to datetime.
  - Keep months from 2009-09 to 2026-08 (inclusive). Result: 204 months.
  - 2025-08 is kept as an empty value (NaN) in this file. It is filled by linear interpolation in notebook 03 (25,177.945 VND/USD), because no alternative source with the same definition was found.
  - Output: `data/processed/exchange_rate_monthly.csv`
- **Licence:**
Public (Unrestricted)
## 2. International gold price (World Bank via datasets/gold-prices)
- **Source & link:**
    https://github.com/datasets/gold-prices
    Data from World Bank Commodity Price Data (Pink Sheet).
- **How to download:** 
     - Download data from github named gold-prices
     - Open folder named data, file(monthly.csv)
     - File format: CSV
     - Downloaded on 2026-12-10
- **File name in data/raw/ and download date:**         
     - monthly.csv
- **Structure (raw file):**
  - Long format: monthly average price per row  ( 2327 rows × 2 columns).
  - Key columns: `Date`, `Price` .
  - Watch out: the file contains **the full history from 1833**, not only the period used in this project.
  - `Date` has no day, year-month only (e.g. `2009-10`).
  - World gold price definition (World Bank Pink Sheet): "spot average of daily rates" from June 2025; before: "(UK), 99.5% fine, London afternoon fixing, average of daily rates". → Methodology change in June 2025.
  - Price: world_price_usd_per_oz
  - Price (1833–1959): annual values repeated for each month (source: Timothy Green's Historical Gold Price Table).
- **Processing (in notebook 01):**
  - Convert `Date` from text to datetime.
  - Keep months from 2009-9 to 2026-08 (inclusive). Result: 204 months.
  - Output: `data/processed/world_gold_monthly.csv`
- **Licence:**
Public Domain (PDDL)

## 3. SJC gold price (webgia.com)
- **Source & link:**
    https://webgia.com/gia-vang/sjc/
    Republishes the official prices of Saigon Jewelry Company (SJC). Spot-checked against sjc.com.vn on 3 dates: values matched.
- **How to download:**
     - Python script in notebook 02 (`requests` + `pd.read_html`), one page per day.
     - URL pattern: `https://webgia.com/gia-vang/sjc/DD-MM-YYYY.html`
     - 2-second pause between requests.
     - File format: CSV
     - Downloaded on 2026-12-14
- **File name in data/raw/ and download date:**
     - `sjc_daily_YYYY.csv`: 18 files, one per year (2009–2026).
- **Structure (raw file):**
  - One row per calendar day (365 or 366 rows per file).
  - Key columns: `date`, `buy`, `sell`, `mid`.
  - Unit: million VND per tael (lượng).
  - Watch out: days without a price (Sundays, public holidays, Tết) are kept as empty values (NaN).
  - Watch out: past dates on webgia show only one table (SJC, million VND/tael). The detailed table by region (VND/chỉ) appears only for the current day, so it is not used.
- **Processing (in notebooks 02 and 01):**
  - When SJC updated the price several times in one day, `buy` and `sell` are the average of all updates that day.
  - `mid` = (`buy` + `sell`) / 2.
  - Combine the 18 yearly files, then take the monthly average of `buy`, `sell` and `mid`.
  - `n_days` = number of days with a price in the month.
  - Keep only months with `n_days` ≥ 15. Reason: Tết 2013 (February) still had 17 days with a price, so 15 keeps normal Tết months with a small safety margin, but removes months with only part of the data.
  - Months removed: 2009-07 (4 days), 2009-08 (0 days: no data on webgia), 2009-09 (9 days).
  - Keep months from 2009-10 to 2026-08 (inclusive). Result: 203 months.
  - Output: `data/processed/sjc_monthly.csv`
- **Licence:**
No terms of use found on webgia.com; robots.txt allows all crawlers. Data used for non-commercial research only.

