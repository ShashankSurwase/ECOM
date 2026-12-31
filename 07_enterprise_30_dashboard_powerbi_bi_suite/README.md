# Enterprise 30-Dashboard BI & Power BI / Apache Superset Suite

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

An end-to-end **30-Dashboard Enterprise BI Control Tower** built on unified **Sales (`fct_unified_orders`), Inventory (`fct_inventory_positions`), Marketing & GA4 (`Fact Ads & Web`), Operations (`Post-Order & Courier SLA`), Payment Gateway, and CRM/Customer** warehouse datasets.

Designed to eliminate conflicting spreadsheet rollups across teams by enforcing **one governed SQL/DAX semantic metric layer**, **per-chart 1-click Excel (`.XLSX`) / `.CSV` exports**, and **role-guided operational views** across all **30 dedicated dashboards**.

---

## Highlighted Dashboard Previews (`3280×2120` @2x)

<details open>
<summary><b>Preview Sample Dashboards (Executive Sales, Inventory &amp; Retention)</b></summary>

![Sales Category Level](dashboards/29_sales_overview_category_level.png)
![Inventory Overview](dashboards/17_inventory_overview.png)
![Retention Cohort Overview](dashboards/25_retention_overview.png)

</details>

---

## Complete 30-Dashboard Storytelling Suite (`3280×2120` @2x Landscape BI Standard)

Every individual dashboard PNG inside [`dashboards/`](dashboards/) is architected as a **5-stage business decision tool** answering **What -> How Much -> Why -> Where -> What Action**:
- **01 Executive Overview:** 5 headline KPI cards with period deltas (`WoW` / `MoM` / `YoY` / `Target`)
- **02 Performance Trends & 03 Breakdown:** Time-series comparisons, waterfalls, treemaps, funnel drops, cohort triangles, India regional geo map, Sankey purchase journeys & anomaly control bands
- **04 Deep-Dive Root Cause:** 2×2 strategic quadrants, category/platform heatmaps & SKU/failure driver splits
- **05 Actionable Decisions + Raw Excel Contracts:** Chart-level insights, 4-card decision strip, and 1-click `.XLSX` / `.CSV` export controls with exact raw column & formula specifications

