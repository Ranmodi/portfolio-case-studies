# Portfolio Case Studies

<p align="left">
  <img alt="Finance" src="https://img.shields.io/badge/Finance-Automation-blue">
  <img alt="Python" src="https://img.shields.io/badge/Python-Data%20Workflows-green">
  <img alt="Excel" src="https://img.shields.io/badge/Excel-VBA%20%2B%20Automation-success">
  <img alt="Cloud" src="https://img.shields.io/badge/Cloud-APIs%20%2B%20Pipelines-lightgrey">
  <img alt="BI" src="https://img.shields.io/badge/BI-SQL%20%2B%20Power%20BI-yellow">
  <img alt="Status" src="https://img.shields.io/badge/Status-Public--Safe%20Portfolio%20Version-success">
</p>

A collection of public-safe case studies documenting automation, data, BI and financial operations projects developed to reduce manual work, increase process reliability and support investment desk workflows.

This repository is not a code repository. It is a **business and technical portfolio layer** that explains the context, architecture, purpose and operational impact behind each project.

> This repository contains only sanitized documentation. It does not include real client data, private files, credentials, internal URLs, production infrastructure details or confidential business information.

---

## Portfolio Positioning

The projects in this portfolio connect financial markets knowledge with practical software implementation.

They were designed around real operational problems such as:

- Manual report handling;
- Repetitive Excel workflows;
- Advisor communication routines;
- Structured product monitoring;
- OCR extraction from scanned documents;
- SQL and Power BI data preparation;
- Cloud-based report ingestion;
- Operational controls for investment desks.

The common goal across the portfolio is:

```text
Operational Problem
        ↓
Automation / Data Pipeline
        ↓
Standardized Process
        ↓
Faster Execution
        ↓
Better Control and Decision Support
```

---

## Project Map

```mermaid
flowchart TD
    A[Financial Operations] --> B[Automation Suite]
    A --> C[VBA Productivity Tools]
    A --> D[OCR Financial Documents]

    E[Investment Desk] --> F[Options Risk & Volatility Engine]
    E --> G[BI Pipeline]

    H[Cloud & Data Infrastructure] --> I[Cloud Report Ingestion API]
    H --> G

    B --> J[Advisor Communication]
    C --> J
    D --> K[Structured Data Extraction]
    F --> L[Risk Monitoring]
    G --> M[Power BI / Management Dashboards]
    I --> M

    classDef domain fill:#111827,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
    classDef project fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef output fill:#1e3a8a,stroke:#93c5fd,stroke-width:2px,color:#ffffff;

    class A,E,H domain;
    class B,C,D,F,G,I project;
    class J,K,L,M output;
```

---

## Case Studies

| Case Study | Main Theme | Technologies |
|---|---|---|
| [Cloud Report Ingestion API](case-studies/cloud-report-ingestion-api.md) | Cloud-based report ingestion, webhooks, storage, SQL and BI readiness | Python, Flask, Docker, Cloud Run, GCS, SQL |
| [Financial Automation Suite](case-studies/financial-automation-suite.md) | Operational automations for Excel, Outlook, advisors and recurring controls | Python, Pandas, OpenPyXL, Outlook, SMTP |
| [Options Risk & Volatility Engine](case-studies/options-risk-volatility-engine.md) | Structured products, options, volatility, barrier probability and risk monitoring | Python, NumPy, OpenPyXL, RTD workflows |
| [PDF OCR Financial Documents](case-studies/pdf-ocr-financial-documents.md) | OCR, scanned PDFs, AI-assisted extraction and Excel reconciliation | Python, PyMuPDF, Tesseract, Pandas, AI APIs |
| [Excel VBA Productivity Tools](case-studies/excel-vba-productivity-tools.md) | Excel workbook automation, events, scheduling, alerts and order workflows | VBA, Excel, Outlook |
| [Investment Desk BI Pipeline](case-studies/investment-desk-bi-pipeline.md) | SQL, data modeling, normalization and Power BI-ready datasets | Python, SQL, Pandas, Power BI |

---

## Impact Matrix

| Impact Area | How the Portfolio Addresses It |
|---|---|
| Manual Work Reduction | Automates repetitive spreadsheet, report and e-mail workflows. |
| Operational Control | Adds standardized rules, logs, outputs and process structure. |
| Data Reliability | Normalizes columns, account identifiers, values and dates. |
| Advisor Support | Creates advisor-specific outputs and communication flows. |
| Risk Monitoring | Supports structured products and barrier-risk workflows. |
| BI Enablement | Prepares SQL-ready and Power BI-ready datasets. |
| Auditability | Preserves raw/processed separation, logs and latest-report references. |
| Scalability | Converts one-off manual routines into reusable modules. |

---

## Repository Strategy

This repository complements the technical repositories.

The technical repos show **how the solutions work**.

This repo explains:

- Why each project was created;
- What problem it solved;
- What architecture was used;
- What operational impact it generated;
- What was kept private for security reasons;
- How each project fits into a broader finance-automation portfolio.

---

## Public-Safe Scope

All case studies are intentionally sanitized.

They avoid:

- Real client/account data;
- Production e-mails;
- Internal URLs;
- Credentials;
- API secrets;
- Private spreadsheets;
- Sensitive provider names where unnecessary;
- Proprietary business rules;
- Confidential financial reports.

```mermaid
flowchart TD
    A[Public Case Studies] --> B[Problem Context]
    A --> C[Architecture]
    A --> D[Sanitized Workflows]
    A --> E[Business Impact]

    F[Private Production Context] --> G[Client Data]
    F --> H[Credentials]
    F --> I[Internal Systems]
    F --> J[Confidential Reports]

    classDef public fill:#064e3b,stroke:#6ee7b7,stroke-width:2px,color:#ffffff;
    classDef private fill:#7f1d1d,stroke:#fca5a5,stroke-width:2px,color:#ffffff;

    class A,B,C,D,E public;
    class F,G,H,I,J private;
```

---

## Suggested GitHub Profile Pins

Recommended pinned repositories:

1. `cloud-report-ingestion-api`
2. `financial-automation-suite`
3. `options-risk-volatility-engine`
4. `pdf-ocr-financial-documents`
5. `excel-vba-productivity-tools`
6. `investment-desk-bi-pipeline`

This repository can be linked from the profile README as the narrative layer behind the technical projects.

---

## Author

**Lucas Daniel de Oliveira Morandi**

Financial markets professional focused on automation, business intelligence, data workflows, derivatives monitoring and operational efficiency for investment-related processes.
