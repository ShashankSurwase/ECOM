# Automated Omnichannel Data Engineering & S3-to-ClickHouse Platform

> Pure Data Engineering & Automation platform unifying **31+ omnichannel ecommerce sources** via **Python, Apache Airflow, Playwright/Selenium OTP bots, and `systemd` FastAPI webhooks** into an **AWS S3 (`raw/` → `cleaned/*.parquet`) → ClickHouse** lakehouse with **Grafana lag monitoring** and **< 10:00 AM daily + 1-hour own-website freshness SLAs**.

**Problem & Objective:** Ops and analytics teams spent **2–3+ hours daily** manually logging into marketplace/ad portals (Marketplace A, Marketplace B, Fashion Portals, Quick-Commerce), clearing 2FA email-OTP prompts, waiting for scheduled reports, and chasing store/ops teams for files—delaying morning reviews past 10:00 AM while own-website data remained stale. The objective was to automate end-to-end ingestion into a standardized **AWS S3 → ClickHouse** warehouse so **every morning before 10:00 AM**, yesterday's marketplace/ads/GA4 data and **last-1-hour own-website data** are ready with zero manual effort or team dependency.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **31+ Sources Unified** | Marketplaces, Q-Comm, D2C Websites, Webhooks, WMS, Logistics, POS, GT & ERP |
| **Daily Morning SLA (< 10:00 AM)** | Marketplace, Ads & GA4 DAGs complete **before 10:00 AM IST** daily |
| **Own-Website Freshness (< 1 Hr)** | Hourly D2C/WMS syncs + **7 `systemd` FastAPI webhooks** (10k rows / 10s flush) |
| **Unattended OTP & Ad Bots** | **Gmail API / IMAP** clears 2FA OTPs, email report links & 2-phase scheduled ads |
| **Standardized S3 Lakehouse** | `s3://<bucket>/lakehouse/<platform>/<dataset>/{raw,cleaned}/` Parquet |
| **Zero Team Dependency** | Store masters, SKU maps & lag SLAs synced automatically via **Google Sheets & Drive** |

**Keywords:** `Python` `Apache Airflow` `AWS S3` `Parquet` `ClickHouse` `Playwright` `Selenium` `Gmail IMAP OTP` `FastAPI Webhooks` `Paramiko SFTP` `Google Sheets & Drive` `Grafana`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

1. **Omnichannel Data Sources & Report Categories (31+ Sources):**
   * *Marketplaces & Quick-Commerce:* Marketplace A (Seller & Vendor), Marketplace B, Fashion & Beauty Portals, MENA Marketplaces, and Quick-Commerce 1–3.
   * *D2C Websites, Webhooks & Paid Analytics:* Headless D2C SFTP, D2C Storefront DB, Storefront REST API, **7 real-time webhooks** (orders, customers, carts, WhatsApp/SMS), GA4 / BigQuery, Mobile Attribution SDK, Paid Social & Search Ads, and Payment Gateways (Payment Gateways).
   * *WMS, Logistics, Offline Retail, GT, ERP & Metadata:* Warehouse WMS, OMS Fulfillment Sync, 3PL Courier Tracker, EBO Retail POS, GT Distributor DMS, Pop-Up Store SQL, ERP B2B System, CX platforms (CX Support, Chat & CRM Platforms), and **Google Sheets / Shared Drive** operational masters.
2. **Orchestration, Portal Bots & Real-Time Streaming:**
   * **Apache Airflow (130+ DAGs)** schedules morning `PythonSensor` gates (`07:00 AM` → `09:30 AM`), hourly API/SFTP/SQL connectors, Google Sheets/Drive syncs, and 10-day SFTP `.gz` archival.
   * **Playwright & Selenium Bots + Gmail API/IMAP** bypass 2FA OTP logins, follow email-scheduled report links, and execute 2-phase portal scheduling (`schedule → wait → download`).
   * **7 `systemd` FastAPI Webhooks** stream live website and chat events via a **Live Fast-Lane** (10k rows / 10s async flush with dead-letter error table + JSON/Parquet fallback) straight to ClickHouse **`Raw → MaterializedView → Final`**.
3. **AWS S3 Lakehouse & Python Transformation:**
   * **S3 Raw Zone (`.../raw/`):** Preserves untouched CSV, XLSX, and JSON files as an immutable audit/replay log decoupled from portal retention limits.
   * **Python Clean & Parquet Engine (`.../cleaned/*.parquet`):** Standardizes column names, enforces IST timestamps and types, unnests nested order/payment JSON, and converts to columnar Parquet.
4. **ClickHouse Central Warehouse, BI & Grafana DQ / SLA Ops:**
   * **ClickHouse Single Warehouse** loads S3 Parquet partitions idempotently (`DELETE + INSERT FROM s3()`) alongside live webhook tables, powering **Unified BI & Marts** (Superset / Power BI).
   * **Grafana DQ, Lag & Pre-Report Alerting:** Monitors base-table **duplicacy**, **`MAX(timestamp)` & latest report timings** calibrated against **expected portal lag**, plus **aggregated average metrics (e.g., order row counts)** to catch abnormal spikes or drops—sending automated **Grafana & email alerts** so the Data & Monitoring team completes **RCA before downstream reports go out**.

