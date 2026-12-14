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
  - Watch out: the file contains **all Countries**, not only the one selected on the website.
  - annual, quarterly and monthly columns are mixed.
- **Processing (in notebook 01):**
  - Keep only `SERIES_CODE = VNM.XDC_USD.PA_RT.M`.
  - Keep only monthly columns
  - Transpose from wide format to long format
  - Rename the long column: usd_vnd
  - usd_vnd: Vietnamese dong per US dollar
  - Convert `YYYY-Mmm` from text to datetime.
  - Keep months from 2009-10 to 2026-08 (inclusive). Result: 203 months.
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
  - Keep months from 2009-10 to 2026-08 (inclusive). Result: 203 months.
- **Licence:**
Public Domain (PDDL)

## 3. SJC gold price
To be added after data collection.