| # | Dashboard PNG | Domain | Core Purpose & Key Calculated Metrics |
|---|---|---|---|
| **01** | [`01_acquisition.png`](dashboards/01_acquisition.png) | Marketing | New vs Repeat %, Blended CAC, First-Order AOV (`MIN(order_ts)` acquisition cohort) |
| **02** | [`02_adjacency_overview.png`](dashboards/02_adjacency_overview.png) | Sales | Same-basket Jaccard Adjacency % (`common_orders / union_orders`) for combos & upsells |
| **03** | [`03_adjacency_overview_customer_level.png`](dashboards/03_adjacency_overview_customer_level.png) | Sales | Lifetime customer transition (`Order 1 -> Order 2` category migration & multi-cat LTV) |
| **04** | [`04_all_traffic.png`](dashboards/04_all_traffic.png) | Marketing | Web sessions, engaged %, bounce %, mobile vs desktop & template (`PDP/PLP`) CVR |
| **05** | [`05_anomaly_detection.png`](dashboards/05_anomaly_detection.png) | Sales & Marketing | Rolling 28D `±1σ / ±2σ / ±3σ` Z-score guard catching 0-row portal outages & spend spikes |
| **06** | [`06_categories_daily_run_rate.png`](dashboards/06_categories_daily_run_rate.png) | Marketing | MTD Category L1–L4 Daily Run Rate (`DRR`) vs plan pacing joined with web traffic |
| **07** | [`07_coupon.png`](dashboards/07_coupon.png) | Sales & Marketing | Promo code share, burn %, cart-threshold vs sitewide ROI & order-level Excel extract |
| **08** | [`08_crm_campaigns.png`](dashboards/08_crm_campaigns.png) | Marketing | `0–60h` ASOF join attribution across WhatsApp, Email, SMS & Push lifecycle journeys |
| **09** | [`09_ctr_data_new.png`](dashboards/09_ctr_data_new.png) | Marketing | Ad CTR %, CPC, CPM, 3s thumbstop ratio & 14-day creative fatigue replacement queue |
| **10** | [`10_customer_analytics.png`](dashboards/10_customer_analytics.png) | Marketing | RFM buyer segmentation across `valuation_band` (`0–1K` .. `10K+`) & discount sensitivity |
| **11** | [`11_customer_service_dashboard.png`](dashboards/11_customer_service_dashboard.png) | Customer Service | Ticket drivers (Delivery/Fit/Refund), First Response TAT, resolution SLA & CSAT/NPS |
| **12** | [`12_daily_channel_metrics_overview.png`](dashboards/12_daily_channel_metrics_overview.png) | Marketing | Daily Yesterday vs D-2 vs 7D Avg vs Last Month performance & channel MER |
| **13** | [`13_external_marketing.png`](dashboards/13_external_marketing.png) | Marketing | Off-site paid prospecting vs search ROAS, CPO & net-new visitor acquisition mix |
| **14** | [`14_ga_marketing_channel_wise.png`](dashboards/14_ga_marketing_channel_wise.png) | Marketing | Web Default Channel Grouping sessions, `% New`, bounce % & revenue-per-session |
| **15** | [`15_ga_marketing_source_medium_wise.png`](dashboards/15_ga_marketing_source_medium_wise.png) | Marketing | Granular `source / medium / campaign` UTM hygiene & conversion efficiency audit |
| **16** | [`16_geographical_sales_overview.png`](dashboards/16_geographical_sales_overview.png) | Sales & Marketing | Pincode tier (`Metro / Non-Metro / Remote`), Zone (`N/S/E/W`), state TAT & COD RTO |
| **17** | [`17_inventory_overview.png`](dashboards/17_inventory_overview.png) | Inventory | Facility stock on hand, open PO, Days-on-Hand (`DOH`), overstock >120D & OOS risk |
| **18** | [`18_marketing_category_breakup.png`](dashboards/18_marketing_category_breakup.png) | Marketing | Category Cost-of-Marketing (`CoM % = Ad Spend / Total Cat Rev`) & paid vs organic lift |
| **19** | [`19_on_hold_orders.png`](dashboards/19_on_hold_orders.png) | Sales | Hold queue by reason (`COD Risk / Address / Stock`), aging buckets & unhold recovery % |
| **20** | [`20_pg_success.png`](dashboards/20_pg_success.png) | Sales | Payment gateway success (`UPI Intent` vs `Collect` vs `Cards`) & bank-timeout drop attribution |
| **21** | [`21_platforms_marketing.png`](dashboards/21_platforms_marketing.png) | Platform Marketing | Multi-marketplace paid ad stack (`SP`, `SB`, `PLA`, `DSP`), ROAS & blended `TACoS %` |
| **22** | [`22_platforms_product_overview.png`](dashboards/22_platforms_product_overview.png) | Sales | Normalized SKU performance across marketplaces (`ASP`, buybox price parity, returns) |
| **23** | [`23_post_order_overview.png`](dashboards/23_post_order_overview.png) | Operations | Order-to-delivery SLA (`Allocated -> Pick -> Pack -> Ship -> Delivered`), `EDD Breach %` & 3PL RTO |
| **24** | [`24_price_banding_overview.png`](dashboards/24_price_banding_overview.png) | Sales | Custom `CASE` price buckets (`₹0–249`..`₹1500+`) comparing order volume vs margin tiers |
| **25** | [`25_retention_overview.png`](dashboards/25_retention_overview.png) | Marketing | Monthly cohort `retention_%` & `sp_retention_%` tracking (`M0` through `M6`) |
| **26** | [`26_returns_and_cancellations.png`](dashboards/26_returns_and_cancellations.png) | Sales | Pre-ship cancel %, courier COD RTO % & reverse size/fit return root-cause matrix |
| **27** | [`27_sales_affiliate_overview.png`](dashboards/27_sales_affiliate_overview.png) | Sales | Partner & creator net-delivered affiliate GMV after cancellations & commission payout % |
| **28** | [`28_sales_daily_data_dump.png`](dashboards/28_sales_daily_data_dump.png) | Sales | Line-item operational extract (`invoice`, `SKU`, `L1–L4`, `MRP`, `SP`, `status`) with 1-click `.XLSX` export |
| **29** | [`29_sales_overview_category_level.png`](dashboards/29_sales_overview_category_level.png) | Sales | Core Monday WBR anchor reconciling `Orders`, `Items (Qty×Pack)`, `MRP`, `SP`, `Discount %`, `AOV@SP`, `ASP`, `ABS` |
| **30** | [`30_sku_performance_marketplace.png`](dashboards/30_sku_performance_marketplace.png) | Analytics | Blended SKU funnel joining marketplace ads + organic sales + stock `DOH` to pause ads on `<7 DOH` |
