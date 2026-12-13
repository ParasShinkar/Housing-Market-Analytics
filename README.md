# Housing Market Analytics (Power BI + DAX)

A three-page Power BI report on 100,000 Danish housing sales (1992-2024). It covers sales by region, price per square metre, the gap between offer and purchase price, and how interest rates, inflation and mortgage yields compare across house types.

> **Course context:** this report was built while following a Power BI / DAX course. <!-- Edit: add what you did yourself. Add BigQuery here ONLY if you have your own BigQuery queries to include. -->

## Business question
How do sales volumes and prices differ by region, house type and sales type, and how do offer prices compare with final purchase prices?

## Data
- **Source:** see `documentation/dataset_source.xlsx` for the download link. The CSV is not stored in this repo because redistribution rights are unconfirmed.
- **Size:** 100,000 rows, 19 columns, one row per sale (every `house_id` is unique, no duplicate rows).
- **Period:** 5 Jan 1992 to 24 Oct 2024.
- **Columns:** date, quarter, house_id, house_type, sales_type, year_build, purchase_price, %_change_between_offer_and_purchase, no_rooms, sqm, sqm_price, address, zip_code, city, area, region, nom_interest_rate%, dk_ann_infl_rate%, yield_on_mortgage_credit_bonds%. Column definitions are in `documentation/housing_column_definitions.xlsx`.
- **Missing values:** `city` (11 rows), and inflation and mortgage-yield (77 rows each).
- **Date format:** month-first (`M/D/YYYY`).

## What the report contains
**Page 1 - House Market Overview**
Last 12 Month Sales, Units Sold in Latest Year & Quarter, Median Sales Price Change by region, YOY Sales Growth by sales type, Offer Price vs Purchase Price scatter.

**Page 2 - Sales Performance**
Sales by Region (ribbon chart), Average Price per SQM by region (donut), Offer-to-SQM ratio by sales type, Sales Details table with YTD sales, plus a Key Influencers analysis of `purchase_price`.

**Page 3 - House Type Analysis**
Offer vs purchase price by house type, Avg SQM and SQM price by house type, and average inflation, interest rate and mortgage yield by house type, with slicers for region, sales type, city and area.

## DAX measures
Age, Offer Price, Average Price SQM, Last 12 Month Sales, Median Sales Price Change, Offer to SQM Ratio, Sales by Region, TotalYTD Sales, Units sold in latest Year & Quarter, YOY_Sales_Growth. The formulas are in `power-bi/dax_measures_reference.xlsx`.

`Offer Price` is derived as `purchase_price / (1 - %_change/100)`, so it is calculated from the percentage change, not taken from a source column.

## Findings computed from the dataset
Calculated directly from the CSV, and consistent with the values shown in the report PDF.

| Metric | Value |
|---|---|
| Total sales value | about 192.6 bn DKK |
| Sales by region | Zealand 95.0 bn, Jutland 81.5 bn, Fyn & islands 14.9 bn, Bornholm 1.2 bn |
| Last 12 months of sales (to 24 Oct 2024) | about 13.7 bn |
| Units sold in 2024 Q4 (to 24 Oct) | 77 |
| Median purchase price | 1,400,000 |
| Average price per sqm | about 16,407 |
| Median price by region | Zealand 1,850,000; Fyn & islands 1,202,000; Jutland 1,200,000; Bornholm 875,000 |
| Median price by house type | Apartment 1,950,000; Townhouse 1,720,000; Farm 1,700,000; Villa 1,300,000; Summerhouse 977,500 |
| Average offer-to-purchase change | -2.08% |

Sales mix: regular sale 88.2%, family sale 8.2%, other sale 2.5%, auction 1.1%.

## Limitations
- **2024 is incomplete** (data ends 24 Oct 2024: 4,108 sales vs 5,540 in 2023). Year-over-year measures compare a full year with a partial one, so figures such as the YoY sales change by sales type (for example -21% for regular sales) reflect missing months and are not a real market decline.
- Currency is not stated in the source; values are assumed to be Danish kroner (DKK).
- Findings show associations in one dataset and do not establish cause.
- The report was built following a course.

## Repository structure
```
power-bi/        Power BI report (.pbix) + DAX reference
documentation/   column definitions, dataset source link, report PDF
```

## How to open
1. Download the dataset from the link in `documentation/dataset_source.xlsx`.
2. Open `power-bi/housing_market_dashboard.pbix` in Power BI Desktop.
3. Point the data source to your local copy of the CSV and refresh.

## Author
Paras Shinkar