---

## Data Sources & Report Categories Automated

| Source Group | Platforms Covered | Data & Report Types Fetched |
|---|---|---|
| **Marketplaces & Quick-Commerce** | Marketplace A, Marketplace B, Fashion/Beauty Portals & Quick-Commerce 1–3 | **Operations:** Orders, Returns, Listings · **Ads:** PLA, PCA, SP/SB/SD/DSP, Search Term & Traffic · **Inventory:** SOH, FBA/FBF · **Finance:** MTR B2B/B2C & GSTR Tax |
| **D2C Websites, Hooks & Analytics** | Headless D2C Platform, D2C Storefront DB, D2C Storefront, FastAPI Webhooks, GA4/BQ, Paid Social & Search Ads, Mobile Attribution SDK, Payment Gateways | **Operations:** Orders, Lines, Coupons, Carts · **Live:** Order, Customer, WhatsApp & SMS Hooks · **Analytics:** GA4, Attribution & Ad Spend · **Finance:** PG Settlements |
| **WMS & Last-Mile Logistics** | Warehouse WMS, OMS Fulfillment Sync, 3PL Courier Tracker, Partner S3 Feeds | **Inventory:** GRN, Bin & SKU Stock, Channel Exposure · **Logistics:** B2B/B2C Outward, 47-Col Courier Checkpoints, EDD, RTO/DTO & OOS Loss |
| **Offline Retail (EBO), GT, ERP & CX** | EBO Retail POS, Pop-Up Store SQL, GT Distributor DMS, ERP B2B System, Enterprise ERP, CX Support, Chat & CRM Platforms | **Retail POS:** 100+ EBO Store Sales & Batch Stock · **GT:** 100+ Distributor PO, Sales & Stock · **ERP:** B2B Orders & Ageing · **CX:** Support Tickets, Chat & Dispositions |
| **Metadata, Archival & Observability** | Google Sheets, Shared Team Drive, SFTP Gzip Archive, Grafana | **Masters:** Store Info, Rent, Breakeven, Product & ASIN/FSN Maps, Monthly Drops · **Governance:** 10-Day SFTP `.gz` Archive & Per-Table Lag SLAs |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Orchestration & Scheduling** | Apache Airflow (130+ DAGs, `PythonSensor` time gates, `SSHOperator`, failure email alerts) |
| **Extraction & Portal Bots** | Python 3, Playwright, Selenium, Gmail API & IMAP (OTP + email report links), `paramiko` SFTP, `requests`, `pymssql` |
| **Streaming & Lakehouse Storage** | FastAPI/Flask (`systemd`), AWS S3 (`lakehouse/<platform>/<dataset>/{raw,cleaned}` Parquet), Google Sheets (`pygsheets`) & Drive (`pydrive`) |
| **Central Warehouse** | ClickHouse (`MergeTree`, `ReplacingMergeTree`, native `s3()` Parquet load, `Raw → MaterializedView → Final`) |
| **Observability & BI** | Grafana (Table Lag, Duplicacy, Rolling Avg Order/Row-Count Anomalies & Alerts), `SMTP_SSL` Alerting, Apache Superset & Power BI |

---

## Key Engineering Capabilities

- **Unattended Email-OTP & 2-Phase Ad Bots:** Automates 2FA OTP logins via Gmail API/IMAP, extracts email-scheduled download URLs, and handles 2-phase portal scheduling (`07:05 AM` trigger → sensor wait → `09:30 AM` download).
- **Hybrid Batch + Real-Time Architecture:** Combines immutable S3 Raw/Cleaned Parquet batch loads with always-on `systemd` FastAPI webhooks that flush every 10k rows or 10 seconds with Parquet replay fallback.
- **Idempotent Partition Replacement:** Airflow loaders run partition-level `DELETE + INSERT FROM s3(... 'Parquet')` in ClickHouse for zero-duplicate daily/hourly reloads.
- **Grafana Lag, Duplicacy & Spike Detection for Fast Pre-Report RCA:** Tracks `MAX(timestamp)` against expected marketplace/portal lag windows, checks base-table duplicacy, and compares current order/row counts against rolling average metrics—alerting the Data & Monitoring team early to resolve anomalies before reports are dispatched.

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **Zero Manual Portal Effort** | Eliminated **2–3+ hours/day** of manual portal logins, OTP entry, CSV downloads, and cross-team follow-ups |
| **Before 10:00 AM Daily Readiness** | All yesterday marketplace, ads, and GA4 data is ready in ClickHouse **before 10:00 AM IST** every morning |
| **Last 1-Hour Website Freshness** | Hourly D2C/WMS syncs + live webhooks deliver near-real-time website, cart, and warehouse visibility |
| **Pre-Report RCA & Data Trust** | Grafana duplicacy, lag, and row-spike alerts let engineers fix upstream issues before BI or MIS reports go out |
| **Full Audit & Single Source of Truth** | Immutable S3 Raw + Cleaned Parquet zones and structured ClickHouse tables serve as one unified database for future reporting |

---
*Confidential multi-client implementation anonymized for portfolio & GitHub showcase.*
