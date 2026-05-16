# Case Study: Options Risk & Volatility Engine

## Executive Summary

The Options Risk & Volatility Engine was designed to support monitoring of structured products and options-based strategies.

The project combines operation parameters, option series mapping, volatility inputs, RTD workflows and structured-product rules to estimate risk, monitor barriers and support early-unwind or fixing analysis.

---

## Business Problem

Structured products require continuous monitoring of:

- Underlying price;
- Strike and maturity;
- Knock-in or knock-out barriers;
- Implied volatility;
- Option-chain references;
- Fixing dates;
- Early-exit opportunities;
- Payoff-specific rules.

Manual monitoring is difficult because these inputs may be spread across Excel, market data terminals, RTD exports and operational files.

---

## Solution Built

The project organizes modules for:

- Barrier probability estimation;
- Volatility-based scoring;
- Option series mapping;
- RTD/Excel export workflows;
- Structured product fixing;
- Early unwind analysis;
- Excel report generation.

---

## Architecture

```mermaid
flowchart TD
    A[Structured Product Operations] --> B[Input Validation]
    B --> C[Option Series Mapping]
    C --> D[Market Data / RTD Export]
    D --> E[Volatility Engine]
    E --> F[Barrier Probability]
    F --> G[Risk Score]
    G --> H[Fixing / Early Unwind Output]

    classDef source fill:#111827,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
    classDef process fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef output fill:#1e3a8a,stroke:#93c5fd,stroke-width:2px,color:#ffffff;

    class A,D source;
    class B,C,E,F,G process;
    class H output;
```

---

## Technical Stack

| Layer | Tools |
|---|---|
| Language | Python |
| Numerical Processing | NumPy |
| Excel | OpenPyXL |
| Market Data Workflow | RTD / Excel export |
| External Data | Public market/rate APIs where applicable |
| Reporting | Excel outputs |
| Documentation | Markdown, Mermaid |

---

## Business Impact

| Area | Impact |
|---|---|
| Risk Monitoring | Supports faster identification of operations near barriers. |
| Decision Support | Creates objective scoring for structured product review. |
| Operational Efficiency | Reduces manual checks across multiple files. |
| Advisor Support | Prepares clearer communication outputs. |
| Process Control | Makes assumptions and calculations easier to review. |
| Scalability | Allows more operations to be monitored with less manual work. |

---

## Key Lessons

- Structured products require both financial logic and operational discipline.
- A perfect pricing system is not always needed to improve monitoring.
- Even approximate risk scoring can add value when it is consistent and auditable.
- Market-data workflows should be designed to handle missing or stale values.

---

## Public-Safe Scope

The public version excludes:

- Real operations;
- Client data;
- Private spreadsheets;
- Proprietary payoff details;
- Production market data;
- Internal file paths;
- Production communication templates.
