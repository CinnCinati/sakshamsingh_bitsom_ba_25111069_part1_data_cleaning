# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student:** Saksham Singh  
**Student ID:** bitsom_ba_25111069  
**Repository:** sakshamsingh_bitsom_ba_25111069_part1_data_cleaning

---

## Problem Summary

A retail company exports order-level sales data from multiple internal systems. The raw dataset contains issues including inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, calculation mismatches, and order status inconsistencies. The goal is to produce a clean, validated, analysis-ready dataset along with summary reports for business review.

---

## Dataset Description

| Property | Value |
|----------|-------|
| File | `raw_orders.xlsx` |
| Raw Records | 932 rows |
| Columns | 21 (order_id, order_date, ship_date, customer details, product details, financials, status fields) |
| Source | Retail company order management system |

**Key Columns:** `order_id`, `order_date`, `ship_date`, `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `payment_status`, `order_status`

---

## Tools Used

- **Python (pandas, openpyxl)** — Data cleaning and transformation
- **Microsoft Excel** — Manual validation and review
- **Git / GitHub** — Version control and submission

---

## Cleaning Steps Performed

1. **Text normalization** — Applied strip and title-case to all 10 text fields. Collapsed multiple spaces. Fixed spelling variants in `order_status`.
2. **Date parsing** — Converted mixed date formats to consistent `YYYY-MM-DD`. Calculated `shipping_delay_days`.
3. **Duplicate removal** — Identified 20 exact duplicates and 31 conflicting order_id duplicates. Removed 32 records.
4. **Missing value handling** — Filled missing `region` (25) and `ship_mode` (20) with `Unknown`.
5. **Discount validation** — Standardized discount values; flagged negatives and values above 90%.
6. **Calculated columns** — Created 8 new columns: `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`.

---

## Business Rules Applied

| Rule | Action |
|------|--------|
| Missing region / ship_mode | Filled as `Unknown` |
| Missing discount | Treated as 0 if other fields valid |
| Negative discount | Flagged as invalid |
| Discount > 90% | Flagged as invalid |
| Cancelled / Failed orders | Excluded from completed sales summaries |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged as invalid shipping record |

---

## Summary of Data Quality Issues Found

| Issue | Count |
|-------|-------|
| Exact duplicate rows | 20 |
| Duplicate order_id (conflicting) | 31 order IDs |
| Records removed | 32 |
| Missing region (filled as Unknown) | 25 |
| Missing ship_mode (filled as Unknown) | 20 |
| Invalid discount values | 15 |
| Ship before order date | 20 |
| **Final clean records** | **837 (93.0%)** |
| **Warning records** | **28 (3.1%)** |
| **Invalid records** | **35 (3.9%)** |

---

## Summary of Final Pivot Reports

| Pivot | Key Finding |
|-------|-------------|
| Sales & Profit by Region | Highlights which regions drive the most revenue |
| Sales by Category & Sub-Category | Shows top-performing product sub-categories |
| Order Count by Ship Mode | Reveals preferred shipping methods |
| Profit Margin by Segment | Compares profitability across customer segments |
| Problem Orders by Region | Refunded/cancelled/failed orders by region |
| Monthly Sales Trend | Time-series view of sales performance |

---

## Key Business Insights

1. Completed orders account for the majority of records; cancelled and refunded orders require separate tracking.
2. Discount integrity is a concern — 15 records had invalid discount values that would skew sales calculations.
3. Shipping delays flagged in 20 records where ship date was before order date — a data entry issue to fix upstream.
4. Regional gaps — 25 orders had missing region data, handled with Unknown fill.
5. Profit margin varies significantly across segments and categories.

---

## Assumptions and Limitations

- Discount values ending in `%` were divided by 100; others treated as decimals.
- For duplicate order_ids, the first occurrence was retained.
- Date ambiguity resolved using `dayfirst=True` as a fallback.
- Product name field not cleaned due to absence of a product master list.
- Discount cap set at 90% based on business reasonableness.

---

## Screenshots Included

| File | Description |
|------|-------------|
| `screenshots/raw_data_preview.png` | Raw dataset before any cleaning |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns |
| `screenshots/pivot_summary_1.png` | Sales & Profit by Region pivot |
| `screenshots/pivot_summary_2.png` | Monthly Sales Trend pivot |
