# Mega Supermart – Task 3: Store Performance & Footfall Analysis (2024–2025)

**Group 1 | Retail Business Intelligence | SQL & Data Analytics**

## Project Overview

This project evaluates store performance across 2024–2025 and investigates the relationship between daily customer footfall and net sales at two allocated Mega Supermart stores.

Combining historical sales transactions, sales line items and store footfall data, the analysis develops comparable performance measures, examines sales trends and translates analytical findings into actionable management insights.

**Allocated Stores**

- **ST03 – Red Deer**
- **ST04 – Vancouver**

**Combined source transaction volume:** 508,688 records across both years.

## Business Questions

### 1. How did store performance change between 2024 and 2025?

Evaluated store-level and group-level performance through:

- Net sales (CAD) and year-on-year growth.
- Observed customer footfall and data coverage.
- Purchase conversion and percentage-point movements.
- Monthly sales trends and seasonality.
- Mean daily sales and visitors per observed store-hour.

### 2. Do higher-footfall days generate higher net sales?

Investigated the relationship between daily customer traffic and net sales, separately for each store and year.

- Used individual store-date combinations as analytical observations.
- Prioritised days with complete 12-hour visitor coverage.
- Applied correlation analysis to assess the direction and strength of the relationship.
- Examined unusual observations and potential outlier sensitivity.
- Compared store-specific and year-specific scatter plots.

## Analytical Methodology

### Data Preparation & Validation

- Combined equivalent 2024 and 2025 source tables.
- Preserved source-year identifiers.
- Validated transaction and sales line-item identifiers.
- Reviewed missing values, duplicate records and unmatched references.
- Documented data-quality decisions, exclusions and coverage limitations.

### Sales Calculations

**Net Sales (CAD)**

Sum of quantity multiplied by unit price in CAD, less discount amounts.

**Purchases**

Distinct sale TransactionIDs, excluding returns.

**Purchase Conversion (%)**

Matched Purchases ÷ Matched Visitors × 100

Sales and footfall were independently aggregated before joining to prevent duplicated visitor counts.

### Statistical Analysis

- Calculated store-specific and year-specific correlations.
- Used Pearson or Spearman correlation as appropriate to the observed relationship and outlier sensitivity.
- Examined the consistency of footfall-sales relationships across stores and years.
- Interpreted correlation as statistical association, not evidence of causation.

## Technology & Tools

**SQL | Python | Excel | Statistical Analysis | Data Validation | Data Visualisation | HTML Dashboard**

## Project Deliverables

| Deliverable | File | Description |
|---|---|---|
| Interactive Dashboard | [HTML Dashboard](03_Dashboard/Group1_Task3_Dashboard.html) | Interactive store performance visualisation |
| Dashboard Report | [PDF Dashboard](03_Dashboard/Group1_Task3_Dashboard.pdf) | Presentation-ready dashboard |
| Analytical Workbook | [Excel Analysis](Group1_Task3_Analysis.xlsx) | Supporting analytical calculations and results |
| Management Report | [Management Briefing](Group1_Task3_Management_Briefing.pdf) | Executive findings and management recommendations |

**Dashboard assets:** Four supporting analytical charts are maintained in `03_Dashboard/assets/`.

## Key Management Insights

The analysis provides an evidence base for management to:

1. **Monitor store performance:** Identify differences in sales growth, customer traffic and purchase conversion across stores and reporting periods.
2. **Understand traffic-to-sales relationships:** Assess how daily customer footfall aligns with sales performance and identify periods requiring further investigation.
3. **Improve operational monitoring:** Establish consistent store-level measures for sales, visitor traffic, conversion and operating-hour performance.
4. **Support evidence-based decisions:** Use comparable KPIs and validated analytical results to guide further operational review.

Specific actions should be prioritised according to verified findings, with defined ownership, review periods and measurable performance indicators.

## Data & Analytical Limitations

- Historical sales are reported in nominal CAD, excluding sales tax.
- Returns and discounts are reflected in net sales calculations.
- Missing footfall observations are not treated as zero.
- Incomplete visitor coverage is explicitly identified.
- Daily comparisons account for differences in observed operating periods.
- Correlation indicates association, not causation.
- Findings are limited to the two allocated stores and the 2024–2025 observation period.

Original source datasets are not redistributed in this public portfolio repository.

## Project Scope & Skills Demonstrated

This project demonstrates an end-to-end retail business intelligence workflow, covering:

- Data preparation and SQL-based analysis.
- Data quality assessment and validation.
- Retail KPI development and performance measurement.
- Year-on-year and monthly trend analysis.
- Footfall and sales correlation analysis.
- Analytical visualisation and dashboard development.
- Management reporting and business communication.

**Author's Contribution:** Individual responsibilities and contributions are documented separately in the official course submission.

---

**Project:** Mega Supermart – Task 3  
**Analysis Period:** 2024–2025  
**Business Domain:** Retail Business Intelligence  
**Stores:** ST03 Red Deer | ST04 Vancouver

