# FleetPulse | Logistics Analytics & Predictive Risk Modeling

**DaAI Build Lab 1.0 — Logistics Track**

**Role:** Data Scientist / Analyst

An end-to-end data science case study focused on logistics performance analysis, SLA breach risk estimation and data-driven operational decision-making.

This repository showcases my individual contributions to FleetPulse, a collaborative operational intelligence solution developed during the DaAI Build Lab 1.0.

![FleetPulse Dashboard](images/dashboard_home.png)

## Project Resources

- [Original FleetPulse Team Repository](https://github.com/Funmisho/fleetpulse)
- [Interactive Streamlit Dashboard](https://fleetpulse-dashboard.streamlit.app/)
- [Project Walkthrough Video](https://www.youtube.com/watch?v=0gMYiA8kkYg)


## 1. Business Problem

A B2B freight and last-mile delivery network operates under contractual Service Level Agreements (SLAs) of 24 hours for urban deliveries and 48 hours for inter-city deliveries.

The original business case identified three major challenges:

- SLA compliance declined from 91% to 74%.
- Per-shipment fuel and fleet operating costs increased by 19%.
- Dispatch allocation relied largely on manual decisions, with limited predictive visibility into operational risks.

The project aimed to investigate the patterns behind delivery delays and cost increases, improve operational visibility and support pre-dispatch decision-making.

## 2. My Role and Contributions

As a Data Scientist / Analyst, I was responsible for:

- Initial data discovery and profiling across six operational datasets.
- Exploratory data analysis of approximately two million shipment records.
- Investigation of potential factors associated with SLA breaches.
- Assessment of dispatch-time feature availability and potential data leakage.
- Temporal analysis of changes in operational performance.
- Development and validation of a rolling historical risk methodology.
- Evaluation of a logistic regression challenger model.
- Implementation and publication of the selected risk methodology in PostgreSQL.
- Scripting, recording and editing the final project walkthrough video.

My primary technical contributions correspond to Issues #15 and #41 in the original project repository.

## 3. Data Overview

The initial data discovery stage covered approximately 2.84 million records distributed across six datasets.

| Dataset | Records |
|---|---:|
| Shipment waybill ledger | 2,030,000 |
| Fleet maintenance audit | 95,000 |
| Border customs clearance | 70,000 |
| Fuel card dispense logs | 210,000 |
| Third-party partner invoices | 185,000 |
| GPS telemetry events | 250,000 |
| **Total** | **2,840,000** |

The original source data was distributed across SQLite, CSV and JSONL formats and subsequently integrated into a shared PostgreSQL analytical environment by the team.

## 4. Analytical Methodology

### 4.1 Initial Data Discovery and Profiling

The initial exploration focused on understanding the available data sources before conducting detailed analysis.

Key activities included:

- Source file identification and schema inspection.
- Record counts and data volume assessment.
- Sample record and data type inspection.
- Memory-efficient processing of large files.
- Preliminary assessment of relational integrity.

[View Initial Data Profiling Notebook](notebooks/01_initial_data_profiling.ipynb)

### 4.2 Exploratory Data Analysis

The exploratory analysis investigated potential drivers of delivery delays and evaluated their suitability for predictive modeling.

The analysis included:

- Data quality and SLA outcome validation.
- Corridor-level and fleet ownership comparisons.
- Assessment of vehicle and external operational variables.
- Evaluation of data coverage and integration limitations.
- Dispatch-time feature eligibility assessment.
- Temporal analysis of SLA breach patterns.

A key consideration was distinguishing variables associated with delivery delays from variables that would actually be available before dispatch.

#### Temporal SLA Performance

![Monthly SLA and Shipment Volume](images/monthly_sla_shipments.png)

#### SLA Breach Patterns by Fleet Ownership

![Monthly SLA Breach Rate](images/monthly_breach_fleet.png)

#### Corridor-Level Performance

![SLA Breach Rate by Corridor and Fleet Ownership](images/breach_corridor_fleet.png)

[View Exploratory Data Analysis Notebook](notebooks/02_eda_delay_drivers.ipynb)

### 4.3 Predictive Risk Modeling

The objective was to estimate SLA breach risk before dispatch using information available at the time of decision-making.

Two approaches were evaluated:

| Approach | Description |
|---|---|
| Rolling historical baseline | Historical SLA breach rate over a 60-day window, grouped by corridor and fleet ownership |
| Logistic regression challenger | Machine learning model evaluated against the historical baseline |

The methodology incorporated point-in-time historical information and chronological validation to reduce the risk of temporal data leakage.

[View SLA Risk Modeling Notebook](notebooks/03_sla_risk_score.ipynb)

## 5. Model Evaluation and Selection

Both approaches were evaluated using a chronological hold-out dataset containing 16,384 shipments.

| Evaluation metric | Rolling 60-day baseline | Logistic regression |
|---|---:|---:|
| ROC AUC ↑ | **0.9240** | 0.9227 |
| Brier score ↓ | **0.1100** | 0.1117 |

The rolling historical baseline achieved slightly better discrimination and probabilistic prediction performance.

It was selected based on its predictive performance, interpretability, operational relevance and ease of implementation and maintenance.

The objective was not to maximize model complexity, but to identify an appropriate analytical solution for the business problem.

### Discrimination Performance

![ROC Curve Comparison](images/roc_curve.png)

### Probability Calibration

![Calibration Curve Comparison](images/calibration_curve.png)

### Calibration by Corridor and Fleet Ownership

![Model Calibration Comparison](images/visualizations/model_calibration_comparison.png)

The rolling 60-day baseline demonstrated smaller calibration
gaps across most corridor and fleet ownership combinations,
supporting its selection as an interpretable approach for
operational risk estimation.

## 6. SQL Implementation and Operational Integration

The selected risk methodology was implemented in PostgreSQL and published to the analytics layer.

The implementation:

- Calculates historical eligible shipments and SLA breaches.
- Applies a rolling 60-day historical window.
- Restricts historical outcomes to shipments delivered before the scoring date.
- Generates risk estimates by corridor and fleet ownership.
- Publishes 24 risk scores for dashboard consumption.
- Incorporates database constraints and role-based access.

**Destination:** `analytics.sla_risk_scores`

**Scoring snapshot:** November 19, 2026

[View SQL Implementation](sql/sla_risk_scores.sql)

The published scores were integrated into the team's Streamlit application through the **Pre-dispatch Risk Check**, allowing users to compare estimated delivery risks across corridor and fleet ownership combinations.

### Pre-dispatch Risk Check

![Pre-dispatch Risk Check](images/predispatch_risk_check.png)

### Operational Risk Comparison

![Risk Comparison](images/risk_comparison.png)

## 7. Key Analytical Findings

The collaborative project identified several important operational patterns:

- SLA performance deteriorated sharply from May 2026 rather than declining gradually.
- The deterioration was concentrated in third-party fleet operations.
- Company-owned fleet performance remained broadly stable.
- The increase in SLA breaches affected multiple corridors and origin hubs.
- Third-party hub dwell times and operational costs increased during the affected period.

These findings supported the investigation of operational bottlenecks and informed the development of the historical risk assessment methodology.

The analysis identified observed associations and temporal patterns rather than establishing definitive causal relationships.

![Service Performance Dashboard](images/service_performance.png)

## 8. Project Architecture

The overall FleetPulse solution combines data engineering, analytical modeling, visualization and rule-based automation.

![FleetPulse Project Architecture](images/architecture.png)

My individual contribution focused on data exploration, analytical modeling, model validation and SQL-based risk score publication within this collaborative architecture.

## 9. Technologies

| Area | Technologies |
|---|---|
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Database | PostgreSQL, SQLite |
| Database access | SQLAlchemy, psycopg |
| Data analysis | SQL, Pandas |
| Machine learning | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Development environment | Jupyter Notebook, VS Code, pgAdmin |
| Version control | Git, GitHub |
| Cloud infrastructure | Azure PostgreSQL |
| Operational integration | Streamlit |

## 10. Repository Structure

```text
fleetpulse-data-science-case-study/
├── notebooks/
│   ├── 01_initial_data_profiling.ipynb
│   ├── 02_eda_delay_drivers.ipynb
│   └── 03_sla_risk_score.ipynb
├── sql/
│   └── sla_risk_scores.sql
├── images/
│   ├── dashboard_home.png
│   ├── architecture.png
│   ├── monthly_sla_shipments.png
│   ├── monthly_breach_fleet.png
│   ├── breach_corridor_fleet.png
│   ├── roc_curve.png
│   ├── calibration_curve.png
│   ├── model_calibration_comparison.png
│   ├── predispatch_risk_check.png
│   ├── risk_comparison.png
│   └── service_performance.png
├── .gitignore
├── requirements.txt
└── README.md
```

## 11. Limitations and Reproducibility

- The published risk scores represent a fixed historical snapshot and are not refreshed automatically.
- Historical risk estimates do not guarantee individual shipment outcomes.
- Operational risk categories and thresholds require further business validation.
- Historical model performance does not guarantee equivalent performance under future operational conditions.
- Observed relationships do not establish definitive causality.

This repository is presented as a documented analytical case study. The notebooks preserve the original execution results and methodology.

Full reproduction requires access to the original source datasets, a compatible PostgreSQL database and the corresponding project configuration.

The complete data pipeline, dashboard implementation and automation components are documented in the original team repository.

## 12. Project Walkthrough

In addition to my analytical and modeling responsibilities, I was responsible for scripting, presenting, narrating, recording and editing the final project walkthrough video in English.

The presentation communicates the business problem, data architecture, key analytical findings, predictive methodology and operational solution from a business-oriented perspective.

This contribution demonstrates my ability to translate technical concepts and analytical findings into accessible information for business stakeholders.

[Watch the FleetPulse Project Walkthrough](https://www.youtube.com/watch?v=0gMYiA8kkYg)

## 13. Team and Acknowledgments

FleetPulse was developed collaboratively during the DaAI Build Lab 1.0.

| Role | GitHub |
| --- | --- |
| Team Lead & Data Engineer | `@Funmisho` |
| Data Engineer / Analyst | `@babatunde-cp` |
| **Data Scientist / Analyst** | **[@jazbar9](https://github.com/jazbar9)** |
| AI Automation Specialist | `@benfyne` |

This repository highlights my individual contributions while recognizing the collective effort behind the complete FleetPulse solution.

---

**Jazmina Sanz**

Industrial Engineer | Data Analytist | Data Scientist

[GitHub Profile](https://github.com/jazbar9)