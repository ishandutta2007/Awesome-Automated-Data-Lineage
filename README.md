# Awesome-Automated-Data-Lineage

# Awesome Automated Data Lineage [![Awesome](https://awesome.re)](https://awesome.re)



Top Automated Data Lineage (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source automated data lineage software, open lineage standards & runtime event collectors (OpenLineage / Marquez alternatives), modern data catalogs & metadata platforms (DataHub / OpenMetadata / Amundsen alternatives), SQL & dbt static column-level lineage parsers (SQLGlot / SQLLineage), data governance & provenance engines, and commercial SaaS data lineage platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Open Lineage Standards & Runtime Lineage Collectors (OpenLineage / Marquez)](#open-lineage-standards--runtime-lineage-collectors-openlineage--marquez)

  - [Modern Open-Source Data Catalogs with Automated Lineage (Atlan / Alation / Collibra Alternatives)](#modern-open-source-data-catalogs-with-automated-lineage-atlan--alation--collibra-alternatives)

  - [SQL & dbt Column-Level Static Lineage Parsers](#sql--dbt-column-level-static-lineage-parsers)

  - [Data Transformation & Orchestration Engines with Native Lineage](#data-transformation--orchestration-engines-with-native-lineage)

  - [Data Observability, Quality & Impact Analysis Tools (Monte Carlo Alternatives)](#data-observability-quality--impact-analysis-tools-monte-carlo-alternatives)

  - [Enterprise Data Governance, Provenance & Metadata Repositories](#enterprise-data-governance-provenance--metadata-repositories)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Open Lineage Standards & Runtime Lineage Collectors (OpenLineage / Marquez)



* [OpenLineage](https://openlineage.io) - Linux Foundation / LFAI & Data open standard for metadata and lineage collection, capturing real-time dataset, job, and run events across Airflow, Spark, dbt, and Flink. ([Source Code](https://github.com))

* [Marquez](https://marquezproject.ai) - Open-source metadata service and reference implementation for OpenLineage that collects, aggregates, and visualizes end-to-end data pipeline lineage graphs. ([Source Code](https://github.com))

* [Apache Atlas](https://apache.org) - Scalable, extensible open-source governance and metadata framework for Hadoop and enterprise data lakes providing automated lineage tracking and classification. ([Source Code](https://github.com))

* [Spline (Spark Lineage)](https://github.io) - Open-source data lineage tracking and visualization agent designed specifically for Apache Spark data pipelines. ([Source Code](https://github.com))



### Modern Open-Source Data Catalogs with Automated Lineage (Atlan / Alation / Collibra Alternatives)



* [DataHub](https://datahubproject.io) - Leading open-source metadata platform enabling automated end-to-end table and column-level lineage, data discovery, observability, and governance across modern data stacks. ([Source Code](https://github.com))

* [OpenMetadata](https://open-metadata.org) - Unified open-source platform for data discovery, automated column-level lineage, data quality, observability, and collaboration powered by JSON Schemas. ([Source Code](https://github.com))

* [Amundsen (Lyft)](https://amundsen.io) - Open-source data discovery and metadata engine engineered for indexing data resources, tables, dashboards, and upstream/downstream lineage. ([Source Code](https://github.com))

* [Magda](https://magda.io) - Open-source federated data catalog system providing automated metadata harvesting, search, and provenance tracking across enterprise data sources. ([Source Code](https://github.com))

* [metaphor / Tokern Data Lineage](https://github.com) - Open-source tool parsing query logs from Snowflake, BigQuery, Redshift, and Postgres to reconstruct column-level data lineage graphs.



### SQL & dbt Column-Level Static Lineage Parsers



* [SQLGlot](https://sqlglot.com) - No-dependency Python SQL parser, transpiler, and optimizer featuring a built-in column-level lineage tracer across 20+ SQL dialects. ([Source Code](https://github.com))

* [SQLLineage](https://readthedocs.io) - Open-source SQL lineage analysis tool powered by Python that parses complex SQL scripts and renders interactive table- and column-level lineage diagrams. ([Source Code](https://github.com))

* [dbt-core (Data Build Tool)](https://getdbt.com) - Industry-standard open-source SQL transformation framework that automatically compiles Directed Acyclic Graphs (DAGs) and interactive lineage docs for every model, source, and exposure. ([Source Code](https://github.com))

* [SQLMesh](https://sqlmesh.com) - Next-generation open-source data transformation and modeling framework offering native column-level lineage, virtual data environments, and impact analysis. ([Source Code](https://github.com))

* [dbt-osmosis](https://github.com) - Open-source utility for automatically propagating column-level documentation and lineage metadata downstream across dbt projects.



### Data Transformation & Orchestration Engines with Native Lineage



* [Dagster](https://dagster.io) - Asset-centric open-source data orchestrator built around Software-Defined Assets, giving engineers native end-to-end asset lineage and dependency tracking out of the box. ([Source Code](https://github.com))

* [Apache Airflow (with OpenLineage Provider)](https://apache.org) - Leading open-source workflow orchestrator featuring built-in OpenLineage integration to automatically emit task-level input/output dataset lineage. ([Source Code](https://github.com))

* [Apache NiFi](https://apache.org) - Visual open-source dataflow automation system offering granular, real-time data provenance and event-level lineage tracking for every record passing through pipelines. ([Source Code](https://github.com))

* [Kestra](https://kestra.io) - Declarative open-source orchestration and scheduling platform featuring visual topology graphs and execution dependency lineage across data workflows. ([Source Code](https://github.com))



### Data Observability, Quality & Impact Analysis Tools (Monte Carlo Alternatives)



* [Elementary Data](https://elementary-data.com) - Open-source data observability and dbt-native anomaly detection platform providing automated impact analysis and lineage-aware alerting. ([Source Code](https://github.com))

* [Soda Core](https://soda.io) - Open-source data reliability and testing framework for validating data quality checks across upstream and downstream pipeline dependencies. ([Source Code](https://github.com))

* [Great Expectations](https://greatexpectations.io) - Leading open-source Python framework for validating, documenting, and profiling data across pipeline stages to safeguard downstream lineage consumers. ([Source Code](https://github.com))



### Enterprise Data Governance, Provenance & Metadata Repositories



* [Egeria (ODPi / Linux Foundation)](https://egeria-project.org) - Open-source metadata and governance ecosystem providing automated metadata exchange and lineage synchronization across heterogeneous enterprise tools. ([Source Code](https://github.com))

* [Pachyderm (Community / Open Core)](https://github.com) - Data-centric pipeline platform combining Git-like data versioning with immutable data lineage and provenance for ML and analytics.



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global automated data lineage and active metadata management market is estimated at roughly **$1.5B–$2.5B** (part of the broader $10B+ data governance and observability ecosystem), growing rapidly at ~18–22% CAGR driven by cloud data warehouse adoption, AI/ML governance, and regulatory compliance. The sector is **moderately fragmented**: while enterprise incumbents (Collibra, Alation, IBM/Manta) and modern cloud-native leaders (Atlan, Monte Carlo) hold significant share, there is no winner-take-all monopoly, with specialized SQL parsers, open-source standards (OpenLineage, DataHub), and warehouse-native catalogs (Snowflake Horizon, Databricks Unity Catalog) competing across different stack layers.

* [Palantir Data Lineage (Foundry)](https://palantir.com) - Enterprise data integration and ontology platform providing interactive, granular end-to-end data lineage, impact analysis, and transformation provenance across pipelines.

* [Atlan](https://atlan.com) - Active metadata platform and modern data catalog offering automated column-level lineage across warehouses, BI tools, dbt, and AI models with collaborative governance.

* [Monte Carlo](https://montecarlodata.com) - End-to-end Data Observability platform utilizing automated field- and table-level lineage to trace upstream root causes and downstream BI dashboard blast radius.

* [Alation](https://alation.com) - Enterprise data intelligence and catalog platform featuring automated cross-system lineage, behavioral usage analytics, and AI-assisted data governance.

* [Collibra Data Lineage](https://collibra.com) - Enterprise data intelligence cloud providing automated technical and business lineage, impact analysis, and regulatory compliance mapping.

* [Select Star](https://selectstar.com) - Automated data discovery and governance platform that parses SQL query logs and BI metadata to map end-to-end column-level lineage and popularity metrics.

* [Secoda](https://secoda.co) - AI-powered all-in-one data catalog, lineage, monitoring, and documentation platform connecting warehouses, transformation tools, and BI dashboards automatically.

* [IBM Automatic Data Lineage (formerly Manta)](https://ibm.com) - Enterprise automated lineage scanner analyzing complex SQL, ETL scripts, stored procedures, and BI reports down to the column level.

* [CastorDoc (Coalesce Catalog)](https://castordoc.com) - Automated data catalog and AI assistant mapping column-level lineage across cloud data warehouses, dbt, and BI tools.
