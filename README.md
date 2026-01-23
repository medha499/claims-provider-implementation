# Claims & Provider Analytics Platform

[![Google Cloud](https://img.shields.io/badge/Google%20Cloud-5F9EEB?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com)
[![BigQuery](https://img.shields.io/badge/BigQuery-1A73E8?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/bigquery)
[![Looker Studio](https://img.shields.io/badge/Looker%20Studio-34A853?style=for-the-badge&logo=looker&logoColor=white)](https://lookerstudio.google.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![SQL](https://img.shields.io/badge/SQL-6C757D?style=for-the-badge&logo=postgresql&logoColor=white)](https://en.wikipedia.org/wiki/SQL)
[![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com)


An end-to-end analytics platform built on Google Cloud that delivers insights into healthcare claims performance and provider network coverage.  
This project demonstrates production-style **API-based ingestion**, **analytics modeling**, and **BI delivery** using **Render**, **Google Cloud Storage**, **BigQuery**, and **Looker Studio**.

---

## 📌 Project Overview

The Claims & Provider Analytics Platform transforms raw healthcare data into analytics-ready datasets and interactive dashboards that support:

- Claims performance monitoring
- Financial trend analysis
- Provider network coverage assessment
- Specialty and geographic distribution analysis

The system follows a **layered data architecture (Bronze → Silver → Gold)** and enforces a strict separation between ingestion, analytics modeling, and visualization to ensure correctness, scalability, and reuse.

---

## 🧱 Architecture & System Design

The platform ingests data from **externally hosted APIs and batch files**, processes it through a layered analytics pipeline, and surfaces insights via BI dashboards.

### High-Level Flow

1. External APIs and batch files provide raw data  
2. Raw data is stored in Google Cloud Storage (Bronze)  
3. Cleaned and standardized tables are created in BigQuery (Silver)  
4. Analytics views compute business metrics (Gold)  
5. Looker Studio dashboards consume analytics-ready views  

---

## 🗺️ Data Architecture Diagram

```mermaid
flowchart LR
    A[Render APIs<br/>Claims Data]
    B[GCS - Bronze Layer<br/>Raw JSON & CSV]
    C[BigQuery - Silver Layer<br/>Cleaned Tables]
    D[BigQuery - Gold Layer<br/>Analytics Views]
    E[Looker Studio<br/>Dashboards]

    A --> B
    B --> C
    C --> D
    D --> E
```

---

## 🔌 Data Sources

### Claims Data
- Served via REST APIs
- Simulates upstream payer or vendor feeds
- Delivered in JSON format
- Supports parameterized extraction (e.g., month, year)

### Provider Reference Data
- Provider NPI directory data
- Delivered as CSV snapshots
- Includes specialty, network status, entity type, and geography

---

## 🚚 Ingestion Layer

### API-Based Ingestion (Render)

Claims data is served via REST APIs deployed on **Render**.

**API characteristics**
- JSON-based REST endpoints
- Designed to simulate real-world upstream systems
- Parameterized to support batch-style extraction

**Deployment**
- APIs are containerized and deployed on Render
- Environment variables manage:
  - API keys
  - Environment configuration
  - Versioning

**Ingestion pattern**
- APIs are invoked on a scheduled or ad-hoc basis
- Responses are written **raw** to Google Cloud Storage
- No transformations are applied during ingestion

**Goal**  
Decouple upstream data availability from downstream analytics processing.

---

### File-Based Ingestion (GCS)

- Provider NPI data is ingested as CSV files
- Stored in snapshot-based folders in Google Cloud Storage
- Used as a reference dimension across analytics models

---

## 🪣 Storage & Data Modeling

### Bronze Layer (Raw)
- Raw API responses (JSON)
- Raw provider CSV snapshots
- Immutable and append-only
- Serves as the system of record

### Silver Layer (Standardized)
- Data loaded into BigQuery
- Schema normalization and column standardization
- Explicit type casting (dates, numerics, flags)
- Basic validation and filtering

### Gold Layer (Analytics)
- Business logic implemented as BigQuery SQL views
- Aggregations computed at the correct reporting grain
- Metrics optimized for BI performance and reuse

---

## 📊 Analytics & Metrics Layer

### Claims Analytics

| Object | Description |
|------|------------|
| `analytics.claims_summary` | Claim-level analytics-ready table |
| `analytics.claims_monthly_metrics` | Monthly aggregated claims metrics |

**Key metrics**
- Total claims
- Denied claims rate
- High-value claims rate
- Total paid amount
- Average paid per claim

---

### Provider Analytics

| Object | Description |
|------|------------|
| `analytics.provider_npi_raw` | Provider NPI reference dataset |

**Dimensions**
- Provider NPI  
- Network status (In-Network / Out-of-Network)  
- Primary specialty  
- Entity type  
- City and state  
- Active flag  

---

## 🧪 Example Metric Logic

**Denied Claims Rate**
```sql
SAFE_DIVIDE(
  COUNTIF(is_denied),
  COUNT(*)
)
```

---


📈 Visualization Layer (Looker Studio)

The Looker Studio dashboard connects directly to analytics views and includes:
