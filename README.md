<div align="center">

<img src="docs/banner.svg" alt="Customer Retention & Analytics Platform: from raw Odoo POS data to retention, CAC and LTV intelligence" width="100%"/>

<br/>

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.0-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Odoo_ERP-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo-POS_Source-714B67?style=for-the-badge&logo=odoo&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-Dashboards-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Deploy-000000?style=for-the-badge&logo=vercel&logoColor=white)

**Designed and built end to end by [Lloyd Mwiti Mugo](https://www.linkedin.com/in/lloyd-mwiti-mugo-94066a243/)**

[Overview](#-overview) · [Architecture](#-architecture) · [Engineering](#-data-engineering-work) · [Analytics](#-analytics-delivered) · [Hard Problems](#-hard-problems-solved) · [KPIs](#-kpi-dictionary) · [Stack](#-technology) · [Contact](#-about-me)

</div>

---

## 🧭 Overview

A multi-branch retailer sells through **22 outlets in 9 regions**: Nairobi, the Coast, Western & Nyanza, the Rift Valley, Central Kenya, the diaspora (Tanzania and Uganda) and an online store. Every sale is rung up on **Odoo POS**: over 400,000 receipt lines since 2025, each with the product, the customer, their phone and the amount paid. But raw ERP tables don't answer the questions management asks:

> *Are customers coming back? Is a new branch winning new customers or just taking them from our other shops? What does a customer cost to acquire, and is that rising? Who has gone quiet and needs a win-back call? What should we bundle?*

This platform answers them. It reads the ERP's PostgreSQL database directly (read-only), cleans and models the data, computes a full suite of retention and unit-economics KPIs, and serves them through a live interactive dashboard with one-click Excel exports that marketing teams act on.

<p align="center"><img src="docs/stats.svg" alt="22 outlets across 9 regions, 6 time granularities, 13 API endpoints, 16 dashboard charts, two-tier caching" width="100%"/></p>

> [!NOTE]
> This is a **portfolio showcase**. The source code and all customer data are private to the business. This repository documents the design, the engineering and the problems solved. **A code walkthrough or live demo is available on request** at [lloydmwiti258@gmail.com](mailto:lloydmwiti258@gmail.com).

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph SRC["🗄️ Source"]
        ODOO[("Odoo ERP<br/>PostgreSQL read replica<br/>POS orders and lines")]
        CRM["CRM call list<br/>customer gender"]
        MKT["Marketing spend<br/>Odoo + legacy sheet"]
    end

    subgraph ENG["⚙️ Data Engineering Layer"]
        EXT["Extract<br/>read-only SQL, month chunks,<br/>retries, incremental refresh"]
        CLN["Clean and conform<br/>KES conversion, UTC to EAT,<br/>refund netting, till mapping"]
        FEAT["Resolve and enrich<br/>phone identity, gender,<br/>first visit, spend allocation"]
        CACHE["Local snapshot<br/>+ two-tier cache"]
    end

    subgraph OUT["📊 Delivery"]
        KPI["KPI engine<br/>retention, cohorts,<br/>CAC, LTV, recency, bundles"]
        API["Flask REST API<br/>13 endpoints, filters"]
        UI["Interactive dashboard<br/>16 Chart.js visuals"]
        EXP["Excel target lists"]
    end

    ODOO --> EXT
    CRM --> FEAT
    MKT --> FEAT
    EXT --> CLN --> FEAT --> CACHE --> KPI --> API --> UI
    API --> EXP

    classDef src fill:#0b2530,stroke:#22d3ee,color:#e2e8f0
    classDef eng fill:#0d3b36,stroke:#34d399,color:#e2e8f0
    classDef out fill:#1a2e05,stroke:#a3e635,color:#f7fee7
    class ODOO,CRM,MKT src
    class EXT,CLN,FEAT,CACHE eng
    class KPI,API,UI,EXP out
```

---

## 🛠 Data Engineering Work

A complete data product, built end to end: ingestion, cleaning, modelling, metric engineering, performance tuning and delivery.

<table>
<tr>
<td width="50%" valign="top">

### 1 · Ingestion from the ERP
The data comes straight from **Odoo's PostgreSQL read replica** through a **read-only** session. The replica is remote and cancels long queries, so the extract runs in **monthly chunks** over one reused connection, with **automatic retries**. A **local snapshot** with **incremental refresh** re-fetches only the last few days, and a weekly full reload picks up edits to older records. If the database is unreachable, the dashboard keeps serving its last good data.

</td>
<td width="50%" valign="top">

### 2 · Cleaning and conforming
- **Currency:** Tanzania and Uganda sales are converted to **KES** using each order's stored exchange rate.
- **Time:** UTC timestamps are shifted to **East Africa Time**.
- **Refunds** are netted against the original sale line.
- **Fees and discounts** are spread across the products on the same receipt.
- **Tills:** POS tills map to shops; flash-sale tills fold into their parent shop, and staff and internal tills are excluded.
- **Organisations** are filtered out so they don't distort consumer metrics.

</td>
</tr>
<tr>
<td valign="top">

### 3 · Modelling and enrichment
A **shop → region dimension** rolls 22 outlets up into 9 business regions. **Phone-number entity resolution** normalises `07…`, `254…` and `+254…` numbers into one ID per customer across all branches. Placeholder numbers shared by many customers fall back to the ERP customer ID. Each customer's **first visit date** is computed once at load time, which makes the new-vs-returning and CAC calculations fast everywhere else.

</td>
<td valign="top">

### 4 · Serving and self-service
A Flask **REST API** with shop, region, granularity and date-range filters returns proper `400`, `404` and `500` responses. Teams can download **Excel target lists** of new, repeat and lapsed customers, and refresh to the latest POS sales in one click.

</td>
</tr>
</table>

### ⚡ Performance engineering

| Technique | What it does |
|:--|:--|
| **Vectorised pre-grouping** | Replaced an **O(n × m)** per-customer dataframe scan with one-pass groupbys and O(1) lookups |
| **Vectorised purchase-cycle maths** | `diff()` with customer-boundary masks instead of Python loops |
| **Transfer-aware extraction** | Profiling showed the query ran in **0.6 s** on the server but took **37 s** over the wire. Lines are now fetched as narrow numeric columns, and customer and product details are fetched once and joined locally |
| **Incremental refresh** | A refresh takes **about 20 s** instead of about 7 minutes, and a restart takes **about 1 s**, served from a local snapshot |
| **Two-tier caching** | Raw-data cache plus a computed-response cache, each with a 30-minute TTL, and a manual refresh endpoint |
| **Lazy loading** | The first page load carries company-wide KPIs only; shop-level detail is computed when a shop is opened |
| **Parallel front-end fetches** | The branch origin analyses load concurrently with `Promise.all` |
| **Payload capping** | Long customer lists are capped (for example, the top 1,000 by recency) so the UI stays responsive |

---

## 📊 Analytics Delivered

| Area | What's analysed | Business question answered |
|:--|:--|:--|
| 🔁 **Retention** | Period-over-period retention at day, week, month, quarter, half-year and year grain | *Are customers coming back?* |
| 🧬 **Cohorts** | Cumulative New vs Returning customers and revenue from a fixed launch date | *Is growth coming from new or loyal customers?* |
| 🛒 **Repeat behaviour** | One-timers vs repeaters, lifespan, average purchase cycle | *How often do people come back, and how long do they stay?* |
| 💰 **Unit economics** | CAC, LTV proxy, and growth in repeat customers, spend, lifespan, CAC and LTV | *Is marketing spend efficient, and is it improving?* |
| 🌍 **Regional and shop** | Region totals built from shop figures, top shops per region, per-shop monthly trends | *Where is the business strongest and weakest?* |
| 🧭 **Branch origin** | For each new branch (KTDA, Kisii, Busia, Rongai, Website, Rejects): genuinely new customers vs customers moved from other shops, by source shop | *Is expansion growing the customer base, or just moving it around?* |
| ⏰ **Recency** | Monthly, Quarterly, Semi-Annual, Annual and Inactive (>1yr) brackets, with exportable lists | *Who should we win back, right now?* |
| 🎁 **Basket analysis** | Product-pair co-occurrence mining with gender split, filterable by shop, region and period | *What should we bundle, and for whom?* |
| 👥 **Segmentation** | Gender performance, top 10 products by revenue, average price and revenue per sale | *Who buys what?* |

---

## 🧩 Hard Problems Solved

| Challenge | What I did |
|:--|:--|
| 🧾 **Inflated repeat rates** | A customer buying three items in one visit shows up as three transactions. I defined a **visit as a unique customer-day**, so repeat rates measure real return visits, not basket size. |
| 🏪 **Is a new branch really growing the business?** | I built a reusable classifier that splits each branch's customers into **branch-only (new)** and **cross-shop (existing)** customers. It traces which shop each existing customer came from and how much revenue each source shop contributes. |
| ➕ **Drill-downs that didn't add up** | Region figures computed independently didn't match the sum of their shops. I now **build region totals from shop-level figures**, so every drill-down reconciles exactly. |
| 🐢 **A slow, remote read replica** | Long queries were cancelled and a full load took 10 minutes. Monthly chunks, retries, narrow numeric fetches and an **incremental snapshot** make routine refreshes take about 20 s. |
| 🔁 **Refunds and fees hiding in the totals** | Refunds are separate negative lines; delivery fees and discounts are separate service lines. Refunds are **netted against the original sale** and fees and discounts are spread across the receipt's products, so revenue **reconciles with Odoo's order totals to within 0.002%**. |
| 💱 **Three currencies, one timezone trap** | Tanzania and Uganda record TZS and UGX, converted with each order's stored rate. Odoo stores UTC, so without the shift to East Africa Time, evening sales land on the wrong day. |
| ⚧ **Gender missing for 76% of customers** | Gender is filled from the customer record, then the CRM call list (matched by phone), then first-name inference. A name is only used with at least 20 examples and 90% agreement, which scored **99.3% accuracy** on a holdout test. Coverage rose from **24% to 86%**, and every customer's source is recorded. |
| 📒 **Gaps in marketing spend** | Odoo had full marketing records only up to 2025. Odoo is used for every month it records in full, and the legacy sheet fills the gaps. Each month's spend is spread across that month's sales by revenue share, so the budget **reconciles exactly**. |
| 📞 **Placeholder phone numbers** | Some numbers are shared by 80+ customers (e.g. a shop's own line). They are detected and replaced with the ERP customer ID, so they don't merge strangers into one "loyal" customer. |
| 🏢 **B2B noise** | Organisation purchases distorted consumer metrics, so they're excluded at the ingestion layer. |
| 🐢 **Slow branch analysis** | The first version scanned the whole dataset once per customer. Rewriting it as vectorised pre-grouping made it practical on the full dataset. |
| 🔄 **Migrating the source without breaking the KPIs** | The ERP loader produces the exact schema the dashboard was built on, so moving from a shared sheet to the database changed no KPI logic. The sheet remains available as a fallback. |
| 🔐 **Credential hygiene** | All secrets moved to environment variables, helper scripts were refactored off hard-coded key paths, and version control excludes keys, `.env` and customer exports. |

---

## 📐 KPI Dictionary

| KPI | Definition |
|:--|:--|
| **Visit** | A unique *(customer, calendar day)* pair |
| **Repeat customer** | More than one distinct visit day in the period |
| **Repeat rate** | Repeat customers ÷ unique customers · *target 20–30%* |
| **Retention rate** | Customers active in both *t* and *t−1* ÷ customers in *t−1* · *target 15–20%* |
| **Repeat revenue %** | Revenue from repeat customers ÷ total revenue |
| **Avg lifespan** | Mean days between first and last purchase (customers with a lifespan above zero) |
| **Avg purchase cycle** | Mean of each customer's average days between consecutive purchases |
| **New customer** | A customer whose first purchase ever falls in the period |
| **CAC** | Marketing expense ÷ new customers |
| **LTV (proxy)** | Period revenue ÷ active customers |
| **Recency bracket** | Days since last visit: <30 · <90 · <180 · <365 · ≥365 |

Every KPI is checked against its business target band and shown with a ✓ / ✗ status on the dashboard.

---

## 🧰 Technology

| Layer | Tools |
|:--|:--|
| **Source** | Odoo ERP on PostgreSQL (read replica), CRM call list, marketing spend |
| **Ingestion** | Python, `psycopg` 3 (read-only, retries), local snapshot with incremental refresh; `gspread` for the legacy sheet |
| **Transformation** | pandas, NumPy, `itertools`, `collections` |
| **Serving** | Flask, Jinja2, JSON REST APIs, Gunicorn |
| **Visualisation** | Chart.js (bar, line, doughnut, pie, radar), responsive dashboard UI |
| **Reporting** | Excel exports through `openpyxl` and `XlsxWriter` |
| **Config and security** | `python-dotenv`, environment-based secrets |
| **Deployment** | Vercel (serverless Python) |

---

## ✅ How I Validate Data

- **Mock-data unit checks.** Small hand-built datasets with known answers test retention, CAC and LTV growth, marketing attribution, bundle mining and branch-origin classification before anything touches live data.
- **Reconciliation against the ERP.** Dashboard revenue matches Odoo's net order totals to within **0.002%**, and allocated marketing spend matches the budget exactly, month by month.
- **Reconciliation by construction.** Region totals are built from shop figures, and branch new/existing revenue adds back up to the branch total.
- **Holdout testing of enrichment.** First-name gender inference was scored on customers whose gender was hidden: 99.3% accurate.
- **Data profiling first.** Before building anything, I profiled the ERP: phone formats, gender coverage, currencies, refund lines, fee lines, till names, timestamp timezone and query plans.
- **Endpoint checks.** API smoke tests confirm payload shape and status codes.

---

## 🎓 Skills Demonstrated

<p>
<img src="https://img.shields.io/badge/ETL_Pipelines-0d3b36?style=flat-square" alt="ETL Pipelines"/>
<img src="https://img.shields.io/badge/PostgreSQL_%2F_ERP_Extraction-0d3b36?style=flat-square" alt="PostgreSQL / ERP Extraction"/>
<img src="https://img.shields.io/badge/Incremental_Loading-0d3b36?style=flat-square" alt="Incremental Loading"/>
<img src="https://img.shields.io/badge/Data_Reconciliation-0d3b36?style=flat-square" alt="Data Reconciliation"/>
<img src="https://img.shields.io/badge/Data_Cleaning-0d3b36?style=flat-square" alt="Data Cleaning"/>
<img src="https://img.shields.io/badge/Dimensional_Modelling-0d3b36?style=flat-square" alt="Dimensional Modelling"/>
<img src="https://img.shields.io/badge/Entity_Resolution-0d3b36?style=flat-square" alt="Entity Resolution"/>
<img src="https://img.shields.io/badge/Feature_Engineering-0d3b36?style=flat-square" alt="Feature Engineering"/>
<img src="https://img.shields.io/badge/Performance_Tuning-0d3b36?style=flat-square" alt="Performance Tuning"/>
<img src="https://img.shields.io/badge/Caching-0d3b36?style=flat-square" alt="Caching"/>
<img src="https://img.shields.io/badge/Retention_%26_Cohort_Analysis-0b2530?style=flat-square" alt="Retention and Cohort Analysis"/>
<img src="https://img.shields.io/badge/CAC_%2F_LTV-0b2530?style=flat-square" alt="CAC / LTV"/>
<img src="https://img.shields.io/badge/RFM_Segmentation-0b2530?style=flat-square" alt="RFM Segmentation"/>
<img src="https://img.shields.io/badge/Market_Basket_Analysis-0b2530?style=flat-square" alt="Market Basket Analysis"/>
<img src="https://img.shields.io/badge/KPI_Design-0b2530?style=flat-square" alt="KPI Design"/>
<img src="https://img.shields.io/badge/Dashboard_Design-1a2e05?style=flat-square" alt="Dashboard Design"/>
<img src="https://img.shields.io/badge/REST_APIs-1a2e05?style=flat-square" alt="REST APIs"/>
<img src="https://img.shields.io/badge/Data_Storytelling-1a2e05?style=flat-square" alt="Data Storytelling"/>
<img src="https://img.shields.io/badge/Stakeholder_Reporting-1a2e05?style=flat-square" alt="Stakeholder Reporting"/>
</p>

---

## 👤 About Me

<div align="center">

### Lloyd Mwiti Mugo
**Data Analyst · Data Engineer · BI Developer**

*I turn scattered business data into pipelines, KPIs and dashboards that leaders actually use.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lloyd-mwiti-mugo-94066a243/)
[![Email](https://img.shields.io/badge/Email-lloydmwiti258%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lloydmwiti258@gmail.com)
[![GitHub](https://img.shields.io/badge/More_Projects-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/lloydmwiti258-dev)

*Open to conversations about data analytics, data engineering and building data products.*

</div>
