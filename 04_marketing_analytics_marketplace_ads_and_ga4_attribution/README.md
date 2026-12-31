# Project 04: Unified Marketplace Ad Analytics, GA4 BigQuery Funnels & Attribution BI

> **An end-to-end omnichannel Marketing & Growth Intelligence platform unifying Marketplace Retail Media (`Marketplace Search/Sponsored Ads`, `Display & PLA`, `Quick-Commerce`) with Own-Website Performance Media (`Meta Ads`, `Google Ads`, `Affiliates`), Raw `GA4 BigQuery` event funnels, and 30-day First-Touch vs. Last-Click Attribution.**

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

---

## Business Challenge

Consumer brands running both **Marketplace Retail Media** and **Direct-to-Consumer (D2C) Paid Acquisition** struggle with four chronic blind spots:

1. **Fragmented Marketplace Ad Schemas & Attribution Windows:** Every marketplace reports differently—Amazon splits `Sponsored Products (7d)`, `Sponsored Brands (14d)`, `Sponsored Display (14d)`, and `DSP`; Flipkart splits `PLA` vs. `PCA` and `Direct` vs. `Indirect` sales; Myntra reports `Style-ID PLA` vs. `Card Performance`. Teams cannot compare blended **ROAS**, **CPC**, or **Paid vs. Organic incrementality** in one view.
2. **Broken Marketplace SKU Joins:** Ad portals report by `ASIN`, `FSN`, or `Style ID` rather than internal ERP SKUs, preventing category managers from linking ad spend to product margins (`L1–L4`) and live warehouse stock.
3. **Browser Pixel Drop-Off & Last-Click Bias on Own Website:** Standard ad-manager pixels miss conversions due to iOS/cookie loss and give all credit to the last click (`Direct` / `Brand Search`), causing growth teams to mistakenly starve top-of-funnel discovery campaigns (`Paid Social` prospecting).
4. **Blind Funnel & Low-Stock Ad Waste:** Without unnesting raw **GA4 BigQuery** events (`view_item → add_to_cart → begin_checkout → initiate_payment → purchase`) and linking ad spend to warehouse days-left, teams waste budget sending paid clicks to high-bounce pages or nearly empty SKUs.

---

## Solution Overview

Engineered a two-pillar **ClickHouse + BigQuery + Airflow** marketing data platform combining automated marketplace ad ingestion with GA4 event-level attribution:

### Pillar 1: Marketplace Retail Media & Inventory-Guarded Ad Analytics
- **Cross-Platform Schema Harmonization (`vw_ads_harmonized` & `mart_ads_sku_roas`):** Standardizes impressions, clicks, ad spend, direct/indirect conversions, and revenue across Marketplace A (`SP`, `SB`, `DSP`), Marketplace B (`PLA`, `PCA`, `Search Traffic`), Fashion Portals (`PLA`, `Card Ads`), and Quick-Commerce.
- **ID-to-SKU Resolution:** Maps `ASIN → SKU`, `FSN → SKU`, and `Style_ID → SKU` onto the master product catalog (`Category L1–L4`, `Pack`, `Color`) so analysts drill down from platform spend to exact SKU ROI.
- **Paid vs. True Free Organic Split:** Reconciles ad-attributed sales against total OMS channel revenue (`fct_omnichannel_sales`) to surface **Ad % of Total Sales (TACoS)** and spot organic cannibalization.
- **Ad-to-Stock Guardrail:** Crosses active ad spend against live inventory days-of-cover to trigger automated pause recommendations whenever promoted SKUs dip below `<10 days` stock or lose core `M/L/XL` sizes.

