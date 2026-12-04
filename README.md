# Enterprise Data Governance, Quality & Internal Audit Platform

[![Platform: Power BI .pbip | TMDL](https://img.shields.io/badge/Platform-Power%20BI%20%7C%20.pbip%20%26%20TMDL-F2C811?logo=powerbi)](https://learn.microsoft.com/power-bi/)
[![ETL: Power Query M](https://img.shields.io/badge/ETL-Power%20Query%20M-217346)](https://learn.microsoft.com/powerquery-m/)
[![Standard: DAMA-DMBOK](https://img.shields.io/badge/Standard-DAMA--DMBOK%20Data%20Quality-0A66C2)](https://www.dama.org/)
[![Framework: IIA Three Lines](https://img.shields.io/badge/Framework-IIA%20Three%20Lines-darkgreen)](https://www.theiia.org/)

An enterprise-grade **data analytics, governance, and continuous auditing solution** built natively in **Power BI (`.pbip` / TMDL)** and **Power Query (M)**, with a modular architecture designed for **seamless future deployment to Microsoft Fabric**. This platform demonstrates how rigorous **DAMA-DMBOK data quality dimensions**, automated **quarantine pipelines**, and the **IIA Three Lines of Defense** framework safeguard executive reporting and AI-assisted decision-making.

---

## Executive Summary & Business Problem

In an era where generative AI and automated tooling can assemble visual charts in seconds, the critical differentiator for enterprise decision-makers is **trust in the underlying numbers**:

> **"How can executive leadership rely on strategic sales KPIs—or safely deploy AI on top of them—if the underlying data pipelines lack automated governance, quality guardrails, and audit assurance?"**

### The Core Risk
Commercial datasets are inherently vulnerable to silent data corruption: orphaned customer records, inverted margins (products sold below cost), unhandled null keys, duplicated transactions, and future-dated orders. In traditional BI workflows, dirty data either crashes ingestion refreshes or quietly pollutes executive dashboards, leading to flawed forecasts, erroneous margin reports, and compromised compliance.

### The Solution
This platform rejects "pristine data" assumptions by implementing a resilient **Medallion + Quarantine pattern** directly inside the semantic and transformation layer:
1. **Fault-Tolerant Ingestion:** Ingests raw source data as text in Bronze staging so malformed values never crash refreshes.
2. **Automated Quality Firewalls:** Applies deterministic Power Query M rules across all 6 DAMA-DMBOK dimensions, routing clean records to **Silver** and isolating defective transactions into **Bronze Quarantine**.
3. **Financial Exposure Quantification:** Calculates real-time dollar impact (`QuarantinedGrossSales`) for every quarantined record.
4. **Three Lines Audit Controls:** Operationalizes continuous quality monitoring, catalog/PII governance oversight, and audit log anomaly scoring to detect control bypasses.

---

## End-to-End Architecture

```mermaid
flowchart TD
    subgraph S1["1. Source Layer"]
        A1["Sabotaged Contoso Tables (Sales, Customers, Products, Stores)"]
        A2["Synthetic Telemetry (AuditLogs, Catalog Metadata)"]
    end

    subgraph S2["2. Ingestion & Quality Firewall"]
        B1["Bronze Staging (Fault-Tolerant Text Ingestion)"]
        B2{"DAMA-DMBOK 6-Dimension Rules Engine (Power Query M)"}
    end

    subgraph S3["3. Medallion & Quarantine Layer"]
        C1["Silver Layer (Sanitized, Typed, Deduplicated Star Schema)"]
        C2["Bronze Quarantine (Tagged with Failure Reason + Dollar Exposure)"]
        C3["Gold Layer (Aggregated Governance & Commercial Metrics)"]
    end

    subgraph S4["4. Semantic Governance & Audit Assurance"]
        D1["Governed Power BI Semantic Model (.pbip / TMDL)"]
        D2["Audit & Risk Scoring (Control Exceptions on AuditLogs)"]
    end

    subgraph S5["5. Executive Assurance Dashboard (4-Page Story)"]
        E1["Page 1: Architecture & Executive Thesis"]
        E2["Page 2: Governed Sales & Performance"]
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
| **4** | **Validity** | $\ge 99.0\%$ | Alpha-numeric strings (`"TBD"`, `"N/A"`) injected into numeric currency fields; malformed email addresses missing `@` or `.`. | Trap casting errors via Power Query `Keep Errors` / safe parsing; evaluate email pattern consistency. | `Number.Abs([Quantity] * [NetPrice])` |
| **5** | **Uniqueness** | $100\%$ | Duplicate line-item rows sharing identical composite keys (`OrderKey` + `LineNumber`). | Deduplicate Silver tables via composite key grouping; isolate duplicate instances into Quarantine. | `Number.Abs([Quantity] * [NetPrice])` |
| **6** | **Timeliness** | $100\%$ | Future order dates (`OrderDate > Today`) and chronological fulfillment inversions (`DeliveryDate < OrderDate`). | Flag chronologically impossible dates as `Timeliness Failure` to protect time-series and YoY accuracy. | `Number.Abs([Quantity] * [NetPrice])` |

---

## IIA Three Lines of Defense Mapping

This solution explicitly translates the **Institute of Internal Auditors (IIA) Three Lines Model** into concrete BI, governance, and audit controls:

```mermaid
flowchart LR
    subgraph Line1["1st Line: Operational Management"]
        L1A["Power Query M Quality Pipelines"]
        L1B["Continuous Data Quality Monitoring"]
        L1C["Quarantine Triage & Resolution Tracking"]
    end

    subgraph Line2["2nd Line: Risk & Governance"]
        L2A["Data Catalog & PII Classification"]
        L2B["Policy Compliance % Scorecarding"]
        L2C["Power BI Row-Level Security (RLS)"]
    end

    subgraph Line3["3rd Line: Internal Audit Assurance"]
        L3A["Audit Telemetry Evaluation (AuditLogs.csv)"]
        L3B["Automated Anomaly & Risk Scoring"]
        L3C["Control Exception Flagging"]
    end

    Line1 -. "Remediation Metrics" .-> Line2
    Line2 -. "Policy Thresholds" .-> Line3
```

1. **1st Line (Management & Operational Controls):**
   * Automated Power Query M validation firewalls enforcing quality gates prior to semantic model consumption.
   * Tracking *Quarantine Resolution Latency* and quarantined dollar exposure across quality dimensions.
2. **2nd Line (Governance, Risk & Compliance Oversight):**
   * Policy, ownership, and lineage tracking through [Data_Catalog_Metadata.csv](data/synthetic/Data_Catalog_Metadata.csv).
   * Tracking *PII Masking & Classification Coverage* across enterprise data assets, paired with Power BI Row-Level Security (RLS).
   * Dynamic Data Dictionary built natively in Power BI using `INFO.VIEW.TABLES()`, `INFO.VIEW.COLUMNS()`, and `INFO.VIEW.MEASURES()`.
3. **3rd Line (Internal Audit & Independent Assurance):**
   * Continuous evaluation of access and change telemetry ([AuditLogs.csv](data/synthetic/AuditLogs.csv)).
   * Automated scoring and exception flagging for high-risk control bypasses:
     * *Direct Bronze Access:* Bypassing cleansed Silver layers to query raw PII.
     * *Unauthorized Rule Modification:* Unapproved alterations to transformation logic or threshold configurations.

---

## Enterprise Power BI Implementation & Fabric Portability

* **Power BI Project (`.pbip`) & TMDL:** Stored in developer-friendly project format, separating report visual layouts from Tabular Model Definition Language (`TMDL`) code for Git version control and clean code reviews.
* **Modern Semantic Architecture:**
  * Kimball Star Schema connecting Silver facts and dimensions with explicit DAX business definitions, dynamic formatting, and insight-driven visual titles (`fx`).
* **AI Readiness & Copilot Governance:**
  * Configured **AI Data Schema** hiding technical staging and quarantine tables from natural language queries.
  * Curated synonyms, verified answers, and explicit business descriptions for core metrics (Net Revenue, Margin %, Discount Impact).
* **Designed for Seamless Microsoft Fabric Transfer:**
  * Because the semantic model uses `.pbip` + `TMDL` in Git and all ETL rules are authored in portable **Power Query M**, the entire project can be synced directly into a Microsoft Fabric workspace via Git integration and lifted into **Dataflow Gen2** / **OneLake** at any time without rewriting business or governance logic.

---

## Repository Structure

```text
.
├── README.md                  # Portfolio overview, business problem & architecture
├── data/
│   ├── raw-edited/            # Local Contoso source CSVs with injected sabotage (gitignored)
│   └── synthetic/             # Synthetic AuditLogs.csv & Data_Catalog_Metadata.csv
├── power-query/               # Portable Power Query M scripts (Bronze/Silver/Quarantine branching)
└── powerbi/                   # Power BI .pbip project files, TMDL semantic model & report layouts
```

---

## Tech Stack & Tooling

* **Semantic Modeling & BI:** Power BI Desktop (`.pbip` / `TMDL`), DAX (Business KPIs, Dynamic Titles, RLS, `INFO.VIEW` DMVs)
* **Transformation & Quality Firewall:** Power Query (M Language — portable to Fabric Dataflow Gen2)
* **Governance & Audit Datasets:** Synthetic Data Catalog Metadata & Audit Event Telemetry
* **Framework Standards:** DAMA-DMBOK Data Quality Dimensions, IIA Three Lines Model
