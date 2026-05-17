# Case Study: Cloud Report Ingestion API

## Executive Summary

The Cloud Report Ingestion API was designed to centralize the collection, storage, normalization and distribution of recurring financial reports.

Instead of depending on manual downloads and fragmented files, the project creates a cloud-based ingestion layer capable of receiving reports through APIs and webhooks, storing raw files, tracking the latest valid version and preparing data for SQL and BI consumption.

---

## Business Problem

Operational and financial teams often receive recurring reports from multiple sources. Without a centralized ingestion layer, the workflow usually depends on:

- Manually requesting reports;
- Waiting for provider update windows;
- Downloading and renaming files;
- Checking which report version is the latest;
- Preparing files manually for dashboards;
- Repeating the same process several times per day;
- Troubleshooting without reliable logs or metadata.

This creates operational friction and reduces confidence in downstream reporting.

---

## Solution Built

The project implements a report ingestion service with:

- HTTP endpoints for report ingestion;
- Webhook support;
- Raw report storage;
- Latest-report metadata tracking;
- Report configuration files;
- Normalization layer;
- SQL loading preparation;
- Cloud Run deployment pattern;
- Build/deployment configuration;
- Public-safe security review.

---

## Architecture

```mermaid
flowchart TD
    A[External Report Source] --> B[Webhook / API Receiver]
    B --> C[Cloud Run Service]
    C --> D[Raw Storage]
    D --> E[Latest Metadata Pointer]
    E --> F[Normalization Layer]
    F --> G[SQL / BI Layer]

    classDef source fill:#111827,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
    classDef process fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef output fill:#1e3a8a,stroke:#93c5fd,stroke-width:2px,color:#ffffff;

    class A source;
    class B,C,D,E,F process;
    class G output;
```

---

## Technical Stack

| Layer | Tools |
|---|---|
| Backend | Python, Flask |
| Runtime | Docker, Cloud Run |
| Storage | Object storage-ready architecture |
| Data Processing | Pandas |
| Build | Cloud Build |
| Integration | REST APIs, webhooks |
| BI Preparation | SQL-ready normalized outputs |

---

## Business Impact

| Area | Impact |
|---|---|
| Report Control | Centralizes report ingestion and latest-file tracking. |
| Speed | Reduces manual report collection and preparation time. |
| Reliability | Preserves raw files and metadata for auditability. |
| BI Enablement | Makes reports easier to consume in SQL and Power BI. |
| Scalability | Allows additional reports to be added through configuration. |
| Operational Visibility | Improves troubleshooting through logs and metadata. |

---

## Key Lessons

- Report automation should separate raw storage from processed outputs.
- A latest-pointer pattern makes downstream consumption easier.
- Public configuration files are useful, but secrets must stay outside the repository.
- BI pipelines become more reliable when ingestion is standardized upstream.

---

## Public-Safe Scope

The public version excludes:

- Production credentials;
- Real endpoints;
- Internal project IDs;
- Private buckets;
- Client data;
- Provider-specific confidential details;
- Production reports.

---

## BI Platform V2 Evolution

After the initial ingestion platform, the project evolved into a foundation for a self-service BI platform with API, worker, semantic mart, RBAC, dashboard builder and query engine roadmap.