### Pillar 2: Own-Website GA4 BigQuery Funnels, Realtime Sync & 30-Day Attribution
- **GA4 BigQuery Event Unnesting:** Queries raw `events_*` nested `event_params` by `user_pseudo_id` and `ga_session_id` (`entrance = 1`) to build exact step-by-step shopping funnels (`Page View → Product View → Add to Cart → Begin Checkout → Payment → Purchase`).
- **Scheduled Daily + Intraday Micro-Batch Syncs:** Combines daily **GA4 Data API** extracts (`07:30 / 08:30 IST`) with intraday **BigQuery -> S3 Parquet -> ClickHouse** pipelines (`3x/day`) and seamless **GA3-to-GA4 historical continuity views**.
- **30-Day Lookback Attribution (`LEAD` Window):** Tracks user-level touchpoints over a rolling **30-day** attribution window, labeling organic gaps exceeding 30 days as `Direct/Organic` so growth teams fairly compare **30-Day First-Touch** discovery against **Last-Click** closing channels.
- **D2C Marketing Overtime (`mart_d2c_overtime_mer`):** Merges Paid Social Ads, Search Ads, Affiliate commissions (`commission % × net revenue`), GA4 sessions, cart events, and real OMS UTM orders (`New vs. Repeat Buyer CAC`, `AOV`, `MER`).

---

## Sample Marketing & GA4 Dashboards

> All metrics shown below are **anonymized synthetic benchmarks** designed to be intuitive for both technical teams and non-technical leadership.

### 1. Marketplace & Paid Ads Overview — Spend, Return (ROAS), Paid vs. Organic & Stock Waste Check
Unifies marketplace and D2C paid media into one simple view: compares spend vs. ad revenue across platforms, reveals what % of sales come free (organic) vs. paid, highlights winning vs. money-losing categories against a `3.5x` return benchmark, and flags wasted ad spend on low-stock SKUs.

<details open>
<summary>Preview: Sample Dashboard 1 — Marketplace &amp; Paid Ads Overview (Click to collapse)</summary>

<p align="center">
  <img src="./sample_marketing_01_marketplace_ads_roi_overview.png" alt="Marketing Dashboard 1: Marketplace &amp; Paid Ads Overview" width="100%" />
</p>

</details>

### 2. Own Website GA4 User Funnel, First-Touch vs. Last-Click Attribution & MER Pacing
Pinpoints where website visitors drop off between landing page, product view (`14.2%` to cart), checkout, and payment; contrasts **30-Day First-Touch** vs. **Last-Click** revenue credit across Paid Social, Paid Search, Organic, and Direct; monitors daily **MER** scaling stability; and audits landing-page bounce/conversion rates.

<details open>
<summary>Preview: Sample Dashboard 2 — GA4 Funnel &amp; Multi-Touch Attribution (Click to collapse)</summary>

<p align="center">
  <img src="./sample_marketing_02_ga4_funnel_and_attribution.png" alt="Marketing Dashboard 2: Website GA4 Funnel &amp; Attribution" width="100%" />
</p>

</details>

---

## Core Marketing Metrics Dictionary

| Metric | Formula | Decision Supported |
| :--- | :--- | :--- |
| **ROAS (Return on Ad Spend)** | `Ad-Attributed Revenue / Ad Spend` | Evaluates direct campaign & keyword efficiency |
| **TACoS (Total Ad % of Sales)** | `Ad Spend / Total Channel Revenue (Paid + Organic)` | Ensures paid ads lift total channel velocity rather than cannibalizing organic rank |
| **MER (Marketing Efficiency Ratio)** | `Total Website Revenue / Total Site Ad Spend` | Executive north-star Efficiency check immune to browser cookie loss |
| **CAC (New Buyer Acquisition Cost)** | `Total D2C Ad Spend / New First-Time Orders` | Governs paid prospecting scale relative to Customer LTV |
| **30-Day First-Touch Attribution** | Credits first non-direct campaign (`<=30d` before purchase via `user_pseudo_id`) | Protects upper-funnel prospecting (Meta/Video) from premature cuts |
| **Step Funnel CVR** | `view_item → add_to_cart → begin_checkout → purchase` | Pinpoints UX friction on product detail pages vs. payment gateways |

---

## Tech Stack

| Layer | Technology / Pattern |
| :--- | :--- |
| **Web Analytics & Event Lake** | **Google BigQuery** (`events_*` unnesting), **GA4 Data API**, S3 Parquet.gz Staging |
| **Analytical Warehouse** | **ClickHouse** (`LIVE VIEW` / Materialized Views, GA3+GA4 historical union views) |
| **Orchestration** | **Apache Airflow** (Ad Portal DAGs + GA4 Daily & Intraday syncs + SQL Attribution DAGs) |
| **BI & Reporting** | **Apache Superset / Grafana** (Platform Marketing, External Media, GA4 Funnel & UTM Revenue views) |
