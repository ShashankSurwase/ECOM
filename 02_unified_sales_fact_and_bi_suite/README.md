# Unified Omnichannel Sales Fact, Order-Level Mart & BI Suite

> End-to-end **Analytics Engineering & Unified Sales Dataset** unifying Marketplace, D2C Website/App, Retail POS, General Trade, and WMS feeds on an **hourly incremental schedule (`10 * * * *`)** into a **ClickHouse Unified Sales Fact** (`fct_omnichannel_sales`), an **Order-Level Live View** (`mart_order_level_aov`), and a **180-Day Reporting Slice** (`mart_sales_slice_180d`)—serving as the shared dataset powering **Sales, Marketing, Operations, Inventory & Retention BI dashboards** and **daily/weekly email MIS reports**.

**Problem & Objective:** In multi-channel e-commerce, gathering daily and hourly sales reports across marketplaces, D2C websites, retail POS, and WMS into one place is challenging—and combo packs, inconsistent schemas, and missing geo/SKU mappings lead to inaccurate item-level revenue and conflicting team metrics. The objective was to build an **hourly-updated Single Source of Truth** that maps all channels, breaks combo packs down to **child-SKU single-item revenue**, and serves as one standardized sales dataset across **Sales, Marketing, Operations, Inventory, Finance & Retention BI** and **daily/weekly MIS reports** so every business team works from the same numbers.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **Hourly Incremental Refresh (`10 * * * *`)** | 5–7 day lookback updates only changed/new orders—zero full-table rebuilds |
| **Unified Channel Views + Fact** | Marketplaces (`UNION ALL`) + D2C (`JOIN`) + Retail/GT/WMS → **129-col fact table** |
| **Line & Order Granularity** | Line-item SKU fact + Order-level AOV/price-band view + 180-day indexed hot view |
| **Cross-Team BI Sales Dataset** | Shared source dataset for Sales, Marketing, Operations, Inventory & Retention BI |
| **Automated Daily / Weekly MIS** | Zero-touch `8 AM · 11 AM · 6 PM` executive & ops email digests |

**Keywords:** `ClickHouse` `Apache Airflow` `Analytics Engineering` `Incremental ETL` `Dimensional Modeling` `Apache Superset` `Automated MIS` `SQL` `Python`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

1. **Raw Platform Tables → Channel Sales Views:**
   * **`vw_marketplace_orders`:** Unions Marketplace A (Seller & Vendor), Marketplace B, Fashion Portals, and OMS-Synced Marketplaces into one standardized SKU, SP, MRP, status, and return schema.
   * **`vw_d2c_storefront_live`:** Joins D2C order-lines, order headers, customer profiles, payment gateway status, UTM tags, coupons, and device/OS metadata.
   * **`vw_offline_pos_gt_sales`:** Brings 100+ EBO retail POS stores and 100+ General Trade distributors directly into the consolidation layer.
2. **Consolidated Sales Stage (Hourly `10 * * * *`):**
   * An hourly Airflow DAG runs a 5–7 day incremental delta (`truncate → delete matching order_no → atomic insert`), unions all 4 channels (`Marketplace + D2C + Retail POS + GT`), applies unified status mapping & opt-in consent, and pre-computes **Order Rank (`New/Repeat`)** and **UTM Channel Attribution**.
3. **Dimensional Enrichment & Analytical Fact Layer:**
   * Joins Product Master (`L1–L6` hierarchy), Combo Child-SKU splits (`child_qty / pack`), Pincode Geo (`City/Zone/Tier`), OMS status overrides, legacy MRP fallback, and cohort offsets to produce **`fct_omnichannel_sales`**, **`mart_order_level_aov`** (order-level AOV & price bands), and **`mart_sales_slice_180d`**.
4. **Cross-Team BI Dataset & Automated Daily / Weekly MIS:**
   * Serves as the single shared sales dataset for **Superset & BI dashboards** across **Sales, Marketing, Operations, Inventory, Returns/CX, Geo, Pricing & Retention**, and drives scheduled **8 AM / 11 AM / 6 PM** Daily MIS, Yesterday Sales (YSR), Post-Order, EDD, DC Outbound, and Weekly Executive digests.

---

## Sample Sales Dashboards Powered by `fct_omnichannel_sales`

> Representative **Sales-only BI views** (built with synthetic showcase numbers across Apparel, Beauty & FMCG) demonstrating how `fct_omnichannel_sales`, `mart_order_level_aov`, and `mart_sales_slice_180d` power executive, merchandising, and channel analytics:

- **1. Executive Sales Overview & Pacing (`sample_sales_01_executive_overview.png`):** Gross MRP → Gross SP → Cancelled → Returns → Net Realized waterfall, daily SP Revenue vs. Target DRR (`₹60L/d`) & Discount % trend, intraday Hourly Order Pacing (`-1d` / `-7d`), Platform Share & DRR (`Own Website`, `Marketplace A (Seller vs. Vendor)`, `Fashion Portal`, `Marketplace B`, `Retail POS & GT`), and New vs. Repeat (`order_rank`) & Prepaid vs. COD realization.
- **2. Category, Price Banding, Geo & Marketplace Returns (`sample_sales_02_category_channel_priceband.png`):** Category Growth vs. Discount % 2×2 Quadrant matrix, `mart_order_level_aov` Price-Banding heatmap (`₹0–499` to `₹2,000+`), Category Daily Run Rate (`Rev DRR` & `Items/day`), India Geo Sales Map (`Metro / Tier-2 / Tier-3` & Zones), and Marketplace vs. Own Website Return & Net Realization (`Cancel %`, `RTO %`, `DTO %`, `Net %`).

<details><summary>Preview Sample Sales Dashboards (2 Clean PNG Views)</summary>

![01 Executive Sales Overview and Pacing](sample_sales_01_executive_overview.png)
![02 Category, Price Banding, Geography and Returns](sample_sales_02_category_channel_priceband.png)

</details>

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Warehouse & Modeling** | ClickHouse (`MergeTree`, Live Views, window functions, indexed reporting slices) |
| **Orchestration** | Apache Airflow (`10 * * * *` hourly incremental DAG + monthly historical backfill) |
| **BI & Email Reporting** | Apache Superset (Sales, Marketing, Ops, Inventory & Retention BI), Python HTML/Excel MIS mailers (`8 AM · 11 AM · 6 PM`) |

---

## Showcase Extensions & Recommended Enhancements

- **Pre-Aggregated `AggregatingMergeTree` Rollup Marts:** Daily `channel × category × zone` summary tables for sub-second dashboard rendering.
- **Post-ETL Metric Parity & Zero-Row Circuit Breakers:** Automated row-count and revenue reconciliation checks before refreshing BI views or dispatching 8 AM MIS emails.

---

## Business Benefits

| Area | Outcome |
|---|---|
| **One Source of Truth** | Eliminates conflicting revenue/return figures across Sales, Marketing, Ops, Inventory BI and MIS |
| **Hourly Freshness** | Incremental 5–7 day lookback captures late deliveries, cancellations, and returns automatically |
| **Zero Manual MIS Effort** | Replaces manual spreadsheet stitching with automated morning & evening executive digests |

---
*Confidential multi-channel implementation anonymized for portfolio & GitHub showcase.*
