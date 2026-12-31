# Project 03: Unified Inventory Fact, True In-Stock ADS & Multi-Org Supply Chain BI

> **An end-to-end omnichannel inventory intelligence platform built on ClickHouse and Apache Airflow — unifying 9+ warehouse, marketplace, quick-commerce, retail POS, and general-trade (GT) distributor feeds into a single 92-column SKU × Facility truth table that powers automated 07:00 AM daily replenishment, size-set brokenness alerts, and 5 role-scoped BI portals.**

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

---

## Business Challenge

Scaling an omnichannel consumer brand across **Central Warehouses (E-Com & Retail)**, **Marketplaces (Marketplace FCs (FBA / FBF / Dropship / Partner Hubs))**, **Quick-Commerce Darkstores**, **100+ Physical Retail POS Stores**, and **General Trade (GT) Distributors** creates severe inventory blind spots:

1. **Fragmented Stock & Siloed ERP Exports:** Inventory sits across 7+ incompatible schemas (WMS snapshots, marketplace settlement/FC reports, POS store stock, and distributor closing balances), preventing buyers from seeing true network-wide Days of Health (DOH).
2. **Phantom Slow-Mover Bias in Naive ADS:** Dividing `90-day sales ÷ 90` understates velocity for high-demand hero SKUs that stocked out mid-quarter (e.g., 1,200 units sold over 30 in-stock days appears as `13.3/day` instead of `40.0/day`), triggering chronic under-ordering.
3. **"Hidden Brokenness" on Apparel & Sized Catalogs:** A style-color option showing 500 total units on hand and `68d DOH` can still suffer zero conversion if core sizes (`M`, `L`, `XL`) are stocked out while tail sizes (`XS`, `XXL`) sit bloated.
4. **Cross-Tenant Data Leaks in Store & Distributor Reporting:** Retail store managers and GT distributors need daily replenishment and over-age alerts without seeing competing stores' or distributors' stock positions.

---

## Solution Overview

Built a **daily automated ClickHouse inventory lakehouse (`06:30 IST` orchestration → `07:00 IST` BI standup)** centered around three core modeling layers:

### 1. True In-Stock Velocity & Multi-Window Engine
- **In-Stock ADS (`True ADS`):** Computes `SUM(order_qty) / COUNT(days SKU was actually in stock)` over `90d`, `30d`, `7d`, and `MTD` windows—scaling combo/multipack sales down to child-SKU unit consumption so vendor POs reflect real uncapped demand.
- **Channel & Global ADS Comparison:** Tracks velocity across 9 channels (`36 platform-ADS columns`) so supply chain planners spot `7d > 30d` demand spikes on Quick-Commerce early or detect channel-specific slowdowns.
- **NOOS / Core / Snail / Non-Selling Classification:** Combines sales-velocity tiers with **Revenue Quartiles (`G1–G4`)** to separate high-turn cash generators from slow-moving capital traps (`Holding Value @ COGS`).

### 2. Days of Health (DOH), Size-Set Fill Rate & Broken Option Forecasting
- **Actionable DOH Bucketing:** Segments every `SKU × Facility` into `OOS (0d)`, `a) 0–30d Critical`, `b) 31–90d Healthy`, `c) 91–120d Watch`, `d) 121–200d Excess`, and `e) 200+d Over-Aged`, highlighting capital locked above the **120-day excess threshold**.
- **Size-Set Fill Rate (`M/L/XL > 5 units`):** Scores each `Style × Color` option (`100%`, `66.7%`, `33.3%`, `0%`) and flags **Main Broken** (`M/L/XL OOS`) vs. **All Broken** (`XS–XXL OOS`) across **Current**, **Next 30D**, and **Next 90D** horizons after netting scheduled **PO Inwards**.
- **Platform Topseller Guardrails:** Identifies high-priority SKUs via cumulative revenue cutoffs (`<=45%` for Marketplaces/Website, `<=55%` for Quick-Commerce/Rewards, `<=80%` for Retail POS) to prevent Buy Box and search-rank decay.

### 3. Unified 92-Column Fact, Pre-PO Replenishment, Store Distribution & 5-Org RBAC
- **Unified Inventory Fact (`SKU × Facility × Sub-Facility`):** Integrates Closing Stock, Open Purchase Orders (`0–30D` & `31–90D` inwards), COGS & MRP valuation, Pending Putaway/Transfers, Style Class (`G1–G4`), and Live/Dropped catalog status.
- **NOOS Manufacturer Pre-PO & Lead-Time ROP Planning:** Models `70-day` factory production + transit + safety Reorder Point triggers across `M+1..M+3` so Always-In-Stock core styles lock factory capacity early, paired with explicit **5-Tier SKU Movement Binning** (`Consistent`, `Average Selling`, `Slow Moving`, `Out of Stock`, `Non-Selling`).
- **Store-Wise & Marketplace Regional Rebalancing:** Audits DOH distribution across **100+ Retail POS stores** (`<15d starved` vs. `>110d overstocked`) and **Marketplace Regional FCs** (`Stock % − Sales %`) to execute inter-node transfers before placing redundant vendor POs.
- **General Trade (GT) 45-Day Burn Pipeline:** Dedicated distributor pipeline running on a `45-day` secondary burn cycle mapped via barcode SKUs and GT zones.
- **5 Role-Scoped BI Portals:** Serves **1) Executive Overview**, **2) E-Com & Marketplaces**, **3) Retail Warehouse**, **4) Store POS Managers**, and **5) GT Zone Distributors** with email-to-store/zone row-level isolation.

