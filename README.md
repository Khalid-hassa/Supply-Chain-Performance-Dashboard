# Supply Chain Performance Dashboard

**An end-to-end Power BI project that connects delivery, stock, waste, and returns to revenue and profit for a food and beverage supply chain.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20project-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-E6338A)
![Excel](https://img.shields.io/badge/Source-Excel-217346?logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

Built for the **ZoomCharts 4U Report Challenge (May 2026)**. [View the live dashboard]([https://your-live-dashboard-url](https://app.powerbi.com/view?r=eyJrIjoiZDcxOGZiMDItNjIyMS00NGYzLTg1MDQtZDgzMGIxNzBmMTY3IiwidCI6IjA0MzhhZTg4LWY4OTgtNDEyZS1hNDQ2LWM3Y2ZjY2E5Zjk0MSJ9))

## Table of contents
- [Overview](#overview)
- [Business problem](#business-problem)
- [Key findings](#key-findings)
- [Dashboard pages](#dashboard-pages)
- [Data](#data)
- [Data model](#data-model)
- [Data preparation](#data-preparation-power-query)
- [DAX highlights](#dax-highlights)
- [Interactivity](#interactivity)
- [Repository structure](#repository-structure)
- [How to open this project](#how-to-open-this-project)
- [Known limitations and roadmap](#known-limitations-and-roadmap)
- [Skills demonstrated](#skills-demonstrated)
- [Data attribution](#data-attribution)
- [Author](#author)

## Overview
A three-page, interactive Power BI report for supply chain managers and executives. It tracks revenue and margin, delivery reliability (OTIF, late deliveries, and stockouts), supplier and warehouse performance, and inventory health—and connects operational issues to financial impact.

| | |
|---|---|
| **Tools** | Power BI Desktop, DAX, Power Query (M), Excel |
| **Model** | Star schema, 2 fact tables, 6 dimensions, 11 relationships |
| **DAX** | 54 measures, 8 calculated columns, 3 field parameters |
| **Report** | 3 pages at 1920 × 1080, drill-downs, metric toggles, reset bookmarks |
| **Data** | 2,200 order lines, 5,040 inventory snapshots, 2024–2025 |

## Business problem
A food and beverage distributor ships from **8 suppliers** through **5 warehouses** to customers in four channels: Retail, HoReCa, Distributor, and E-commerce. Delivery performance, stock levels, waste, and returns are tracked separately and are not tied to money. Managers need to know not only that a shipment was late, but what it cost, which supplier or warehouse contributed to the issue, and whether performance is improving.

The report answers:
1. How reliable is delivery (OTIF, late deliveries, and delay days)?
2. Where do stockouts, returns, and waste occur?
3. Which suppliers, warehouses, channels, or categories underperform?
4. How do operational issues affect revenue and profit?
5. Where is inventory expiring, slow-moving, or below its reorder point?

**Intended users:** executives (COO, CFO), supply chain and logistics managers, procurement and supplier managers, inventory planners, and category and commercial managers.

## Key findings
| Finding | Evidence |
|---|---|
| Delivery is above the late-rate target | 7.45% late (164 of 2,200 order lines) against a 5% target; OTIF is 92.55% |
| Stockouts are above target | 3.41% against a 2% target; **$18,564.54** revenue at risk (3.07% of revenue) |
| Two suppliers drive delivery risk | Eastern Frozen Logistics (81.9% OTIF) and Value Foods Wholesale (85.3%) are the only suppliers below 90% |
| The largest supplier is also a risk | Value Foods Wholesale: $112.2K revenue and about 44% of revenue at risk |
| Late orders cluster by warehouse and segment | Riga Central DC has 50 of 164 late orders; Retail Chain customers have 67 |
| Waste and returns cost margin | **$1,988** total; Dairy is highest at $488.27 |
| Expiry is widespread | 8.37% of inventory snapshots show expired units, across 15 products |

**Headline totals:** revenue **$605,608.83**, gross profit **$208,348.09** (34.4% margin).

## Dashboard pages
The screenshots below correspond to the three supplied dashboard views. Add the image files to `assets/` using these names to display them in the README.

### 1. Overview — Supply Chain Executive Performance Overview
![Overview dashboard](assets/overview.png)

Tracks revenue, gross profit, and OTIF with month-over-month labels; a revenue/gross profit/OTIF trend toggle; supplier scorecard; margin leakage by category; revenue and gross margin by channel; and revenue by supply region. The screenshot shows revenue of $605,608.83, gross profit of $208,348.09, and OTIF of 92.55%.

### 2. Risk — Operational Risk & Service Failure
![Risk dashboard](assets/risk.png)

Highlights late delivery rate, stockout rate, and revenue at risk against targets; service trends; service risk by customer segment; late orders by warehouse; revenue contribution by warehouse type; and the relationship between OTIF and average late days.

### 3. Inventory — Inventory Stability & Optimization
![Inventory dashboard](assets/inventory.png)

Shows inventory, expiry, slow-moving, and reorder risk; inventory velocity and coverage distributions; inventory risk by warehouse; monthly inventory trends; and closing stock versus stockout rate.

## Data
Source: one Excel workbook (Import mode).

| Table | Type | Rows | Grain |
|---|---|---:|---|
| `Fact_Orders` | Fact | 2,200 | One order line |
| `Inventory_Snapshots` | Fact | 5,040 | Product × warehouse × month |
| `Dim_Product` | Dimension | 42 | Product |
| `Dim_Supplier` | Dimension | 8 | Supplier (with risk tier) |
| `Dim_Customer` | Dimension | 80 | Customer (segment, priority) |
| `Dim_Warehouse` | Dimension | 5 | Warehouse (cold storage flag) |
| `Dim_Date` | Dimension | 731 | Calendar day (2024–2025) |
| `Dim_Channel` | Dimension | 4 (after cleanup) | Sales channel |

## Data model
Two fact tables share product, warehouse, and date dimensions so order and stock metrics can appear in the same chart.

```mermaid
erDiagram
    DIM_PRODUCT ||--o{ FACT_ORDERS : ProductID
    DIM_PRODUCT ||--o{ INVENTORY_SNAPSHOTS : ProductID
    DIM_SUPPLIER ||--o{ FACT_ORDERS : SupplierID
    DIM_WAREHOUSE ||--o{ FACT_ORDERS : WarehouseID
    DIM_WAREHOUSE ||--o{ INVENTORY_SNAPSHOTS : WarehouseID
    DIM_CUSTOMER ||--o{ FACT_ORDERS : CustomerID
    DIM_CHANNEL ||--o{ FACT_ORDERS : Channel
    DIM_DATE ||--o{ FACT_ORDERS : "OrderDate (active)"
    DIM_DATE ||--o{ INVENTORY_SNAPSHOTS : SnapshotMonth
```

- All relationships are one-to-many and single-direction.
- `Fact_Orders[RequiredDate]` and `Fact_Orders[ShipDate]` also relate to `Dim_Date`, but are **inactive** role-playing date relationships. Only one active relationship can exist between two tables.
- `Dim_Date` is marked as a date table, with a Year > Quarter > Month hierarchy; `MonthName` is sorted by `MonthNo`.
- A dedicated **Measures Table** holds all measures in six display folders. Three **field-parameter** tables drive the metric toggles.

## Data preparation (Power Query)
- Promoted headers and set data types on every table (dates, IDs, whole numbers, decimals).
- `Dim_Customer` and `Dim_Channel` arrive with the header on the first data row, so headers are promoted after load.
- **`Dim_Channel` de-duplication:** the sheet has one row per order (2,200 rows) but only 4 distinct channels. Removing duplicates creates a clean one-to-many relationship instead of a many-to-many relationship.
- Created an empty **Measures Table** to hold all DAX measures.

```

## Interactivity
- **Drill-downs:** Category > Product, Channel > Category, Supply Region > Supplier, Customer Segment > Channel, Warehouse Type > Warehouse.
- **Metric toggles:** field parameters on trend charts across all three pages.
- **Target tracking:** KPI cards show target, gap, and green/red status (5% late, 2% stockout, $100,000 revenue at risk).
- **Slicers:** Year on every page, plus Priority, Risk Tier, or Storage Type.
- **Navigation:** reset bookmarks and a page navigator.
- **Rich tooltips:** margin, profit, OTIF, stockout, and return metrics.
- Visual interactions are set to filter rather than highlight.

## Repository structure
```text
.
├── Supply Chain Analysis.pbip              # open this file in Power BI Desktop
├── Supply Chain Analysis.Report/           # report definition (pages, visuals, bookmarks)
├── Supply Chain Analysis.SemanticModel/    # data model (tables, relationships, DAX) in TMDL
├── assets/                                 # dashboard screenshots used in this README
├── docs/                                   # optional: interview guide, notes
└── .gitignore                              # excludes local cache and settings
```

lped you, consider giving it a star.*
