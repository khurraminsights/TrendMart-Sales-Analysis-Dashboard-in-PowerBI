# TrendMart | Retail sales performance dashboard (Power BI)

A Power BI case study exploring transaction values, customer segments, category performance and time patterns. Accompanied by a source CSV and a related SQL analysis.

[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [Project index](https://github.com/khurraminsights/Portfolio-) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)

## Report objectives

- Compare recorded sales across categories and periods.
- Explore average transaction value and high-spending customer IDs.
- Examine hourly, daily and monthly sales patterns to frame staffing and promotion questions.
- Compare demographic segments with clearly defined denominators.

## Source data and controls

The supplied retail CSV contains 2,000 rows and 2,000 distinct transaction IDs spanning 2022–2023. It includes 155 distinct customer IDs, 10 blank age values and three blank values each in quantity, price per unit, COGS and total sale. These are independent case-study records, not verified official company data.

| Source control | Value |
|---|---:|
| Recorded sales (1,997 nonblank amounts) | 911,720 |
| Average recorded sales per nonblank transaction | 456.54 |
| Electronics | 313,810 |
| Clothing | 311,070 |
| Beauty | 286,840 |
| 2022 recorded sales | 452,825 |
| 2023 recorded sales | 458,895 |

Currency is not documented in the CSV. Sales are not profit. The three category totals reconcile to overall sales.

The [companion SQL project](https://github.com/khurraminsights/TrendMart_SQL_Analytics_Project.pd) uses the exact same supplied CSV. These controls were calculated from the source file, not extracted from a live Power BI model.

## How to review the report

1. Open the PBIX in Power BI Desktop and inspect the saved report before refreshing.
2. Open the included source CSV. If refresh requires the author's local file path, point the data source at the downloaded file.
3. Clear filters and compare dataset row count, recorded sales and nonblank transaction average with the controls above.
4. Validate DAX measures and filter behavior, especially customer counts, missing ages and date grouping.

## Interpretation and next steps

A count of transaction rows is not a distinct customer count; customer attributes can vary across transactions. Treat sales comparisons separately from profit comparisons. Review missing data, period filters and COGS grain before calculating margins. Peaks may inform a staffing or promotion test, but no business impact is established by this sample. The underlying PBIX calculations were not independently executed.

**Skills evidenced:** Power BI report delivery, source-data reconciliation, business KPI definition and retail reporting.

## Repository files

- [# TrendMart-Sales-Analysis-Dashboard-in-PowerBI.png](./%23%20TrendMart-Sales-Analysis-Dashboard-in-PowerBI.png)
- [SQL - Retail Sales Analysis_utf .csv](./SQL%20-%20Retail%20Sales%20Analysis_utf%20.csv)
- [Trend Mart Sales Analysis Dashboard.pbix](./Trend%20Mart%20Sales%20Analysis%20Dashboard.pbix)

<details>
<summary>Original dashboard preview</summary>

![TrendMart-Sales-Analysis-Dashboard-in-PowerBI](https://github.com/user-attachments/assets/dfbf82c1-71cc-4214-b391-e3d78a27cd32)

</details>

---

**Khurram Naveed** | Independent analytics portfolio
