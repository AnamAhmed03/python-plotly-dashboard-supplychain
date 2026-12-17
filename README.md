<div align="center">

# Interactive Business Intelligence Dashboard

### Python · Plotly Dash · Data Cleaning · Custom KPIs · Cloud Deployment

*Transform raw operational data into actionable, interactive business insight.*

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Plotly Dash](https://img.shields.io/badge/Plotly%20Dash-3F4F75?logo=plotly&logoColor=white)](https://dash.plotly.com/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Dash Bootstrap](https://img.shields.io/badge/Dash%20Bootstrap%20Components-563D7C?logo=bootstrap&logoColor=white)](https://dash-bootstrap-components.opensource.faculty.ai/)
[![BigQuery](https://img.shields.io/badge/Google%20BigQuery-4285F4?logo=google-cloud&logoColor=white)](https://cloud.google.com/bigquery)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Cloud Run](https://img.shields.io/badge/Google%20Cloud%20Run-4285F4?logo=google-cloud&logoColor=white)](https://cloud.google.com/run)
[![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?logo=gunicorn&logoColor=white)](https://gunicorn.org/)

</div>

> [!NOTE]
> **This is a documentation-only showcase repository — the source code is private.**
> It contains the project case study, screenshots, and recorded demo only.
> A live walkthrough and source code access are available on request.

---

## At a Glance

| | |
|---|---|
| **Project type** | End-to-end Business Intelligence web application |
| **Domain (demo)** | Supply chain · Order fulfillment & OTIF performance |
| **Stack** | Python · Plotly Dash · Plotly · Pandas · Dash Bootstrap Components |
| **Data sources** | Local CSV **or** Google BigQuery |
| **Analytics** | Automated data cleaning · custom KPI development · interactive reporting |
| **Deployment** | VPS (Linux · Gunicorn · Nginx) **and** Google Cloud Run (Docker) |
| **Interface** | Multi-tab · fully responsive (desktop / tablet / mobile) |

---

## Table of Contents

- [Overview](#overview)
- [Dashboard Tour](#dashboard-tour)
- [Demo Video](#demo-video)
- [Key Features](#key-features)
- [Data Pipeline & Metrics](#data-pipeline--metrics)
- [Flexible Data Integration](#flexible-data-integration)
- [Production Deployment](#production-deployment)
- [Technology Stack](#technology-stack)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Outcome](#project-outcome)
- [Reusable Across Industries](#reusable-across-industries)
- [Documents](#documents)
- [Looking for a Similar Solution?](#looking-for-a-similar-solution)

---

## Overview

A fully interactive, **multi-tab Business Intelligence Dashboard** built with **Python, Plotly Dash, Pandas, and Dash Bootstrap Components**.

The application transforms raw operational data into meaningful business insights through **automated data cleaning**, **custom KPI calculations**, **interactive visualizations**, and **dynamic filtering**.

Designed as a reusable analytics solution, it adapts to different industries and business requirements — with supply-chain and delivery analytics (Order Fulfillment & OTIF Performance) serving as the primary demonstration use case.

---

## Dashboard Tour

### Month-Wise Analysis — Executive Overview

![Month-Wise Analysis – full dashboard](10-month-wise-overview.png)

*Header, animated KPI cards, month filter, and target-comparison gauges (OT%, IF%, OTIF%).*

| KPI Cards | Gauge Detail |
|-----------|--------------|
| ![KPI cards](02-kpi-cards.png) | ![Gauge cards](03-gauges.png) |

| Animated KPI Cards | Header |
|--------------------|--------|
| ![Animated KPI cards](09-animated-kpi-cards.png) | ![Header and cards](01-header-and-cards.png) |

**What it shows:** total orders, on-time orders, in-full orders, and OT&IF orders, with gauge cards comparing actual **OT% / IF% / OTIF%** against business targets.

### City-Wise Analysis

![City-wise analysis – full dashboard](05-city-analysis.png)

*City KPIs (Orders Lines, Fully Filled, LIFR%, Lines Qty, Delivered Qty, VOFR%), orders-by-customer trend, product word cloud, and product funnel.*

![City and category breakdowns](04-city-breakdowns.png)

*Orders by city & category, orders by department, and orders-by-customer distribution.*

**What it shows:** location and customer-level performance through stacked bars, category breakdowns, a word cloud of product mix, and a funnel view.

### Trend Analysis

![Trend analysis](06-trend-analysis.png)

*Day-wise trend over time with a metric selector (OT%, IF%, OTIF%).*

**What it shows:** how the chosen quality metric moves across the selected period.

### Product Analysis

![Product analysis](07-product-analysis.png)

*Searchable product performance table, VOFR vs LIFR scatter, and order-vs-delivery quantity by category.*

**What it shows:** product-level metrics in a filterable table, a delivery-quality scatter, and ordered-vs-delivered quantities by category.

### Delivery Status

![Delivery status](08-delivery-status.png)

*Delivery status by city (sunburst) and category distribution (donut).*

**What it shows:** delivery outcomes sliced by city and product category with a category selector.

---

## Demo Video

🎬 **[Watch the full walkthrough](demo-full.mp4)** (31 MB) &nbsp;·&nbsp; ⚡ **[Watch the one-minute cut](demo-one-minute.mp4)** (15 MB)

> Both videos live in this folder — click a filename on GitHub to play it in the browser.
>
> **Want it inline in the README?** Edit this README on github.com and drag-and-drop `demo-full.mp4` into the editor — GitHub uploads it and inserts an inline video automatically.
>
> **For a personal website / GitHub Pages**, the local MP4 embeds directly:
> ```html
> <video src="demo-full.mp4" controls width="100%"></video>
> ```

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Automated Data Cleaning** | Handles missing values, duplicate records, date parsing, and data preprocessing |
| **Custom KPI Development** | Business-specific metrics including OTIF, On-Time %, In-Full %, VOFR, and LIFR |
| **Interactive Visualizations** | KPI cards, gauges, bar charts, line charts, pie charts, sunburst charts, funnel charts, word clouds, and data tables |
| **Dynamic Filtering** | Month selection, city dropdowns, date ranges, and category-based filters |
| **Multi-Tab Analytics** | Month-Wise Analysis, City-Wise Analysis, Trend Analysis, Product Analysis, and Delivery Status |
| **Responsive Interface** | Mobile-friendly UI built with Dash Bootstrap Components for desktop, tablet, and mobile |

---

## Data Pipeline & Metrics

The application covers the full analytics flow:

1. **Ingest** — load raw operational data from CSV files or Google BigQuery.
2. **Clean** — resolve missing values, duplicates, inconsistent date formats, and type issues.
3. **Model** — compute business KPIs from order-line and customer/product dimensions.
4. **Visualize** — render KPI cards, gauges, charts, and tables per analytics tab.
5. **Filter** — slice every view dynamically by month, city, date range, or category.

### Example Metrics

| Metric | Meaning |
|--------|---------|
| **OT%** | On-Time delivery % |
| **IF%** | In-Full delivery % |
| **OTIF%** | On-Time In-Full % — orders delivered both on time and in full |
| **VOFR%** | Volume Ordered Fulfilled Rate |
| **LIFR%** | Line Item Fulfillment Rate |

---

## Flexible Data Integration

Two data-source configurations are supported, so the same dashboard runs standalone or on enterprise cloud data:

| Option | Use Case |
|--------|----------|
| **Local CSV** | Standalone use, zero-credential deployment, and easy local runs |
| **Google BigQuery** | Cloud-based data access and enterprise analytics |

---

## Production Deployment

The application was deployed and hosted across two environments:

| Environment | Details |
|-------------|---------|
| **VPS Hosting** | Linux server configuration · Gunicorn application server · Nginx reverse proxy |
| **Google Cloud Run** | Docker-based containerization · managed cloud application hosting |

```
 Browser ──▶ Nginx (reverse proxy) ──▶ Gunicorn ──▶ Dash / Plotly app
           └─ or ─▶ Google Cloud Run (Docker container) ──▶ Dash / Plotly app
                                                     │
                                                     ▼
                                     Local CSV files  or  Google BigQuery
```

---

## Technology Stack

**Python** · **Plotly Dash** · **Plotly** · **Pandas** · **Dash Bootstrap Components** · **Google BigQuery** · **Docker** · **Linux** · **Nginx** · **Gunicorn** · **Google Cloud Run**

---

## Skills Demonstrated

Python Dashboard Development · Data Cleaning · Data Visualization · Business Intelligence · KPI Development · Interactive Analytics · BigQuery Integration · Docker Deployment · VPS Hosting · Google Cloud Deployment

---

## Project Outcome

Delivered a complete analytics application that brings together **data processing**, **business metric calculations**, **interactive reporting**, and **production deployment** — demonstrating the ability to build and ship end-to-end Python-based analytics applications, from raw data ingestion to interactive business intelligence.

---

## Reusable Across Industries

The dashboard is designed as a reusable analytics framework, not a one-off script. The same architecture can be adapted to:

- **E-commerce** — sales, fulfilment, and delivery performance
- **SaaS** — usage, retention, and revenue metrics
- **Logistics** — carrier, warehouse, and delivery KPIs
- **Finance & operations** — cost, budget, and performance reporting
- **Any dataset with a business KPI definition**

---

## Documents

- 📄 [Case Study (2-page PDF)](case-study.pdf)
- 📄 [Summary Sheet (1-page PDF)](summary-sheet.pdf)

---

## Looking for a Similar Solution?

I can build custom Python dashboards tailored to your business data, KPIs, reporting requirements, and preferred deployment environment.

**Get in touch** for a live walkthrough or a project discussion.

---

<sub>This repository is a documentation showcase — no application source code is included. Metrics and analytical outputs shown depend on the configured dataset and business rules; branding is illustrative.</sub>
