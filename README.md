# Awesome-Multidimensional-OLAP-Database

# Top Multidimensional OLAP Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cube-Based Modeling, In-Memory Planning Engines & Self-Hosted Analytical Databases*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multidimensional OLAP Databases**. These engines organize data into cubes, dimensions, and measures—optimizing for slice-and-dice analysis, drill-down, and what-if planning rather than transactional row-level access.

**Examples** include Oracle Essbase/Express, IBM Planning Analytics (TM1), Microsoft Analysis Services, Jedox, Pigment, Anaplan, Apache Druid, ClickHouse, StarRocks, Apache Pinot, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though the tools solve different problems. **Apache Druid**, **ClickHouse**, **StarRocks**, and **Apache Pinot** are **columnar analytical databases** optimized for high-concurrency aggregation over large datasets—Druid for real-time slice-and-dice , ClickHouse for petabyte-scale vectorized SQL , StarRocks for MPP multi-table joins , and Pinot for user-facing real-time analytics . **Epiphany** is the standout for **classic multidimensional OLAP**—an MIT-licensed, self-hostable in-memory server with cubes, hierarchies, MDX queries, write-back, and a rules engine . The gap versus SaaS is **managed enterprise planning workflows**—IBM TM1 and Pigment provide collaborative planning cycles, versioning, and governance that open-source OLAP engines approximate but do not fully replicate .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Essbase / Express](https://www.oracle.com/)**  
  **The original multidimensional OLAP engine**—cubes, dimensions, measures, and MDX-style analysis . Optimized for trend and pattern analysis across intersecting business variables like sales, marketing, and finance.

- **[IBM Planning Analytics (TM1)](https://www.ibm.com/)**  
  **In-memory multidimensional functional database engine** for enterprise planning—cubes, dimensions, real-time calculation, write-back, security, and governance . **TM1 is the engine; Planning Analytics is the application**—users interact via PAW (Planning Analytics Workspace) and Excel .

- **[Microsoft Analysis Services](https://www.microsoft.com/)**  
  **Multidimensional OLAP server** with cubes, dimensions, measure groups, partitions, and aggregations . **Query languages**: MDX (Multidimensional Expressions) and DMX (Data Mining Extensions); **protocol**: XMLA .

- **[Jedox](https://www.jedox.com/)**  
  **In-memory OLAP engine** with integrated data pipelines—ERP/CRM/HR/supply chain data flows directly into the Jedox Modeler and OLAP cubes for real-time forecasting, reporting, and simulation . **Self-service data integration** lets finance connect and transform data without IT support .

- **[Pigment](https://www.pigment.com/)**  
  **Multi-dimensional sparse real-time calculation engine** called **Graphite**—smart dependency orchestrator recalculates relevant blocks when inputs change . **Core primitives**: Dimensions (analytical axes), Transaction Lists (transactional data), Metrics (formulas and inputs) . **Planning cycle/versioning**: Version dimension for actuals, plan, forecast .

- **[Anaplan](https://www.anaplan.com/)**  
  **Connected planning platform** with **Anaplan XL Reporting Web Edition**—publish Excel reports to the web with OLAP functionality in the browser . Select members and drill down directly in the browser .

## Open-Source GitHub Projects

- **[Epiphany](https://github.com/WilliamSmithEdward/Epiphany)**  
  **Self-hostable, in-memory multidimensional OLAP server** (MIT)—**the closest open-source equivalent to TM1/Planning Analytics** . **Modeling**: cubes over dimensions with numeric, consolidated, and string elements; alternate rollups; weighted consolidations; attributes and aliases . **Model-as-code**: entire model is canonical human-readable text—the Git source of truth . **Calculation**: rules engine with compiled, on-demand evaluation; **automatic feeder inference** with under/over-feed validation; **calculation provenance ("explain")** shows stored values, rules, and consolidation path behind a cell . **Query**: MDX-based subsets, views, and cellsets; **pivot grid with write-back**; live change notifications over WebSocket . **Automation**: TypeScript ETL flows; scheduled jobs with durable run ledger; **per-user sandboxes**—copy-on-write overlays where rules recompute over proposed changes before commit or discard . **Performance**: ~17 bytes per numeric leaf cell; ~13M cells/sec/core bulk load; ~37 ns/op point read . **Best for**: teams wanting a self-hosted, TM1-style OLAP server with write-back, MDX, and Git-versioned models.

- **[Apache Druid](https://github.com/apache/druid)**  
  **Real-time analytics database** for fast slice-and-dice OLAP queries on large datasets . **Key features**: columnar storage, distributed cluster scaling to trillions of records, **Roaring/CONCISE bitmap indexes** for fast filtering, **time-based partitioning**, approximate algorithms (count-distinct, quantiles), automatic summarization at ingest . **Best for**: high-insert-rate event data needing sub-second to few-second query latencies—**not for low-latency updates of existing records** .

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)**  
  **Columnar OLAP database** for petabyte-scale analytics with high ingestion rates . **Architecture**: LSM-tree-based MergeTree engines, **vectorized query execution** with optional code compilation, aggressive data pruning . **Query language**: SQL dialect with nested data types, aggregation, and window functions . **Best for**: high-performance analytical queries on tables with trillions of rows and hundreds of columns.

- **[StarRocks](https://github.com/StarRocks/starrocks)**  
  **Next-generation MPP database** for real-time analytics—**fully vectorized engine**, cost-based optimizer (CBO), and **intelligent materialized views** . **Scenarios**: OLAP multi-dimensional analytics, real-time analytics via **Primary Key table** for real-time updates, high-concurrency user-facing analytics . **Unified analytics**: data lakes and warehouses in one system; external catalogs for lakehouse data . **Best for**: teams wanting sub-second multi-table joins with real-time updates and high concurrency.

- **[Apache Pinot](https://github.com/apache/pinot)**  
  **Real-time distributed OLAP datastore** purpose-built for **low-latency, high-throughput user-facing analytics** . **Ingestion**: streaming (Kafka, Kinesis) or batch (HDFS, S3, ADLS, GCS)—data immediately queryable . **Scale**: hundreds of thousands of queries per second; consistent performance based on cluster size and QPS threshold . **Best for**: user-facing real-time analytics—personalized dashboards, anomaly detection, ad-hoc exploration .

### Additional Strong Open-Source Options

- **chDB** — ClickHouse embedded as an in-process OLAP engine (inspired by DuckDB)—pass source and result data between database and application without copying . **Best for**: developers wanting ClickHouse performance embedded in their application.
- **DuckDB** — In-process analytical database (referenced in ClickHouse architecture paper as inspiration for chDB)—embedded OLAP for local analytics .

**Frameworks for building custom systems**: For **classic multidimensional OLAP with cubes, MDX, and write-back**, **Epiphany** provides a self-hosted TM1-style server with Git-versioned models and calculation provenance . For **real-time slice-and-dice over event data**, **Apache Druid** offers time-based partitioning and bitmap indexes—accepting no low-latency updates . For **petabyte-scale SQL analytics**, **ClickHouse** delivers vectorized execution and aggressive pruning . For **multi-table joins with real-time updates**, **StarRocks** provides CBO and intelligent materialized views . For **user-facing high-concurrency analytics**, **Apache Pinot** is purpose-built for sub-second queries at hundreds of thousands of QPS . **No open-source project matches IBM TM1's integrated planning workflows** (PAW, Excel, governance) or **Pigment's collaborative planning cycle with versioning and dependency orchestration** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Classic multidimensional OLAP vs. columnar analytical databases are distinct**: Oracle Essbase, IBM TM1, Microsoft Analysis Services, Jedox, Pigment, and Epiphany are **cube-based OLAP engines**—they model data as dimensions and measures with MDX-style querying and write-back for planning . Apache Druid, ClickHouse, StarRocks, and Apache Pinot are **columnar analytical databases**—they optimize for high-concurrency aggregation over large datasets but do not provide cube modeling or write-back planning . These solve different problems and are often combined.
- **Druid does not support low-latency updates of existing records**: It supports streaming inserts but **not streaming updates**—updates are done using background batch jobs . If you need real-time record updates, consider StarRocks (Primary Key table) or a transactional database.
- **Epiphany's performance numbers are self-reported**: ~17 bytes/cell, ~13M cells/sec/core bulk load, ~37 ns/op point read are **release-mode measurements on a development machine**—indicative, not guaranteed . CI enforces the bytes-per-cell budget.
- **TM1 and Planning Analytics are not interchangeable terms**: **TM1 is the functional database engine**—multidimensional data model, calculation logic, write-back, security . **IBM Planning Analytics is the integrated business planning application** powered by TM1—users interact via PAW and Excel . Open-source Epiphany is the engine, not the full planning application experience.

---

**Made for data architects, FP&A teams, and developers evaluating multidimensional OLAP and analytical database infrastructure.**  
Let's make OLAP choices more open, model-aware, and honestly scoped.
