# Mega Supermart – Task 3: Store Performance & Footfall Analysis (2024–2025)

**Group 1 | Retail Business Intelligence | SQL & Data Analytics**

## Project Overview

This project investigates changes in store performance between 2024 and 2025 and examines the relationship between daily customer footfall and net sales across two allocated Mega Supermart stores.

The analysis combines historical sales transactions, sales line items and store footfall data to produce comparable performance measures, investigate daily sales patterns and support evidence-based management decisions.

**Allocated Stores:**
- ST03 – Red Deer
- ST04 – Vancouver

**Combined source transaction volume:** 508,688 records across both years.

## Business Questions

### 1. How did store performance change from 2024 to 2025?

Compared store-level and group-level performance using:

- Net sales (CAD) and year-on-year percentage change.
- Observed customer footfall and coverage.
- Purchase conversion and percentage-point changes.
- Monthly sales trends.
- Mean daily sales and visitors per observed store-hour.

### 2. Do busier days tend to generate higher sales?

Investigated the relationship between daily footfall and net sales separately for each store and year.

- Used one store-date combination as each observation.
- Prioritised days with all 12 opening-hour visitor counts available.
- Used correlation analysis to assess the direction and strength of the relationship.
- Examined unusual observations and potential outlier sensitivity.
- Presented findings using store/year-specific scatter plots.

## Analytical Methodology

**Data preparation**
- Combined equivalent 2024 and 2025 source tables.
- Preserved source-year information.
- Validated transaction and line-item identifiers.
- Reviewed missing values, duplicate records and unmatched references.
- Documented data-quality decisions and exclusions.

**Sales calculations**

Net Sales (CAD) = Σ (Quantity × UnitPriceCAD − DiscountAmountCAD)

Purchases = Distinct sale TransactionIDs, excluding returns.

**Purchase conversion**

Purchase Conversion (%) = Matched Purchases ÷ Matched Visitors × 100

Sales and footfall were summarised independently before joining to avoid duplicated visitor counts.

**Statistical analysis**

Correlation was calculated separately for each allocated store and year, using a justified Pearson or Spearman method based on the observed relationship and outlier sensitivity.

No causal relationship is inferred from correlation.

## Technology & Tools

SQL | Python | Data Analytics | Statistical Correlation | Data Visualisation | HTML Dashboard | Excel

*Retain only the technologies actually used and demonstrable in the submitted analysis.*

## Project Deliverables

| Folder | Contents |
|---|---|
| 01_Management_Briefing | Management presentation and recommendations |
| 02_Analysis | Reproducible data preparation and analytical work |
| 03_Dashboard | Interactive HTML dashboard |
| 04_Results | Exported analytical result tables |
| 05_Documentation | Data-quality log and reproduction instructions |

## Management Recommendations

The analysis supports practical management decisions through:

1. Identifying stores and periods requiring further performance review.
2. Understanding the relationship between customer traffic and sales.
3. Improving store-level monitoring through consistent sales, footfall and conversion measures.

Recommendations should be prioritised using the verified findings, with an accountable owner, review period and measurable success indicator.

## Data & Limitations

- Historical nominal sales are reported in CAD, excluding sales tax.
- Returns and discounts are retained in net sales calculations.
- Missing footfall observations are not treated as zero.
- Incomplete footfall coverage is explicitly identified.
- Daily comparisons account for differences in observed operating periods.
- Correlation indicates association, not causation.

The original source data is not redistributed in this public portfolio repository.

## Project Scope

This is a retail business intelligence and management analytics project demonstrating data preparation, validation, year-on-year performance comparison, statistical investigation, dashboard development and business communication.

**Author's contribution:** To be documented separately in the official course submission.

