# Housing Data Analysis

Power BI analysis of 100,000 Danish housing market transactions, covering market overview, sales performance, and house-type trends alongside macroeconomic indicators (nominal interest rates, inflation, and mortgage credit bond yields).

## Repository Structure

- `Datasource/`
  - `Housing Data.csv` — 100,000 property sale records (`UTF-8`, ~13.8 MiB).
  - `housing_data_column_definitions.xlsx` — Field dictionary for all 19 dataset columns.
  - `dax_formulae_housing_data.xlsx` — DAX measures and calculated column definitions used in the report.
- `PowerBI Dashboard/`
  - `Dashboard.pbix` — 3-page Power BI report with embedded data model:
    - **House Market Overview** (6 visuals)
    - **Sales Performance** (6 visuals)
    - **House Type Analysis** (8 visuals)
- `assets/`
  - `house_market_overview.png`, `sales_performance.jpg`, `house_type_analysis.png` — Rendered Power BI dashboard views.
  - `1.png`, `2.png`, `3.png` — Visual assets embedded in the Power BI report.

## Dashboard View

### 1. House Market Overview
![House Market Overview](assets/house_market_overview.png)

### 2. Sales Performance
![Sales Performance](assets/sales_performance.jpg)

### 3. House Type Analysis
![House Type Analysis](assets/house_type_analysis.png)

## Dataset Fields

Key columns in `Datasource/Housing Data.csv`:
- **Transaction & Property**: `date`, `quarter`, `house_id`, `house_type`, `sales_type`, `year_build`, `no_rooms`, `sqm`
- **Pricing**: `purchase_price`, `%_change_between_offer_and_purchase`, `sqm_price`
- **Location**: `address`, `zip_code`, `city`, `area`, `region`
- **Macroeconomic Indicators**: `nom_interest_rate%`, `dk_ann_infl_rate%`, `yield_on_mortgage_credit_bonds%`

## Key DAX Calculations

Defined in `Datasource/dax_formulae_housing_data.xlsx`:
- `Age` — Property age at sale year (`YEAR(date) - year_build`)
- `Offer Price` — Derived listing/offer price from `purchase_price` and `%_change_between_offer_and_purchase`
- `Average Price SQM` & `Offer to SQM Ration`
- `Last 12 Month Sales`, `TotalYTD Sales`, `Sales by Region`
- `Median Sales Price Change` & `YOY_Sales_Growth`
- `Units sold in latest Year & Quarter`

## Usage

Open `PowerBI Dashboard/Dashboard.pbix` in Power BI Desktop to explore the interactive pages.
