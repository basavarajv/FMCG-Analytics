# FMCG Sales and Channel Analytics

An end-to-end analytics portfolio project using **Microsoft Excel**, **Power Query**, **MySQL** and **Tableau** to examine sales, margin, channels, inventory, deliveries and promotions for 2023–2024. The dataset is synthetic.

## Business Question

**How are sales, profitability, inventory, delivery and promotions performing, and where should the business act first?**

### Problem Areas in the Project Brief

1. No single view of sales and growth across stores, channels and categories.
2. Stock-outs and slow-moving stock occurring at the same time.
3. Distributors missing delivery commitments.
4. Promotion performance not being measured.
5. Expiry risk for products on the shelf.

## Headline KPIs

| KPI | Result |
|---|---:|
| Total revenue | 2,349,888.32 |
| Gross margin | 18.66% |
| Inventory stock coverage | 31 days |
| OTIF (On Time In Full) | 86% |
| Promotion ROI | 23% |

| Channel | Revenue | Revenue share | Profit |
|---|---:|---:|---:|
| Modern Trade | 1,504,571 | 64.03% | 260.60K |
| E-Commerce | 524,598 | 22.32% | 74.78K |
| General Trade | 320,720 | 13.65% | 55.07K |

## Key Findings

- **Modern Trade** led both revenue and profit.
- **Sauces** (24.41%), **Personal Care** (22.79%) and **Cereal** (21.95%) had the highest category gross margins.
- Combined across 2023 and 2024, **November** (248,653) and **October** (245,965) had the highest monthly revenue, and **February** (151,455) the lowest.

## Methodology

1. **Data cleaning (Excel and Power Query):** removed 48 duplicate records from the sales table, trimmed and standardised product category names, and fixed inconsistent city names in the stores table.
2. **Database loading (MySQL):** converted Excel ranges to tables and imported them using MySQL Workbench.
3. **Reconciliation:** compared row counts and values between Excel and MySQL.
4. **KPI validation:** wrote the KPIs as SQL views and queries, and checked them against Excel and Tableau.
5. **Dashboard (Tableau):** related the tables, created measures and built an interactive dashboard with year, channel, product and sale-date filters.

### Row Counts After Cleaning

| Table | Excel | MySQL |
|---|---:|---:|
| sales | 27,971 | 27,971 |
| inventory | 13,900 | 13,900 |
| deliveries | 6,791 | 6,791 |
| customers | 1,200 | 1,200 |
| products | 110 | 110 |
| promotions | 47 | 47 |
| stores | 20 | 20 |
| salesreps | 10 | 10 |
| suppliers | 10 | 10 |

## Data Model

| Central table | Related tables |
|---|---|
| sales | customers, products, promotions, salesreps, stores, suppliers |
| inventory | products, stores |
| deliveries | stores, suppliers |

## KPI Definitions

| KPI | Definition |
|---|---|
| Total revenue | Sum of `total_amount` for all sales rows, including all `return_flag` values |
| Gross margin | `profit / (total_amount - gst_amount) × 100`, using totals |
| Channel contribution | Channel `total_amount` as a share of all `total_amount` |
| Inventory stock coverage | Closing stock on the latest snapshot date divided by average daily sales (`sold_qty` on that date / days in that month) |
| OTIF | Deliveries with status `OTIF` as a share of all deliveries |
| Promotion ROI | `(incremental_sales - promo_cost) / promo_cost × 100`, using totals |

The queries use SQL views, aggregations, subqueries and a window function. See [KPIS.sql](Analysis/KPIS.sql).

## Recommendations

1. Protect Modern Trade performance while reviewing ways to grow the other channels.
2. Review distributor-level OTIF and follow up with the weakest performers.
3. Compare ROI for each promotion and review those that do not recover their cost.
4. Plan stock and deliveries ahead of the October–November sales peak.
5. Add stock-out, slow-moving stock and expiry-risk views to the dashboard.

## Limitations

- The data is synthetic, so findings do not describe a real business.
- Total revenue and gross margin do not exclude rows based on `return_flag`.
- Stock coverage relies on a single snapshot date and assumes `sold_qty` represents that month's sales.
- The dashboard does not yet cover stock-outs, slow-moving stock or expiry risk.

## Project Resources

| Resource | Description |
|---|---|
| [Analysis](Analysis/) | Excel workbook and SQL KPI queries |
| [Dashboard](Dashboard/) | Tableau workbook |
| [Data](Data/) | Project dataset |
| [Screenshots](Screenshots/) | Dashboard images |

## Dashboard Screenshot

![Executive overview](Screenshots/01_Executive_Overview.png)