---

## Sample Supply Chain & Inventory Dashboards

> All metrics shown below are **anonymized synthetic benchmarks** across **Apparel, Beauty, and FMCG** catalogs demonstrating the production analytical views.

### 1. Company Inventory Overview — Stock Health, True Demand Speed & Stock Age
Gives both business leaders and supply chain teams an instant snapshot of total stock (`Cost vs. Retail Value`), why simple 90-day averages underestimate out-of-stock winners, how long current stock will last (`<30d` urgent up to `7+ months` dead cash), where stock sits across 9 locations, 5 clear product groups, and `7d vs. 30d` sales momentum.

<details open>
<summary>Preview: Sample Dashboard 1 — Company Inventory Overview (Click to collapse)</summary>

<p align="center">
  <img src="./sample_inventory_01_stock_doh_overview.png" alt="Inventory Dashboard 1: Company Inventory Overview" width="100%" />
</p>

</details>

### 2. Size Availability, Best-Sellers & Incoming Orders
Catches "hidden" size stockouts where `XS/XXL` units stay full while core `M, L, XL` sizes are sold out, forecasts how incoming supplier shipments prevent size breaks over the next 90 days, checks best-seller availability per sales channel, highlights category budget imbalances, and isolates daily morning views across 5 role-based team portals.

<details open>
<summary>Preview: Sample Dashboard 2 — Size Availability, Best-Sellers &amp; Incoming Orders (Click to collapse)</summary>

<p align="center">
  <img src="./sample_inventory_02_size_fillrate_po_replenishment.png" alt="Inventory Dashboard 2: Size Availability &amp; Incoming Orders" width="100%" />
</p>

</details>

### 3. Advance Factory Booking, Store Balance & Product Groups
Shows how much stock must be booked early with factories across the next 3 months (`70-day make + transit + safety buffer`) so top winners stay continuously in stock, segments products into 5 simple action buckets, spots overloaded vs. starved locations across **104 Retail Stores** and **Online Hubs**, and compares supplier production speed & on-time track records.

<details open>
<summary>Preview: Sample Dashboard 3 — Advance Factory Booking &amp; Store Balancing (Click to collapse)</summary>

<p align="center">
  <img src="./sample_inventory_03_prepo_forecast_store_distribution.png" alt="Inventory Dashboard 3: Advance Factory Booking &amp; Store Balancing" width="100%" />
</p>

</details>

---

## Architecture & Daily Orchestration Flow

1. **6-Source Parallel Ingestion (`06:30 IST`):** Airflow triggers parallel extracts across WMS Hubs (`E-Com WH`, `Retail WH`), Marketplaces (`Marketplace A`, `Marketplace B`, `Fashion Portals`), Quick-Commerce (`Darkstores`), and Physical POS (`100+ stores`) alongside the parallel **45-Day GT Distributor** pipeline and **PO Metadata / NOOS Catalog** syncs.
2. **Staging & Financial Enrichment:** Standardizes SKU + facility keys, explodes combo/multipack quantities into child-unit demand, joins **COGS & Product Master** (`L1–L4` taxonomy, MRP, style/color/size), and calculates 90-day burn metrics.
3. **Analytical Fact & Parent Option Rollups:** Materializes the **92-column `SKU × Facility` Fact Table**, computes **36 Platform-ADS columns**, assigns **Topseller (`45%/55%/80%`)** and **Fill-Rate (`M/L/XL > 5`)** flags, and builds aggregated **Parent/Option** views.
4. **Role-Scoped BI Serving (`07:00 IST`):** Five isolated BI organizations query pre-materialized ClickHouse views guarded by a dynamic email-to-facility/zone mapping table—eliminating ad-hoc SQL waits during morning replenishment standups.

---

## Tech Stack

| Layer | Technology / Pattern |
| :--- | :--- |
| **Analytical Warehouse** | **ClickHouse** (`ReplacingMergeTree` / pre-materialized analytical tables, partitioned daily snapshots) |
| **Orchestration** | **Apache Airflow** (3-branch parallel DAGs at `06:30 IST` daily with SLA monitoring) |
| **Data Modeling & SQL** | Window-function Cumulative Revenue Quartiles (`G1–G4`), True In-Stock Denominators, Child-SKU BOM Expansion, Option-Level Size Grids |
| **BI & Access Control** | **5-Org BI Portals (Grafana / Superset)** backed by Email & Store Row-Level Security (RBAC) |
