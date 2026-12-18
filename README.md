![Retail Analytics Pipeline banner with key figures](assets/banner.svg)

[![Dashboard](assets/btn-dashboard.svg)](#dashboard) [![Architecture](assets/btn-architecture.svg)](#architecture) [![Key findings](assets/btn-findings.svg)](#key-findings) [![Run it](assets/btn-run.svg)](#reproducibility)

An end-to-end analytics solution for retail sales data. Raw transactions are cleaned and loaded into a PostgreSQL data warehouse, modelled as a star schema, aggregated into a KPI mart, enriched with machine-learning scores, and presented in an interactive Power BI report.

---

## Overview

**Business problem.** Sales, profit and customer behaviour are spread across a flat transaction file, which makes it hard to answer questions such as which categories earn money, how discounts affect profit, and which customers are likely to stop buying.

**Objectives**

- Build a clean, documented data pipeline from the raw CSV to analysis-ready tables
- Model the data as a star schema that supports fast, consistent reporting
- Create a KPI layer that the dashboard reads directly
- Segment customers and estimate churn risk with machine learning
- Deliver an interactive dashboard for sales, customers and products

**Dataset.** The public Superstore sales dataset: retail orders from 2018 to 2021 with sales, profit, discount, customer, product and shipping attributes. One invalid record was removed during cleaning, leaving 9,993 order lines.

| Layer | Technology |
|---|---|
| Ingestion and cleaning | Python (pandas, SQLAlchemy) |
| Storage and modelling | PostgreSQL (staging, dwh and mart schemas) |
| Machine learning | scikit-learn, scikit-learn-extra, XGBoost |
| Reporting | Power BI |

## Architecture

![Pipeline from CSV through staging, warehouse and mart to Power BI](assets/architecture.svg)

The pipeline has three database layers. **Staging** holds the cleaned file as loaded. **Warehouse** (`dwh`) holds the star schema. **Mart** holds pre-aggregated KPI tables and the ML results that Power BI reads.

## Data model

![Star schema with one fact table and four dimension tables](assets/star_schema.png)

<details>
<summary><b>The seven mart tables</b> (click to expand)</summary>

| Table | Purpose |
|---|---|
| `sales_daily`, `sales_monthly` | Time-based KPIs, month-over-month growth and target achievement |
| `product_sales` | Sales, profit, margin and rank per product |
| `customers` | RFM scores, value tier, status and lifetime value |
| `customer_cohorts` | New, returning and churned customers per month |
| `executive_summary` | One-row overview of the business |
| `customers_ML_results` | Customer segment and churn probability from the ML notebook |

</details>

## Dashboard

The Power BI report has three pages (Sales, Customers, Products) with shared navigation.

![Animated tour of the Sales and Products pages of the Power BI report](assets/dashboard_tour.gif)

**Headline KPIs:** revenue 2.39M, profit margin 12.51%, average order value 478.02, across 17 sub-categories and 1,862 products.

<details>
<summary><b>Full-size screenshots</b> (click to expand)</summary>

![Power BI sales page with revenue, growth, margin, segment map and discount impact](assets/dashboard_sales.png)

![Power BI products page with categories, top products and profit by category](assets/dashboard_products.png)

</details>

## Key findings

![Charts of revenue growth, margin by category and profit with versus without discount](assets/insights.png)

- **Growth:** revenue increased by 52% between 2018 and 2021, with a profit margin of about 13% since 2019.
- **Category performance:** Technology and Office Supplies earn margins of about 17%, while Furniture earns 2.6%.
- **Discounts:** discounted sales account for 53% of revenue and lose money overall, whereas full-price sales generate a profit of 333K.

## Machine learning

![Customer segmentation with five algorithms and an XGBoost churn model](assets/ml.png)

Customer segmentation compares five clustering algorithms using Silhouette, Calinski-Harabasz and Davies-Bouldin scores. Churn prediction uses an XGBoost classifier trained on order, spend, discount and lifetime features. Both outputs are written back to `mart.customers_ML_results` for reporting.

## Roadmap

- Measure customer recency from the latest order date in the data rather than the current date
- Define churn with a forward-looking time window instead of a median split
- Add automated data-quality tests on the warehouse layer

## Reproducibility

**Requirements:** Python 3, PostgreSQL, Power BI Desktop.

```bash
pip install -r requirements.txt
cp .env.example .env        # set DATABASE_URL, then export it in your shell
```

1. Create a PostgreSQL database named `Sales` and save the Superstore CSV as `data/Sales.csv`.
2. Run `notebooks/1_csv_ingestion_cleaning.ipynb` to clean the data and load `staging.staging_raw`.
3. Run the scripts in `sql/` in order: `0_Scheme.sql`, `2_create_dimensions.sql`, `3_create_fact_table.sql`, `4_data_mart.sql`.
4. Run `notebooks/5_ml_analysis.ipynb` to write the segmentation and churn results to the mart.
5. Open `dashboard/retailDashboard.pbix` in Power BI Desktop and refresh the data.

<details>
<summary><b>Repository structure</b> (click to expand)</summary>

```
retail-analytics-pipeline/
├── sql/              schema, dimensions, fact table and KPI mart
├── notebooks/        data cleaning and machine learning
├── dashboard/        Power BI report
├── data/             source CSV (not included)
├── assets/           diagrams and screenshots used in this README
├── requirements.txt
└── .env.example      database connection template
```

</details>

## Author

**Loubna Saad** · [GitHub](https://github.com/LoubnaSaad) · [LinkedIn](https://linkedin.com/in/loubna-saad-b9bba4279)
