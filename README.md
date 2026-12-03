<p align="center">
  <img src="assets/banner.svg" alt="Awesome Automated Data Lineage Banner — Open-Source Data Lineage, SQL Parsers, Data Catalogs & SaaS Platforms" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5855F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Data-Lineage/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Data-Lineage/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Automated-Data-Lineage?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧬 Awesome Automated Data Lineage

> 🌟 **Top Automated Data Lineage (Open-Source & SaaS)** — Star this repository if you find it useful!

A curated, SEO-friendly directory of the best **open-source automated data lineage tools**, **OpenLineage runtime event collectors**, **modern data catalogs**, **SQL & dbt column-level lineage parsers**, **data observability platforms**, and **enterprise SaaS data lineage solutions**. Whether you are building end-to-end data governance, impact analysis, root-cause debugging, or AI/ML provenance, this guide helps you choose the right stack.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [📡 Open Lineage Standards & Runtime Lineage Collectors](#-open-lineage-standards--runtime-lineage-collectors)
  - [📚 Modern Open-Source Data Catalogs with Automated Lineage](#-modern-open-source-data-catalogs-with-automated-lineage)
  - [🔍 SQL & dbt Column-Level Static Lineage Parsers](#-sql--dbt-column-level-static-lineage-parsers)
  - [⚙️ Data Transformation & Orchestration Engines with Native Lineage](#️-data-transformation--orchestration-engines-with-native-lineage)
  - [🛡️ Data Observability, Quality & Impact Analysis Tools](#️-data-observability-quality--impact-analysis-tools)
  - [🏛️ Enterprise Data Governance, Provenance & Metadata Repositories](#️-enterprise-data-governance-provenance--metadata-repositories)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
  - [💼 Commercial SaaS Data Lineage Comparison](#-commercial-saas-data-lineage-comparison)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

> All open-source repositories below are sorted by **GitHub Stars (descending)** within each category.

### 📡 Open Lineage Standards & Runtime Lineage Collectors

* **[OpenLineage](https://openlineage.io)** [![GitHub stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers) — Linux Foundation / LFAI & Data open standard for metadata and lineage collection, capturing real-time dataset, job, and run events across Airflow, Spark, dbt, and Flink.
* **[Marquez](https://marquezproject.ai)** [![GitHub stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers) — Open-source metadata service and reference implementation for OpenLineage that collects, aggregates, and visualizes end-to-end data pipeline lineage graphs.
* **[Apache Atlas](https://atlas.apache.org)** [![GitHub stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers) — Scalable, extensible open-source governance and metadata framework for Hadoop and enterprise data lakes providing automated lineage tracking and classification.
* **[Spline (Spark Lineage)](https://absaoss.github.io/spline/)** [![GitHub stars](https://img.shields.io/github/stars/AbsaOSS/spline?style=social&color=white)](https://github.com/AbsaOSS/spline/stargazers) — Open-source data lineage tracking and visualization agent designed specifically for Apache Spark data pipelines.

### 📚 Modern Open-Source Data Catalogs with Automated Lineage

* **[OpenMetadata](https://open-metadata.org)** [![GitHub stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers) — Unified open-source platform for data discovery, automated column-level lineage, data quality, observability, and collaboration powered by JSON Schemas.
* **[DataHub](https://datahubproject.io)** [![GitHub stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers) — Leading open-source metadata platform enabling automated end-to-end table and column-level lineage, data discovery, observability, and governance across modern data stacks.
* **[Amundsen (Lyft)](https://amundsen.io)** [![GitHub stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers) — Open-source data discovery and metadata engine engineered for indexing data resources, tables, dashboards, and upstream/downstream lineage.
* **[Databook (Pinterest)](https://github.com/pinterest/databook)** [![GitHub stars](https://img.shields.io/github/stars/pinterest/databook?style=social&color=white)](https://github.com/pinterest/databook/stargazers) — Open-source metadata management and data lineage platform built by Pinterest to surface dataset ownership, schema, and lineage.
* **[Magda](https://magda.io)** [![GitHub stars](https://img.shields.io/github/stars/magda-io/magda?style=social&color=white)](https://github.com/magda-io/magda/stargazers) — Open-source federated data catalog system providing automated metadata harvesting, search, and provenance tracking across enterprise data sources.
* **[Tokern Data Lineage](https://tokern.io)** [![GitHub stars](https://img.shields.io/github/stars/tokern/data-lineage?style=social&color=white)](https://github.com/tokern/data-lineage/stargazers) — Open-source tool parsing query logs from Snowflake, BigQuery, Redshift, and Postgres to reconstruct column-level data lineage graphs.

### 🔍 SQL & dbt Column-Level Static Lineage Parsers

* **[dbt-core (Data Build Tool)](https://getdbt.com)** [![GitHub stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) — Industry-standard open-source SQL transformation framework that automatically compiles Directed Acyclic Graphs (DAGs) and interactive lineage docs for every model, source, and exposure.
* **[SQLGlot](https://sqlglot.com)** [![GitHub stars](https://img.shields.io/github/stars/tobymao/sqlglot?style=social&color=white)](https://github.com/tobymao/sqlglot/stargazers) — No-dependency Python SQL parser, transpiler, and optimizer featuring a built-in column-level lineage tracer across 20+ SQL dialects.
* **[SQLMesh](https://sqlmesh.com)** [![GitHub stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers) — Next-generation open-source data transformation and modeling framework offering native column-level lineage, virtual data environments, and impact analysis.
* **[SQLLineage](https://sqllineage.readthedocs.io)** [![GitHub stars](https://img.shields.io/github/stars/reata/sqllineage?style=social&color=white)](https://github.com/reata/sqllineage/stargazers) — Open-source SQL lineage analysis tool powered by Python that parses complex SQL scripts and renders interactive table- and column-level lineage diagrams.
* **[dbt-osmosis](https://github.com/z3z1ma/dbt-osmosis)** [![GitHub stars](https://img.shields.io/github/stars/z3z1ma/dbt-osmosis?style=social&color=white)](https://github.com/z3z1ma/dbt-osmosis/stargazers) — Open-source utility for automatically propagating column-level documentation and lineage metadata downstream across dbt projects.

### ⚙️ Data Transformation & Orchestration Engines with Native Lineage

* **[Apache Airflow](https://airflow.apache.org)** [![GitHub stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers) — Leading open-source workflow orchestrator featuring built-in OpenLineage integration to automatically emit task-level input/output dataset lineage.
* **[Dagster](https://dagster.io)** [![GitHub stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers) — Asset-centric open-source data orchestrator built around Software-Defined Assets, giving engineers native end-to-end asset lineage and dependency tracking out of the box.
* **[Prefect](https://www.prefect.io)** [![GitHub stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers) — Modern Python workflow orchestration platform with event-driven observability, artifact tracking, and pipeline dependency lineage.
* **[Kestra](https://kestra.io)** [![GitHub stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers) — Declarative open-source orchestration and scheduling platform featuring visual topology graphs and execution dependency lineage across data workflows.
* **[Apache NiFi](https://nifi.apache.org)** [![GitHub stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers) — Visual open-source dataflow automation system offering granular, real-time data provenance and event-level lineage tracking for every record passing through pipelines.

### 🛡️ Data Observability, Quality & Impact Analysis Tools

* **[Great Expectations](https://greatexpectations.io)** [![GitHub stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers) — Leading open-source Python framework for validating, documenting, and profiling data across pipeline stages to safeguard downstream lineage consumers.
* **[Soda Core](https://soda.io)** [![GitHub stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers) — Open-source data reliability and testing framework for validating data quality checks across upstream and downstream pipeline dependencies.
* **[Elementary Data](https://elementary-data.com)** [![GitHub stars](https://img.shields.io/github/stars/elementary-data/elementary?style=social&color=white)](https://github.com/elementary-data/elementary/stargazers) — Open-source data observability and dbt-native anomaly detection platform providing automated impact analysis and lineage-aware alerting.

### 🏛️ Enterprise Data Governance, Provenance & Metadata Repositories

* **[Pachyderm](https://www.pachyderm.com)** [![GitHub stars](https://img.shields.io/github/stars/pachyderm/pachyderm?style=social&color=white)](https://github.com/pachyderm/pachyderm/stargazers) — Data-centric pipeline platform combining Git-like data versioning with immutable data lineage and provenance for ML and analytics.
* **[Egeria (ODPi / Linux Foundation)](https://egeria-project.org)** [![GitHub stars](https://img.shields.io/github/stars/odpi/egeria?style=social&color=white)](https://github.com/odpi/egeria/stargazers) — Open-source metadata and governance ecosystem providing automated metadata exchange and lineage synchronization across heterogeneous enterprise tools.

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global automated data lineage and active metadata management market is estimated at roughly **$1.5B–$2.5B** (part of the broader $10B+ data governance and observability ecosystem), growing rapidly at ~18–22% CAGR driven by cloud data warehouse adoption, AI/ML governance, and regulatory compliance. The sector is **moderately fragmented**: while enterprise incumbents (Collibra, Alation, IBM/Manta) and modern cloud-native leaders (Atlan, Monte Carlo) hold significant share, there is no winner-take-all monopoly, with specialized SQL parsers, open-source standards (OpenLineage, DataHub), and warehouse-native catalogs (Snowflake Horizon, Databricks Unity Catalog) competing across different stack layers.

### 💼 Commercial SaaS Data Lineage Comparison

> Sorted by **Company Size (Revenue / Valuation, descending)**.

| Platform | Description | Starting Price | Free Tier / Free Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Data Lineage (Foundry)](https://palantir.com)** | Enterprise data integration and ontology platform providing interactive, granular end-to-end data lineage, impact analysis, and transformation provenance across pipelines. | **$1,000,000+/yr** (enterprise Foundry contracts; UK G-Cloud lists £1 discovery/trial scopes) | **Free AIP Developer Tier** (sandboxed developer console for AI/ontology prototyping; core enterprise Foundry has no self-serve free trial) | **~$150B+ Market Cap** (~$2.8B+ annual revenue) |
| **[IBM Automatic Data Lineage (Manta)](https://ibm.com)** | Enterprise automated lineage scanner analyzing complex SQL, ETL scripts, stored procedures, and BI reports down to the column level. | **$50,000+/yr** (IBM enterprise licensing based on scanned metadata objects & connectors) | **30-day guided enterprise POC** (scoped to select database/ETL connectors via IBM sales) | **~$200B+ Market Cap** (~$62B+ annual revenue; acquired Manta in 2023) |
| **[Collibra Data Lineage](https://collibra.com)** | Enterprise data intelligence cloud providing automated technical and business lineage, impact analysis, and regulatory compliance mapping. | **$170,000/yr** (AWS Marketplace base 12-month enterprise platform package) | **14–30 day scoped POC** (sales-assisted enterprise evaluation; no self-serve free tier) | **$5.25B Valuation** (~$100M–$150M+ ARR) |
| **[Alation](https://alation.com)** | Enterprise data intelligence and catalog platform featuring automated cross-system lineage, behavioral usage analytics, and AI-assisted data governance. | **$60,000/yr** (AWS/Azure Marketplace baseline catalog package; full deployments $198,000+/yr) | **14–30 day guided POC** (sales-led sandbox environment with Alation Consumption Units; no self-serve free tier) | **$1.7B Valuation** (~$100M+ ARR) |
| **[Monte Carlo](https://montecarlodata.com)** | End-to-end Data Observability platform utilizing automated field- and table-level lineage to trace upstream root causes and downstream BI dashboard blast radius. | **$50,000/yr** (starting enterprise observability tier based on tables & data volume) | **14–30 day scoped POC** (sales-qualified trial connected to staging/prod warehouse; no self-serve free tier) | **$1.6B Valuation** (~$80M+ ARR) |
| **[Atlan](https://atlan.com)** | Active metadata platform and modern data catalog offering automated column-level lineage across warehouses, BI tools, dbt, and AI models with collaborative governance. | **$120,000/yr** (Azure Marketplace baseline entry package; scales by assets & seats) | **14–30 day guided POC** (custom sales-assisted trial environment; no self-serve free tier) | **$750M Valuation** (~$35M–$45M+ ARR) |
| **[CastorDoc (Coalesce Catalog)](https://castordoc.com)** | Automated data catalog and AI assistant mapping column-level lineage across cloud data warehouses, dbt, and BI tools. | **$10,000/yr** (Cloud Starter plan) | **14-day free trial** (full catalog & lineage sync for 1 warehouse + BI tool) | **~$15M+ Funding** (~$3M–$5M ARR; acquired by Coalesce) |
| **[Select Star](https://selectstar.com)** | Automated data discovery and governance platform that parses SQL query logs and BI metadata to map end-to-end column-level lineage and popularity metrics. | **$270/mo** (~$3,240/yr billed annually for small teams) | **14-day free trial** (up to 1 data warehouse & BI integration upon request) | **~$15M Series A** (~$3M–$6M ARR) |
| **[Secoda](https://secoda.co)** | AI-powered all-in-one data catalog, lineage, monitoring, and documentation platform connecting warehouses, transformation tools, and BI dashboards automatically. | **$99/mo** (Starter/Team tier; scales with seats & integrations) | **14-day free trial** (no credit card required; connects up to 2 data sources) | **~$14M Series A** (~$2M–$4M ARR) |

---

## 🤝 Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request to add new open-source data lineage tools, SQL parsers, or SaaS platforms.

## ☕ Support

Thank you for checking out **Awesome Automated Data Lineage**! If you found this repository helpful, please consider giving it a ⭐ **star**, **forking** it, or **sharing** it with your data engineering & governance community.

If you'd like to support the ongoing curation and maintenance of this list, you can [buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007).

## Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Data-Lineage&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Data-Lineage&type=date&legend=top-left)

## 📄 License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the authors have waived all copyright and related or neighboring rights to this work.
