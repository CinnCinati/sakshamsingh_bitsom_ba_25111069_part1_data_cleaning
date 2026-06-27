# Cleaning Log — Part 1: Business Data Cleaning

## Issues Found

| # | Issue | Column(s) | Count |
|---|-------|-----------|-------|
| 1 | Mixed date formats (e.g., "21 Jul 2024" vs "07/27/2024") | order_date, ship_date | All rows |
| 2 | Extra/leading/trailing spaces | All text fields | Multiple rows |
| 3 | Inconsistent casing (e.g., "consumer", "CONSUMER") | segment, region, category | Multiple rows |
| 4 | Exact duplicate rows | All columns | 20 rows |
| 5 | Duplicate order_id with conflicting data | order_id | 31 order IDs |
| 6 | Missing region values | region | 25 rows |
| 7 | Missing ship_mode values | ship_mode | 20 rows |
| 8 | Invalid discount values (negative or > 90%) | discount | 15 rows |
| 9 | Ship date earlier than order date | order_date, ship_date | 20 rows |
| 10 | Spelling variants in order_status | order_status | Several rows |

## Cleaning Actions Performed

### Text Cleaning
- Applied `.strip()` and `.title()` to all text columns to remove extra spaces and normalize case.
- Used regex to collapse multiple internal spaces.
- Mapped known typo variants: `Complted→Completed`, `Cancelld→Cancelled`, `Refuned→Refunded`, `Faild→Failed`.

### Date Cleaning
- Parsed dates from multiple formats: `%d %b %Y`, `%m/%d/%Y`, `%Y-%m-%d` using iterative format matching.
- Created `shipping_delay_days` = ship_date - order_date (in days).
- Flagged records where `shipping_delay_days < 0` as `ship_before_order`.
- Records with unparseable dates flagged as `missing_order_date` or `missing_ship_date`.

### Duplicate Handling
- Identified 20 exact duplicate rows using pandas `.duplicated()`.
- Identified 31 order_id values appearing more than once with conflicting data.
- Kept the first occurrence of each duplicate order_id; remaining 32 records removed.
- All duplicated order_ids flagged in `dup_flag` column for review.

### Missing Value Handling
- `region`: 25 missing values filled with `Unknown` and flagged in quality report.
- `ship_mode`: 20 missing values filled with `Unknown` and flagged in quality report.
- `discount`: Missing values treated as 0 where all other sales fields were valid.

## Business Rules Applied

| Rule | Action Taken |
|------|-------------|
| Missing region | Filled as `Unknown`; flagged in quality report |
| Missing ship_mode | Filled as `Unknown`; flagged in quality report |
| Missing discount | Treated as 0 when quantity, unit_price, and cost are present |
| Negative discount | Clamped to 0; flagged as `invalid_negative` |
| Discount > 90% | Clamped to 90%; flagged as `invalid_too_high` |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Separately summarized in Pivot 5 (Problem Orders by Region) |
| Ship date before order date | Flagged as `ship_before_order` in `date_flag` column |

## Assumptions Made

1. Discounts are assumed to be decimal (0.2 = 20%) unless the value ends with `%`.
2. For duplicate order_ids, the first row is assumed to be the most reliable record.
3. `calculated_sales = quantity × unit_price × (1 − cleaned_discount)`.
4. `calculated_profit = calculated_sales − cost`.
5. Only `order_status = Completed` records are used in sales pivot summaries.
6. Date parsing failures result in NaT; these are not estimated or imputed.

## Records Removed
- 32 records removed due to duplicate order_id (kept first occurrence).

## Records Flagged
- 20 records: `ship_before_order`
- 15 records: invalid discount
- 25 records: region filled as Unknown
- 20 records: ship_mode filled as Unknown
- data_quality_flag breakdown: clean=837, warning=28, invalid=35

## Limitations
- Date parsing uses best-effort format matching; ambiguous dates may be misinterpreted.
- Discount clipping to 90% is a business assumption; actual allowed range not specified.
- Product name column was not cleaned as it requires a product master list.
- Duplicate records with conflicting data were not merged — first occurrence kept.
