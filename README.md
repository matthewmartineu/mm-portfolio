# Enterprise Data Governance, Quality & Internal Audit Platform

[![Platform: Microsoft Fabric](https://img.shields.io/badge/Platform-Microsoft%20Fabric-0078D4?logo=microsoft)](https://learn.microsoft.com/fabric/)
[![BI: Power BI PBIP](https://img.shields.io/badge/BI-Power%20BI%20%7C%20TMDL-F2C811?logo=powerbi)](https://learn.microsoft.com/power-bi/)
[![Standard: DAMA-DMBOK](https://img.shields.io/badge/Standard-DAMA--DMBOK%20Data%20Quality-0A66C2)](https://www.dama.org/)
[![Framework: IIA Three Lines](https://img.shields.io/badge/Framework-IIA%20Three%20Lines-darkgreen)](https://www.theiia.org/)

An enterprise-grade, end-to-end data analytics, governance, and continuous auditing architecture built on **Microsoft Fabric** and **Power BI**. This platform demonstrates how modern data engineering safeguards enterprise reporting and AI decision-making by enforcing rigorous **DAMA-DMBOK data quality dimensions**, automated **quarantine pipelines**, and the **IIA Three Lines of Defense** framework.

---

## Executive Summary & Business Problem

In an era where generative AI and automated tooling can assemble visual charts in seconds, the critical differentiator for enterprise decision-makers is **trust in the underlying numbers**:

> **"How can executive leadership rely on strategic sales KPIs—or safely orchestrate autonomous AI agents—if the underlying data pipelines lack automated governance, quality guardrails, and audit assurance?"**

### The Core Risk
Commercial datasets are inherently vulnerable to silent data corruption: orphaned customer records, inverted margins (products sold below cost), unhandled null keys, duplicated transactions, and future-dated orders. In traditional BI workflows, dirty data either crashes ingestion pipelines or quietly pollutes executive dashboards, leading to flawed forecasts, erroneous margin reports, and compromised regulatory compliance.

### The Solution
This platform rejects "pristine data" assumptions by implementing a resilient **Medallion + Quarantine architecture**:
1. **Fault-Tolerant Ingestion:** Ingests raw data as text in Bronze staging to guarantee zero ingestion pipeline crashes.
2. **Automated Quality Firewalls:** Applies deterministic M/PySpark rules across all 6 DAMA-DMBOK dimensions, routing clean data to **Silver** and isolating defective transactions into **Bronze Quarantine**.
3. **Financial Exposure Quantification:** Calculates real-time dollar impact (`QuarantinedGrossSales`) for every quarantined record.
4. **Three Lines Audit Controls:** Provides continuous operational monitoring, governance oversight, and automated ML anomaly detection against audit logs to detect control bypasses.

---

## End-to-End Architecture

```mermaid
flowchart TD
    subgraph S1["1. Source Layer"]
        A1["Sabotaged Contoso Tables (Sales, Customers, Products, Geo)"]
        A2["Synthetic Telemetry (AuditLogs, Catalog Metadata)"]
    end

    subgraph S2["2. Ingestion & Quality Firewall"]
        B1["Bronze Staging (Fault-Tolerant Text Ingestion)"]
        B2{"DAMA-DMBOK 6-Dimension Rules Engine"}
    end

    subgraph S3["3. Medallion & Quarantine Storage"]
        C1["Silver Lakehouse (Sanitized, Typed, Deduplicated Star Schema)"]
        C2["Bronze Quarantine (Tagged with Failure Reason + Dollar Exposure)"]
        C3["Gold Layer (Aggregated Governance & Commercial Metrics)"]
    end

    subgraph S4["4. Enterprise Semantic & Assurance Layer"]
        D1["Governed Power BI Semantic Model (PBIP / TMDL)"]
        D2["Fabric PySpark ML (Isolation Forest Anomaly Detection)"]
    end

    subgraph S5["5. Executive Assurance Dashboard (4-Page Story)"]
        E1["Page 1: Architecture & Executive Thesis"]
        E2["Page 2: Governed Sales & ML Forecast"]
        E3["Page 3: Data Quality & Self-Documenting Data Catalog"]
        E4["Page 4: IIA Three Lines Internal Audit & Control Exceptions"]
    end

    A1 --> B1
    A2 --> B1
    B1 --> B2
    B2 -- "Passed Records" --> C1
    B2 -- "Failed Records" --> C2
    C1 --> C3
    C2 --> C3
    C1 --> D1
    C3 --> D1
    A2 --> D2
    D2 --> D1
    D1 --> E1
    D1 --> E2
    D1 --> E3
    D1 --> E4
```

---

## DAMA-DMBOK Data Quality Guardrails

The pipeline tests and enforces data hygiene across all six industry-standard DAMA-DMBOK dimensions using realistic edge-case scenarios:

| # | Dimension | Target SLA | Production Failure Scenario | Automated Rule & Quarantine Logic | Quantified Financial Exposure |
|---|---|---|---|---|---|
| **1** | **Completeness** | $\ge 99.5\%$ | Null or blank foreign keys (`CustomerKey`, `ProductKey`) in sales transactions; missing email in customer records. | Flag missing/whitespace keys as `Completeness Failure`. Filter records from Silver dimension joins. | `Number.Abs([Quantity] * [NetPrice])` |
| **2** | **Accuracy** | $100\%$ | Negative sales quantities (`Quantity < 0`); below-cost margin inversion (`NetPrice < UnitCost`) indicating pricing logic errors. | `if [Quantity] <= 0 or [NetPrice] <= 0 or [UnitCost] <= 0 or [NetPrice] < [UnitCost] then "Accuracy Failure" else "Pass"`. | `QuarantinedGrossSales = abs(Quantity * NetPrice)` |
| **3** | **Consistency** | $\ge 98.0\%$ | Non-standard country nomenclature (`US`, `U.S.`, `USA`); orphaned `CustomerKey` values not present in customer master. | Standardize geographic codes; execute Left Anti Join (`Sales` $\rightarrow$ `Customers`) to catch and isolate orphaned records. | `Number.Abs([Quantity] * [NetPrice])` |
| **4** | **Validity** | $\ge 99.0\%$ | Alpha-numeric strings (`"TBD"`, `"N/A"`) injected into numeric currency fields; malformed email addresses missing `@` or `.`. | Trap casting errors via Power Query `Keep Errors` / PySpark safe casting; evaluate email pattern consistency. | `Number.Abs([Quantity] * [NetPrice])` |
| **5** | **Uniqueness** | $100\%$ | Duplicate line-item rows sharing identical composite keys (`SalesOrderNumber` + `SalesOrderLineNumber`). | Deduplicate Silver tables via composite key grouping; isolate duplicate instances into Quarantine. | `Number.Abs([Quantity] * [NetPrice])` |
| **6** | **Timeliness** | $100\%$ | Future order dates (`OrderDate > Today`) and chronological fulfillment inversions (`ShipDate < OrderDate`). | Flag chronologically impossible dates as `Timeliness Failure` to protect time-series and YoY accuracy. | `Number.Abs([Quantity] * [NetPrice])` |

---

## IIA Three Lines of Defense Mapping

This solution explicitly translates the **Institute of Internal Auditors (IIA) Three Lines Model** into technical data engineering and governance controls:

```mermaid
flowchart LR
    subgraph Line1["1st Line: Operational Management"]
        L1A["Data Engineering Pipelines"]
        L1B["Continuous Data Quality Monitoring"]
        L1C["Quarantine Triage & Resolution Time Tracking"]
    end

    subgraph Line2["2nd Line: Risk & Governance"]
        L2A["Data Catalog & PII Classification"]
        L2B["Policy Compliance % Scorecarding"]
        L2C["Power BI Row-Level Security (RLS)"]
    end

    subgraph Line3["3rd Line: Internal Audit Assurance"]
        L3A["Synthetic Audit Telemetry (AuditLogs.csv)"]
        L3B["PySpark ML Anomaly Detection (Isolation Forest)"]
        L3C["Automated Control Exception Flagging"]
    end

    Line1 -. "Remediation Metrics" .-> Line2
    Line2 -. "Policy Thresholds" .-> Line3
```

1. **1st Line (Management & Operational Controls):**
   * Real-time monitoring of ETL execution health.
   * Tracking *Quarantine Resolution Latency*—quantifying engineering turnaround times to resolve and reprocess quarantined transactions.
2. **2nd Line (Governance, Risk & Compliance Oversight):**
   * Policy enforcement tracking through `Data_Catalog_Metadata.csv`.
   * Tracking *PII Masking & Classification Coverage* across all enterprise data assets.
   * Dynamic Data Dictionary built natively into Power BI using `INFO.VIEW.TABLES()`, `INFO.VIEW.COLUMNS()`, and `INFO.VIEW.MEASURES()`.
3. **3rd Line (Internal Audit & Independent Assurance):**
   * Continuous auditing of security event logs (`AuditLogs.csv`).
   * Machine learning anomaly models flagging high-risk control exceptions:
     * *Direct Bronze Access:* Bypassing cleansed Silver layers to query raw PII.
     * *Unauthorized Rule Modification:* Unapproved alterations to M transformation code or threshold configurations.

---

## Enterprise Power BI & Fabric Implementation

* **Power BI Project (`.pbip`) & TMDL:** Stored in developer-friendly project format, separating report visual layouts from Tabular Model Definition Language (`TMDL`) code for enterprise Git version control and team CI/CD.
* **Modern Semantic Architecture:**
  * Clean dimensional modeling (Kimball Star Schema) connecting Silver facts and dimensions.
  * Explicit DAX business definitions with dynamic formatting and dynamic insight-driven visual titles (`fx`).
* **AI Readiness & Copilot Optimization:**
  * Configured **AI Data Schema** hiding technical staging and quarantine tables from natural language queries.
  * Curated synonyms, verified questions, and explicit descriptions for all business metrics (Net Revenue, Margin %, Discount Impact).

---

## Repository Structure

```
.
├── AGENTS.md                  # System architecture, quality rules & continuous agent protocol
├── PROJECT_STATE.md           # Running execution log, active status & immediate milestones
├── README.md                  # Portfolio overview, business problem & architecture
├── historical-context/        # Archived initial planning and design context
│   └── initial-context.md
├── data/
│   ├── raw-edited/            # Contoso source CSVs with injected DAMA-DMBOK sabotage
│   └── synthetic/             # Synthetic AuditLogs.csv & Data_Catalog_Metadata.csv
├── fabric/
│   ├── power-query/           # Power Query / Dataflow Gen2 M-code rules & branching
│   └── notebooks/             # Fabric PySpark ML notebooks (anomaly detection & forecasting)
└── powerbi/                   # Power BI .pbip project files, TMDL model & DAX documentation
```

---

## Tech Stack & Tooling

* **Data Engineering & Lakehouse:** Microsoft Fabric (Dataflow Gen2, OneLake Lakehouse, PySpark)
* **Transformation & Ingestion:** Power Query (M Language)
* **Semantic Modeling & BI:** Power BI Desktop (`.pbip` / `TMDL`), DAX (Advanced Calculations, Dynamic Titles, `INFO.VIEW` DMVs)
* **Machine Learning & Risk Analytics:** Python / PySpark (`scikit-learn` Isolation Forest for Audit Anomaly Detection)
* **Framework Standards:** DAMA-DMBOK Data Quality Dimensions, IIA Three Lines Model
