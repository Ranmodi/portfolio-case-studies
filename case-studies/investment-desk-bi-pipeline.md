# Case Study: Investment Desk BI Pipeline

## Executive Summary

The Investment Desk BI Pipeline was designed to turn fragmented operational data into normalized, SQL-ready and Power BI-ready datasets.

The project focuses on column normalization, data quality checks, staging tables, analytical views and dashboard consumption patterns for investment desk management.

---

## Business Problem

Investment desk reporting often depends on multiple sources:

- Account bases;
- Positions;
- Balances;
- Orders;
- Revenue files;
- Advisor mappings;
- Product-level reports.

When each file has different column names, number formats and date conventions, Power BI models become hard to maintain and hard to trust.

---

## Solution Built

The project provides:

- Sample raw datasets;
- Column normalization logic;
- Data quality checks;
- SQL staging table examples;
- SQL analytical views;
- Power BI consumption documentation;
- A local demo pipeline with synthetic data.

---

## Architecture

```mermaid
flowchart TD
    A[Raw Reports] --> B[Column Normalization]
    B --> C[Data Quality Checks]
    C --> D[Staging Tables]
    D --> E[Curated SQL Views]
    E --> F[Power BI Dashboards]

    classDef source fill:#111827,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
    classDef process fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef output fill:#1e3a8a,stroke:#93c5fd,stroke-width:2px,color:#ffffff;

    class A source;
    class B,C,D,E process;
    class F output;
```

---

## Data Model

```mermaid
erDiagram
    DIM_ACCOUNT ||--o{ FACT_POSITION : has
    DIM_ACCOUNT ||--o{ FACT_REVENUE : generates
    DIM_ACCOUNT ||--o{ FACT_ORDER : places

    DIM_ACCOUNT {
        string account_id PK
        string client_name
        string advisor_name
        string advisor_email
    }

    FACT_POSITION {
        string account_id FK
        string asset_ticker
        float market_value
        date position_date
    }

    FACT_REVENUE {
        string account_id FK
        date revenue_date
        float net_revenue
    }

    FACT_ORDER {
        string account_id FK
        date order_date
        string asset_ticker
        float gross_amount
    }
```

---

## Technical Stack

| Layer | Tools |
|---|---|
| Language | Python |
| Data Processing | Pandas |
| Modeling | SQL |
| BI | Power BI-ready views |
| Pipeline Pattern | ETL / ELT |
| Documentation | Markdown, Mermaid |

---

## Business Impact

| Area | Impact |
|---|---|
| Data Reliability | Reduces inconsistent report transformations. |
| BI Speed | Makes dashboard refresh and modeling easier. |
| Management Visibility | Supports advisor, account, revenue and exposure views. |
| Governance | Separates raw, staging and curated layers. |
| Auditability | Makes it easier to trace final numbers back to source data. |
| Scalability | Allows new reports to fit the same normalization pattern. |

---

## Key Lessons

- BI should not depend directly on raw operational files.
- Column normalization prevents repeated Power Query fixes.
- SQL views create a cleaner contract between data engineering and dashboards.
- Data quality checks should run before dashboard consumption.

---

## Public-Safe Scope

The public version excludes:

- Real account data;
- Real revenue numbers;
- Production SQL credentials;
- Private dashboards;
- Internal report names where sensitive;
- Confidential business logic.
