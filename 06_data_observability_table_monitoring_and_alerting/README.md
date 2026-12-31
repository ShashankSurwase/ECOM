# Data Observability, Raw Table Monitoring & Dual-Track Alerting

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

Automated **Data Observability & Pipeline Reliability Control Tower** monitoring **300+ raw, staging & curated analytics tables** (illustrated across **320 synthetic monitored datasets**), tracking **Freshness Lag (`1h` hourly / `20h` batch SLAs)**, **Composite-Key Duplicacy (`Delete+Insert`)**, and **Upstream-to-Downstream Dependencies** before daily morning MIS digests or BI dashboards refresh.

Built to eliminate silent portal failures, duplicate metric inflation, and downstream dashboard corruption by separating **external vendor/portal failures** (routed to **Platform Account Managers**) from **internal ETL / schema / SQL dedup bugs** (routed to **Data Analysts & Engineers**).

---

## Business Problem & Observability Design

High-velocity D2C & marketplace analytics stacks ingest data from **16+ external platforms** via Seller APIs, scraped reports, webhooks, and scheduled SFTP drops into an OLAP warehouse (`ClickHouse` / `BigQuery`). Without an automated observability gate:
1. **Silent Portal & SFTP Lag:** Seller portals occasionally return empty exports ("no data available in portal"), expire OTP/OAuth tokens, or miss SFTP cutoffs—causing downstream marts to silently under-report GMV.
2. **Duplicate Key Inflation (`Duplicacy`):** Re-runs using `APPEND` instead of idempotent `DELETE + INSERT` (or misconfigured `ORDER BY` keys) double-count spend, orders, and courier checkpoints.
3. **Downstream Dependency Blind Spots:** Without explicit table-dependency gating, broken raw tables corrupt downstream **unified fact marts** and **08:00 AM Daily MIS** emails.
4. **Alert Fatigue from Unrouted Errors:** Sending portal-login failures to data engineers—or SQL key errors to marketplace managers—delays resolution for hours.

---

## Core Monitoring Architecture

### 1. First-Stop Priority Checks: Lag, Duplicacy & Dependency Registry (320 Monitored Tables)
- **Central Config Registry:** Tracks `table_catalog`, `table_schema`, `table_name`, freshness `max(date)` column, `expected_lag_hours`, `breakdown_column` (account/store isolation), `primary_key` / `ORDER BY` grain, `code_updated` strategy (`Delete+Insert` vs `Append`), and mapped **downstream mart/MIS consumers**.
- **Automated Schema Contract Extraction:** Parses Markdown table-contract definitions from every orchestrator DAG and validates live warehouse presence against `SHOW TABLES` metadata via API.

### 2. Multi-Layer Probes & Anomaly Gates
- **Raw Table Freshness (`table_lag`):** Each dataset configures an explicit **Accepted Lag SLA** (`expected_lag_hours` — e.g., **`1h`** for hourly D2C/tracking streams, **`3h`** for SFTP inventory, or **`20h`** for daily marketplace batch exports). Queries `SELECT MAX(date_col)` per breakdown partition with timeout guards, normalizes timestamps to UTC/IST, and alerts immediately whenever **actual lag rises above the configured threshold**.
- **SFTP File-Arrival Watchdogs:** Connects via SSH/SFTP against scheduled folder rules to verify WMS & vendor inventory/order files landed before SLA deadlines.
- **Duplicate Key (`Duplicacy`) Auditor:** Audits composite keys (e.g., `date, campaign_name, placement`, `order_id, sku`, `awb_number`) across OLAP tables and flags tables lacking `Delete+Insert` idempotency.
- **Downstream Dependency Gate & `>0.5%` / `3σ` Parity:** Blocks affected downstream fact marts and daily MIS dispatches when upstream raw tables fail freshness, key uniqueness, or source-vs-warehouse reconciliation checks.

### 3. Two-Track Automated Alert Routing (SMTP / Slack)
| Failure Domain | Root Cause Examples | Routed Owner | Action Triggered |
|---|---|---|---|
| **Track A: Portal / Vendor / SFTP Lag** | No data available in portal, expired seller OTP/API token, missed SFTP vendor drop | **Platform Account Managers** | Contact marketplace KAM / ops, reset portal credentials, trigger manual CSV re-upload |
| **Track B: Duplicacy / Dependency / ETL** | Composite-key duplicates, `Append` overlap, 10–20d migration date gap, `>0.5%` / `3σ` drift | **Data Analysts & Engineers** | Run SQL RCA (`ORDER BY` grain check), switch to `Delete+Insert`, backfill & release marts |

---

## Monitoring Dashboard (Grafana Dark-Theme Control Tower)

*Single unified Grafana Dark-Theme board (rendered with synthetic portfolio data) prioritizing **Table Lag**, **Duplicate Rows**, **Blocked Downstream Dependencies**, and **Account Manager vs. Data Analyst Alert Routing** right at the top:*

![Grafana Dark Table Lag Duplicacy and Dependency Monitor](sample_monitoring_grafana_dark_table_lag_duplicacy_dependency.png)

---

## Key Operational Outcomes (Anonymized Benchmarks)
- **300+ Raw, Staging & Mart Tables Governed:** Centralized SLA lag thresholds (`1h` streaming / `20h` batch), `ORDER BY` key contracts, and downstream dependency lineage.
- **Sub-15-Minute Detection:** Pre-MIS lag and SFTP probes catch missing portal exports before executive daily digests ship.
- **Duplicate Elimination:** Systematic migration of legacy `Append` connectors to verified `Delete+Insert` patterns keeps warehouse duplicate-key rate **<0.15%**.
- **Zero Bad Downstream Refreshes:** Dependency gates pause downstream unified order facts, ad ROAS marts, and daily MIS emails until parent alerts are cleared by Account Managers or Data Analysts.
