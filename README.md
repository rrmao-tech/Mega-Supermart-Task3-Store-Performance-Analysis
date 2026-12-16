# 🏬 Mega Supermart – Task 3 | Store Performance & Footfall Analysis (2024–2025)

**Group 1 | Retail Business Intelligence | SQL | Python | Statistical Analysis**

An end-to-end retail Business Intelligence case study evaluating store performance, customer footfall, purchase conversion and daily sales relationships across two Mega Supermart locations.

## 🎯 1. Business Problem & Project Scope

**Business questions:**

1. How did store sales, customer footfall and purchase conversion change between 2024 and 2025?
2. Do higher-footfall days tend to generate higher net sales?

**Analytical scope**

| Coverage | Details |
|---|---|
| ST03 | Red Deer |
| ST04 | Vancouver |
| Reporting period | 2024–2025 |
| Transaction headers | 508,688 |
| Sales line items | 1,232,641 |
| Store-hour footfall records | 17,544 |

## 🛠️ 2. My Role & Technology Stack

**Project ownership: Independently completed by me.**

I personally undertook the complete Group 1 project, including data preparation, SQL analysis, financial calculations, statistical testing, Excel analysis, dashboard development and management reporting.

**Technology:** SQL | Python | Excel | Statistical Analysis | Data Visualisation | HTML Dashboard

## 📊 3. Executive Dashboard

**Group 1 – ST03 Red Deer & ST04 Vancouver**

[📊 Interactive HTML Dashboard](03_Dashboard/Group1_Task3_Dashboard.html) | [📄 Dashboard PDF](03_Dashboard/Group1_Task3_Dashboard.pdf)

### Executive Performance Highlights

| KPI | 2024 | 2025 | Change |
|---|---:|---:|---:|
| Net Sales | CAD 66.75M | CAD 74.15M | +11.08% |
| Customer Footfall | 657,834 | 702,952 | +6.86% |
| Purchase Conversion | 36.22% | 36.63% | +0.42 pp |
| Mean Daily Net Sales | CAD 182,371 | CAD 203,139 | +11.39% |

## 🔍 4. Key Findings & Business Insights

### Finding 1 – Store Sales Performance

| Store | 2024 Net Sales | 2025 Net Sales | Growth |
|---|---:|---:|---:|
| ST03 – Red Deer | CAD 15.96M | CAD 17.56M | +10.01% |
| ST04 – Vancouver | CAD 50.79M | CAD 56.59M | +11.42% |

Both stores achieved year-on-year sales growth in every month.

**Insight:** ST03 recorded lower annual growth than ST04. Management should investigate product mix, average basket value and promotional activity before attributing the difference to any particular cause.

### Finding 2 – Customer Footfall & Conversion

| Store | Footfall Growth | Conversion 2024 | Conversion 2025 |
|---|---:|---:|---:|
| ST03 | +6.14% | 32.24% | 32.59% |
| ST04 | +7.13% | 37.72% | 38.16% |
| Group 1 | +6.86% | 36.22% | 36.63% |

**Insight:** Both stores improved purchase conversion, with Group 1 increasing by 0.42 percentage points.

### Finding 3 – Daily Footfall & Net Sales Relationship

Spearman correlation analysis identified strong positive associations across both stores and years.

| Store | 2024 | 2025 |
|---|---:|---:|
| ST03 – Red Deer | 0.820 | 0.897 |
| ST04 – Vancouver | 0.940 | 0.953 |

**Insight:** Higher-footfall days generally ranked higher in net sales, with stronger positive associations observed in 2025.

Correlation indicates association, not causation.

## 💡 5. Management Recommendations

| Priority | Recommended Action |
|---|---|
| Store growth | Investigate ST03's sales growth drivers and product mix |
| Conversion | Monitor and protect conversion improvements in both stores |
| Operations | Align staffing and replenishment with daily traffic patterns |

Recommendations should be reviewed against defined KPIs, ownership and operational outcomes.

## ⚙️ 6. Data Methodology & Validation

- Combined 2024 and 2025 sales transactions, line items and footfall datasets.
- Validated transaction IDs, sales line IDs, unmatched records and transaction dates.
- Calculated net sales at line level using quantity, unit price and discounts, retaining negative return quantities.
- Calculated purchase conversion using matched purchases divided by matched visitors.
- Aggregated sales and footfall independently before joining to prevent duplicated visitor counts.
- Used store-day observations and Spearman correlation for footfall-sales analysis.
- Compared daily averages to account for 366 days in 2024 versus 365 days in 2025.

All expected store-hour footfall records were present, with complete coverage across both stores and years.

## ⚠️ 7. Limitations

- Analysis covers two stores and the 2024–2025 reporting period.
- Sales are nominal CAD, excluding sales tax.
- Historical prices were not adjusted for inflation.
- Correlation does not establish causation.
- Findings identify observed changes and relationships, not their underlying causes.

## 📁 8. Project Deliverables

| Deliverable | Access |
|---|---|
| Interactive Dashboard | [📊 HTML Dashboard](03_Dashboard/Group1_Task3_Dashboard.html) |
| Dashboard Report | [📄 PDF Dashboard](03_Dashboard/Group1_Task3_Dashboard.pdf) |
| Analytical Workbook | [📈 Excel Analysis](Group1_Task3_Analysis.xlsx) |
| Management Briefing | [📑 Management Report](Group1_Task3_Management_Briefing.pdf) |
| Supporting Charts | [🖼️ Dashboard Assets](03_Dashboard/assets/) |

## 🚀 9. Professional Competencies

**Retail Business Intelligence | SQL | Python | Data Validation | Statistical Analysis | KPI Development | Data Visualisation | Management Reporting | Business Analysis**

---

### 🔗 Project Repository

[**GitHub – Mega Supermart Task 3: Store Performance & Footfall Analysis**](https://github.com/rrmao-tech/Mega-Supermart-Task3-Store-Performance-Analysis)

*An independently completed end-to-end retail analytics project demonstrating financial and operational analysis, technical execution and evidence-based management decision support.*



