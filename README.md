# Business Performance BI Pipeline

An end-to-end big data pipeline that processes 500,000+ records using PySpark on Databricks, loads structured data into Snowflake, and delivers Power BI and Tableau dashboards for cross-functional business reporting — with documented data quality validation at every stage.

Built as part of **BAN 5600: Advanced Big Data Computing and Programming**, Clark University.

---

## Problem Statement

Organizations generate large volumes of operational data across multiple systems, but raw data is rarely usable for decision-making without significant cleaning, transformation, and validation. This project builds a reproducible pipeline that takes raw, large-scale data and turns it into trustworthy, decision-ready dashboards.

---

## What This Does

```
Raw Data (500K+ records) → PySpark (Databricks) → Power BI / Tableau Dashboards
```

- Ingests and processes 500,000+ records using PySpark on Databricks
- Applies data cleaning, transformation, and quality validation at each pipeline stage
- Builds Power BI and Tableau dashboards for cross-functional stakeholder reporting
- Documents transformation logic and data lineage to support replication with new data sources
- Explored Snowflake for structured data storage as part of the broader pipeline evaluation

---

## Dataset

Due to GitHub file size limitations, the full dataset is hosted on Google Drive:

**[Download Dataset](https://drive.google.com/file/d/1FS1mPo1-vVOnnoZKC8saGPxDhSveJiM5/view?usp=drive_link)**

The dataset is provided in Excel format and is used for preprocessing, modeling, and evaluation in both Google Colab and Ubuntu (PySpark) environments.

---

## Repository Structure

```
advance_big_data/
├── notebooks/        # PySpark processing and analysis notebooks
├── data/             # Sample data (full dataset via Google Drive link above)
├── dashboards/       # Power BI / Tableau dashboard files and exports
├── docs/             # Documentation and data dictionary
└── README.md
```

---

## Technologies Used

**Big Data Processing:** PySpark, Databricks
**Visualization:** Power BI (DAX), Tableau
**Query & Validation:** SQL
**Also Explored:** Snowflake (data storage evaluation)

---

## Skills Demonstrated

- **Big Data Processing** — Building scalable PySpark pipelines on Databricks to process 500K+ records
- **Data Engineering** — End-to-end pipeline: extraction, transformation, and validation for downstream use
- **Data Quality Assurance** — Implementing validation checks at each pipeline stage to ensure downstream accuracy
- **Business Intelligence** — Translating large datasets into actionable dashboards for cross-functional stakeholders
- **Documentation & Reproducibility** — Mapping data lineage and transformation logic for replication

---

## License

MIT — use freely, attribution appreciated.
