# Project 05: Automated Daily, Weekly & Monthly Omnichannel MIS Email Suite

> **An end-to-end automated Management Information System (MIS) & Daily Growth Report (DGR) delivery pipeline — querying a unified ClickHouse warehouse via Apache Airflow and Python to dispatch timed morning email packs for Own Website (D2C) and Marketplaces to Founders, Category, Growth, Operations, and Finance teams.**

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

---

## Business Challenge

Before automating MIS reporting, omnichannel e-commerce teams lost **80+ analyst hours every month** stitching morning spreadsheets manually:

1. **Delayed & Conflicting Morning Numbers:** Finance, Growth, and Marketplace managers pulled separate CSV exports at different times of morning—leading to `10:30+ AM` delays and mismatched Revenue, Order, and Ad Spend counts during leadership standups.
2. **Zero Target Pacing Visibility:** Teams looked at isolated yesterday sales without comparing against **Month-to-Date (MTD) pro-rata targets** (`Actual % vs. Month Elapsed %`) or **Projected Month-End Run-Rate**, discovering monthly shortfalls too late to course-correct.
3. **Vanity Top-Line vs. True Contribution Margin (`CM1/CM2`):** Platform dashboards celebrated Gross MRP or Ad ROAS without factoring discounts, Payment Gateway pass rates, COD RTOs, sizing returns (`DTO`), and marketing efficiency (`MER` / `TACoS`).
4. **Role Overload:** Founders needed a 5-minute executive summary, whereas Category Analysts needed order-level and `L1–L4` SKU drilldowns. Sending raw multi-megabyte dumps to everyone caused information fatigue.

---

## Solution Overview

Built a **multi-window Airflow + ClickHouse + Python Reporting Engine** that delivers clean, pre-reconciled MIS reports straight to team inboxes across a structured **Daily · Weekly · Monthly** cadence:

### 1. Dependency-Gated Scheduling (`07:00 AM` → `11:00 AM` Daily)
- **Early D2C Morning Flash (`07:00 AM`):** Dispatches **Own Website Yesterday Sales (YSR)** and **Payment Gateway Funnel** health as soon as D2C order and payment syncs finish.
- **Core Operations & D2C MIS (`08:00 AM`):** Sends **Own Website Daily MIS**, **Post-Order Fulfillment / RTO Digest**, and **Affiliate Tracking** to Growth, Operations, and Leadership.
- **Dependency-Gated Marketplace MIS (`11:00 AM`):** Uses Airflow `ExternalTaskSensor` checks to confirm upstream Marketplace A, Marketplace B, Fashion Portals, and Search Traffic loads have succeeded before generating **Platform MIS** and **Overall Brand YSR**.
- **Weekly & Monthly Rollups:** Mondays `09:00 AM` deliver Week-over-Week channel comparisons and budget shift candidates; Month-End (`Day +2`) closes verified **CM1/CM2 profitability**, **Discount %**, **Returns**, and **Next-Month Targets**.

### 2. Standardized Dual-Track MIS Views (Own Website + Marketplaces)
- **Own Website (D2C) MIS:** Combines `Gross MRP`, `Discount %`, `Net Sales (SP)`, `Website Visits`, `Add-to-Cart %`, `Site CVR %`, `AOV`, `New Buyer %`, `Prepaid vs. COD Split`, `Payment Gateway Pass %`, `Blended MER / CAC`, and `Contribution Margin (CM1/CM2)`.
- **Marketplace Channel MIS:** Harmonizes `Marketplace A`, `Marketplace B`, `Fashion Portals`, `Quick-Commerce`, and other portals side-by-side across `Yesterday Sales`, `Last 7 Days (WoW %)`, `MTD Pacing %`, `Ad Spend % of Total Sales (TACoS)`, `Sessions/Impressions`, and `Net Realized Revenue After Returns`.

### 3. Executive Inline Summary + Scoped Raw Drilldowns
- Updates clean structured report templates via Python/SQL (`pygsheets`), renders clean executive visual blocks directly into the morning email body, and automatically generates **role-scoped Drive/CSV drilldown links** (with recipient ACL permissions) for analysts who want SKU-level raw rows.

---

## Sample Daily & Weekly Email MIS Reports (White-Background Vertical A4 Format)

