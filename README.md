# 🏬 Mega Supermart | Task 3 – Store Performance & Footfall Analysis (2024–2025)

**Group 1 | Retail Business Intelligence | SQL | Python | Statistical Analysis**

An end-to-end retail analytics project evaluating sales performance, customer footfall, purchase conversion and daily sales relationships across two Mega Supermart locations.

## 1. Business Scope

**Stores:** ST03 – Red Deer | ST04 – Vancouver

**Business questions:**
1. How did net sales, footfall and purchase conversion change between 2024 and 2025?
2. What was the relationship between daily footfall and net sales within each store and year?

| Data coverage | Records |
|---|---:|
| Transaction headers | 508,688 |
| Sales line items | 1,232,641 |
| Store-hour footfall | 17,544 |

## 2. My Role & Technology

**My Contribution**

I independently completed the analytical work for Group 1's allocated stores (ST03 – Red Deer and ST04 – Vancouver), covering data preparation, SQL analysis, financial calculations, statistical testing, Excel analysis, dashboard development and management reporting.

This work represents my individual contribution within the RDAMP Group 1 project.

**Technology:** SQL | Python | Excel | Statistical Analysis | HTML Dashboard

## 3. Executive Dashboard

**ST03 – Red Deer | ST04 – Vancouver**

[📊 Interactive Dashboard](03_Dashboard/Group1_Task3_Dashboard.html) | [📄 Dashboard PDF](03_Dashboard/Group1_Task3_Dashboard.pdf)

| Group 1 KPI | 2024 | 2025 | Change |
|---|---:|---:|---:|
| Net Sales | CAD 66.75M | CAD 74.15M | +11.08% |
| Customer Visits only | 657,834 | 702,952 | +6.86% |
| Purchase Conversion | 36.22% | 36.63% | +0.42 pp |
| Mean Daily Net Sales | CAD 182,371 | CAD 203,139 | +11.39% |

*Conversion change is based on unrounded calculations.*

## 4. Key Findings

**Sales performance**

| Store | 2024 | 2025 | Growth |
|---|---:|---:|---:|
| ST03 – Red Deer | CAD 15.96M | CAD 17.56M | +10.01% |
| ST04 – Vancouver | CAD 50.79M | CAD 56.59M | +11.42% |

Both stores recorded positive annual sales growth. ST03's comparatively lower growth warrants further investigation into product mix, basket value and promotional activity.

**Footfall and conversion**

| Store | Footfall Growth | Conversion 2024 | Conversion 2025 |
|---|---:|---:|---:|
| ST03 | +6.14% | 32.24% | 32.59% |
| ST04 | +7.13% | 37.72% | 38.16% |

Both stores improved purchase conversion.

**Daily footfall and net sales**

Spearman correlation coefficients:

| Store | 2024 | 2025 |
|---|---:|---:|
| ST03 – Red Deer | 0.820 | 0.897 |
| ST04 – Vancouver | 0.940 | 0.953 |

All four results indicate strong positive associations. Correlation does not establish causation.

## 5. Management Recommendations

- **Growth:** Investigate ST03's sales growth drivers and product mix.
- **Conversion:** Monitor and sustain conversion improvements.
- **Operations:** Align staffing and replenishment with daily traffic patterns.

## 6. Methodology & Validation

- Combined 2024 and 2025 transaction, sales line-item and footfall data.
- Validated transaction IDs, line-item IDs, unmatched records and dates.
- Calculated net sales using quantities, unit prices and discounts, retaining negative return quantities.
- Calculated conversion using matched purchases divided by matched visitors.
- Aggregated sales and footfall independently before joining to prevent duplicated counts.
- Used store-day observations and Spearman correlation for daily association analysis.
- Compared daily averages to account for the leap year in 2024.

All expected store-hour footfall records were present across both stores and years.

## 7. Limitations

- Two stores and a two-year reporting period.
- Nominal CAD sales, excluding sales tax and inflation adjustments.
- Correlation identifies association, not causation.
- Observed performance changes do not establish their underlying causes.

## 8. Project Deliverables

| Deliverable | Access |
|---|---|
| Analytical Workbook | [Excel Analysis](Group1_Task3_Analysis.xlsx) |
| Management Briefing | [PDF Report](Group1_Task3_Management_Briefing.pdf) |
| Interactive Dashboard | [HTML Dashboard](03_Dashboard/Group1_Task3_Dashboard.html) |
| Dashboard Preview | [PDF Dashboard](03_Dashboard/Group1_Task3_Dashboard.pdf) |
| Supporting Visuals | [Dashboard Assets](03_Dashboard/assets/) |
| Reproduction Guide | [docs/reproduce.md](docs/reproduce.md) |

## 9. Professional Competencies

Retail Business Intelligence · Financial Analysis · SQL · Python · Data Validation · Statistical Analysis · KPI Development · Data Visualisation · Management Reporting

---

**Project Repository:** [Mega Supermart – Task 3](https://github.com/rrmao-tech/Mega-Supermart-Task3-Store-Performance-Analysis)

*An individual analytical contribution within RDAMP Group 1, demonstrating end-to-end retail analytics, financial insight and evidence-based management decision support.*



