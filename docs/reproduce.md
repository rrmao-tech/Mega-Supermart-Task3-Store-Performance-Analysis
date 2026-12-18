# Reproducing Task 3: Store Performance and Footfall Analysis

This guide explains how to review and validate the Group 1 store-performance analysis for 2024–2025.

## 1. Project Scope

**Stores:** ST03 — Red Deer; ST04 — Vancouver.

The analysis addresses two business questions:

1. How did net sales, customer footfall and purchase conversion change between 2024 and 2025?
2. What was the within-store, within-year association between daily footfall and net sales?

Daily correlations are assessed separately by store and year. Correlation indicates association, not causation.

## 2. Repository Files

| File / Folder | Purpose |
|---|---|
| `Group1_Task3_Analysis.xlsx` | Analytical workbook |
| `Group1_Task3_Management_Briefing.pdf` | Management briefing |
| `03_Dashboard/Group1_Task3_Dashboard.html` | Interactive dashboard |
| `03_Dashboard/Group1_Task3_Dashboard.pdf` | Static dashboard preview |
| `03_Dashboard/assets/` | Supporting dashboard charts |
| `README.md` | Project overview and methodology |

## 3. Required Tools and Inputs

- A compatible desktop spreadsheet application.
- A modern web browser.
- Original source datasets and the original SQL environment, where available and authorised.

Record the actual application names and versions when known. Do not assume undocumented dependencies or automatic refresh capabilities.

The published project reports 508,688 combined source transaction records across 2024 and 2025. Original source files are required to independently reconstruct the analysis from raw data.

## 4. Analytical Methodology

Published calculation definitions:

- **Net Sales (CAD):** Quantity multiplied by unit price, less applicable discounts.
- **Purchases:** Distinct sale TransactionIDs, excluding returns.
- **Purchase Conversion (%):** Matched purchases divided by matched visitors, multiplied by 100.
- **Correlation:** Daily footfall and net sales assessed separately by store and year.

Sales and footfall are aggregated independently before joining to avoid duplicated visitor counts.

The published methodology prioritises days with complete 12-hour visitor coverage for daily correlation analysis. Confirm the actual implementation and exclusions in the workbook.

## 5. Review and Reproduction Steps

1. Download or clone a fresh copy of the repository.
2. Open the Excel workbook and inspect its worksheets, formulas and analytical outputs.
3. Identify the original source datasets and SQL preparation steps, where available.
4. Review sales, footfall, conversion and correlation calculations.
5. Open the HTML dashboard in a modern browser, preserving the existing folder structure and supporting asset paths.
6. Review the static dashboard PDF and management briefing.
7. Reconcile key results across the workbook, dashboard and reports.

**Reproduction limitations:** If original source datasets or SQL scripts are unavailable, full raw-data reproduction is not possible from the published repository alone. Treat the HTML and PDF as published outputs unless a tested regeneration process is documented.

## 6. Validation Checklist

- [ ] Confirm store IDs ST03 and ST04.
- [ ] Verify the 508,688 source transaction records against the original data.
- [ ] Reconcile net sales by store and year.
- [ ] Verify daily visitor counts and date coverage.
- [ ] Recalculate purchase conversion.
- [ ] Check correlation methods, sample sizes and exclusions.
- [ ] Confirm consistency across the Excel workbook, dashboard and management briefing.

## 7. Individual Contribution

This project was completed independently by me under the RDAMP Group 1 allocation. My work includes analytical preparation, store-performance comparisons, conversion analysis, daily correlation assessment, the Excel workbook, dashboard and management briefing.

## 8. Improvements After Feedback

I strengthened the project documentation by clarifying the business questions, distinguishing raw transaction records from analytical measures, documenting independent sales and footfall aggregation, improving correlation interpretation and adding explicit validation and reproduction requirements.

## 9. Reproduction Status

Independent reproduction has not yet been confirmed.

When another analyst completes the review using a fresh repository copy, record the test date, reviewer, software versions, validation results and any outstanding differences.