> Built specifically in a **clean white-background vertical A4 tabular email layout (`1840 × 2600` px)** — matching how executive morning MIS digests render inside Gmail/Outlook and mobile inboxes. Zero charts: focuses purely on **Big Headline Numbers (`▲ / ▼` % changes)**, **Yesterday & Till-Date (MTD) Pivot Tables across Sales + Marketing + Inventory**, and **footer links/CSV attachments** directing analysts to detailed BI dashboards. All metrics are **anonymized synthetic benchmarks**.

### 1. Own Website Overview Daily & Trend MIS (D2C Storefront Overview)
Delivers an inbox-ready D2C Website overview matching automated executive mailers: 4 big-number Flash Cards (`Sales`, `Orders/Funnel`, `PG Success`, `Ads & CM2`), inline campaign/Excel links + discount definitions, **A2C/Conversion/Sales 5-Day + 7D Avg + Last Month Avg + Till Yesterday Trend**, **Marketing Summary (`% Visits || Conv` + `Spend || CTR`)**, **Payment Method Share || SR%**, **Category % Rev Share || % Fill Rate**, and a bottom 3-column **Key Insights | How to Read | Attached Excel & BI Links** panel.

<details open>
<summary>Preview: Sample MIS 1 — Own Website Overview Email Digest (Click to collapse)</summary>

<p align="center">
  <img src="./sample_mis_01_own_website_daily_weekly_mis.png" alt="Sample MIS 1: Own Website Overview A4 Email MIS" width="76%" />
</p>

</details>

### 2. All-Platforms Daily & MTD MIS (16 Automated Channels — Website First)
Consolidates **all 16 automated omnichannel platforms**—placing **`1. Own Website (D2C Storefront)` on top**, followed by `Marketplace A (Seller)`, `Marketplace A (Vendor)`, `Marketplace B`, `Fashion Portal (Model 1)`, `Fashion Portal (Model 2)`, `Quick-Commerce (QC 1 + QC 2)`, `MENA Marketplace`, `Kids & Family Portal`, `Beauty Portal 1`, `Beauty Portal 2 (Online + Offline)`, `Fashion Marketplace`, `Partner Rewards App`, `Partner Marketplaces`, `Retail POS (100+ stores)`, and `B2B & GT Distributors`—comparing **`Yesterday`**, **`Day Before` (`DoD %`)**, **`Last 7D Avg`**, **`Last Month Avg`**, **`Sales Till Yesterday (MTD)`**, Paid Media (`ROAS || TACoS`), Stock Cover / Fill Rate, and the bottom **Insights / How to Read / Attached Excel & BI Links** guide.

<details open>
<summary>Preview: Sample MIS 2 — Marketplaces White A4 Tabular Email (Click to collapse)</summary>

<p align="center">
  <img src="./sample_mis_02_marketplace_daily_weekly_mis.png" alt="Sample MIS 2: Marketplaces White A4 Email MIS" width="76%" />
</p>

</details>

---

## Standard MIS Formulas & Decision Cadence

| Metric / Cadence | Definition / Calculation | Purpose |
| :--- | :--- | :--- |
| **MTD Target Pacing %** | `(MTD Actual Revenue / Monthly Target Revenue) × 100` vs. `Days Elapsed %` | Flags underperforming channels mid-month before close |
| **Projected Month-End Close** | `(MTD Actual Revenue / Days Elapsed) × Total Days in Month` | Quantifies expected beat/miss run-rate at current speed |
| **Net Realized Revenue %** | `Net Delivered Sales / Gross Booked Sales` (`after Canc + RTO + DTO`) | Exposes true cash realization per marketplace |
| **CM1 / CM2 Margin** | `CM1 = Net Rev − COGS − Fees − Shipping`; `CM2 = CM1 − Ad Spend` | Ensures scaling orders stay unit-profitable |
| **TACoS / MER** | `Total Ad Spend / Total Channel Sales` (`MER = Total Rev / Ad Spend`) | Guards against paying for existing organic demand |

---

## Tech Stack

| Layer | Technology / Pattern |
| :--- | :--- |
| **Warehouse Truth** | **ClickHouse** (`fct_sales_180d`, `mart_site_daily_funnel`, Marketplace Ad & Traffic Tables) |
| **Orchestration** | **Apache Airflow** (`ExternalTaskSensor` dependency gates + retry & failure alerting) |
| **Automation & Email** | **Python**, SQL (`pandas`), Google Sheets API (`pygsheets`), Drive ACL Attachments & HTML Email Dispatch |
| **Reporting Tiers** | Role-scoped summaries for Leadership, Growth, Marketplaces, Warehouse Ops, and Finance |
