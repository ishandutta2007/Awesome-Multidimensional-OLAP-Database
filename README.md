![Awesome Multidimensional OLAP Database](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧊 Awesome-Multidimensional-OLAP-Database

## 🚀 Top Multidimensional OLAP Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cube-Based Modeling, In-Memory Planning Engines & Self-Hosted Analytical Databases*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multidimensional OLAP Databases**. These engines organize data into cubes, dimensions, and measures—optimizing for slice-and-dice analysis, drill-down, and what-if planning rather than transactional row-level access.

**Examples** include Oracle Essbase/Express, IBM Planning Analytics (TM1), Microsoft Analysis Services, Jedox, Pigment, Anaplan, ClickHouse, DuckDB, Apache Doris, Apache Druid, StarRocks, Apache Pinot, and their open-source equivalents.

**Open-source emphasis**: This category has a **genuine open-source presence**, though the tools solve different problems. **ClickHouse**, **DuckDB**, **Apache Doris**, **Apache Druid**, **StarRocks**, and **Apache Pinot** are **columnar analytical databases** optimized for high-concurrency aggregation over large datasets. **Epiphany** is the standout for **classic multidimensional OLAP**—an MIT-licensed, self-hostable in-memory server with cubes, hierarchies, MDX queries, write-back, and a rules engine. The gap versus SaaS is **managed enterprise planning workflows**—IBM TM1 and Pigment provide collaborative planning cycles, versioning, and governance that open-source OLAP engines approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **OLAP database and systems market** is estimated at **$15 billion to $28.5 billion** (with the narrower OLAP tools segment around **$4.6 billion**), projected to grow at ~9–10% CAGR toward **$54.2 billion** over the next decade. The sector exhibits a **hybrid market structure**: **concentrated at the top** among enterprise and cloud giants (Microsoft, IBM, Oracle) that control core corporate deployments, while **highly fragmented** across modern real-time columnar engines and open-source analytical databases competing for developer and data-engineering mindshare.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Analysis Services](https://www.microsoft.com/)** | **Multidimensional OLAP server** with cubes, dimensions, measure groups, partitions, and aggregations. **Query languages**: MDX and DMX; **protocol**: XMLA. | **$0.13–$0.24/hour** (~$98–$175/month) for Developer (D1) tier; **$0.38/hour** (~$280/month) for Basic (B1) tier | **30-day free trial** via Azure Free Account with **$200 in free credits** (no always-free tier) | **~$245B+ annual revenue** (Microsoft) |
| **[IBM Planning Analytics (TM1)](https://www.ibm.com/)** | **In-memory multidimensional functional database engine** for enterprise planning—cubes, dimensions, real-time calculation, write-back, security, and governance. | **$825–$1,050/month** (Essentials plan, 16 GB + 5 base users); additional users **$75–$95+/user/month** | **30-day free trial** with pre-built sample models, Planning Analytics Workspace, and Excel integration | **~$62B+ annual revenue** (IBM) |
| **[Oracle Essbase / Express](https://www.oracle.com/)** | **The original multidimensional OLAP engine**—cubes, dimensions, measures, and MDX-style analysis optimized for trend and pattern analysis. | **~$80/user/month** (estimated user-based subscription) or OCI Universal Credits; OAC Professional starts at **$16/user/month** | **30-day free trial** via Oracle Cloud Free Tier with **$300 in free credits** (no standalone product-specific free tier) | **~$53B+ annual revenue** (Oracle) |
| **[Anaplan](https://www.anaplan.com/)** | **Connected planning platform** with **Anaplan XL Reporting Web Edition**—publish Excel reports to the web with OLAP functionality in the browser. | **$30,000–$50,000/year** for small/single-use-case deployments | **No free tier or self-service free trial**; requires a contracted proof-of-concept or guided demo via sales | **$10.4B valuation** (acquired by Thoma Bravo; ~$592M prior public annual revenue) |
| **[Pigment](https://www.pigment.com/)** | **Multi-dimensional sparse real-time calculation engine** called **Graphite** with Dimensions, Transaction Lists, Metrics, and versioning. | **~$35,000/year** minimum entry (~$30k–$50k/year base fee + $2k–$4k/year per model builder) | **14-day free trial** with AI-driven starter model setup (no credit card required; no permanent free tier) | **$2.3B valuation** (~$100M ARR) |
| **[Jedox](https://www.jedox.com/)** | **In-memory OLAP engine** with integrated data pipelines—ERP/CRM/HR/supply chain data flows into Jedox Modeler and OLAP cubes. | **~$160/user/month** (estimated starting seat price; custom enterprise tiers) | **No self-service free trial or free tier**; requires a personalized live demo or guided proof-of-concept via sales | **~$53.4M–$100M estimated annual revenue** (private; ~$130M–$150M raised) |

## 🛠️ Open-Source GitHub Projects

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **Columnar OLAP database** for petabyte-scale analytics with high ingestion rates. **Architecture**: LSM-tree-based MergeTree engines, **vectorized query execution** with optional code compilation, aggressive data pruning. **Best for**: high-performance analytical queries on tables with trillions of rows and hundreds of columns.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  **In-process analytical SQL database** designed for fast local OLAP workloads without external server setup. **Best for**: embedded analytics, data science workflows, and querying Parquet/CSV/Arrow datasets directly.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  **Modern MPP analytical database** for real-time OLAP, high-concurrency point queries, and lakehouse federation. **Best for**: unified real-time reporting, ad-hoc multidimensional analysis, and high-throughput ingestion.

- **[Apache Druid](https://github.com/apache/druid)** [![GitHub stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  **Real-time analytics database** for fast slice-and-dice OLAP queries on large datasets. **Key features**: columnar storage, distributed cluster scaling to trillions of records, **Roaring/CONCISE bitmap indexes**, and **time-based partitioning**. **Best for**: high-insert-rate event data needing sub-second to few-second query latencies.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  **Next-generation MPP database** for real-time analytics—**fully vectorized engine**, cost-based optimizer (CBO), and **intelligent materialized views**. **Best for**: teams wanting sub-second multi-table joins with real-time updates and high concurrency.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  **Real-time distributed OLAP datastore** purpose-built for **low-latency, high-throughput user-facing analytics**. **Best for**: personalized dashboards, anomaly detection, and ad-hoc exploration at hundreds of thousands of QPS.

- **[Apache Kylin](https://github.com/apache/kylin)** [![GitHub stars](https://img.shields.io/github/stars/apache/kylin?style=social&color=white)](https://github.com/apache/kylin/stargazers)  
  **Distributed analytical data warehouse** with **pre-calculated OLAP cubes** on big data frameworks. **Best for**: sub-second SQL/MDX queries over petabyte-scale data lakes using cube pre-aggregation.

- **[chDB](https://github.com/chdb-io/chdb)** [![GitHub stars](https://img.shields.io/github/stars/chdb-io/chdb?style=social&color=white)](https://github.com/chdb-io/chdb/stargazers)  
  **ClickHouse embedded as an in-process OLAP engine** (inspired by DuckDB)—pass source and result data between database and application without copying. **Best for**: developers wanting ClickHouse performance embedded in Python/Go/Rust/Node applications.

- **[Cubes](https://github.com/DataBrewery/cubes)** [![GitHub stars](https://img.shields.io/github/stars/DataBrewery/cubes?style=social&color=white)](https://github.com/DataBrewery/cubes/stargazers)  
  **Lightweight Python OLAP framework** and HTTP server for multidimensional modeling, slicing, dicing, and drill-down over relational databases. **Best for**: lightweight Python-based cube modeling and RESTful OLAP APIs.

- **[Mondrian](https://github.com/pentaho/mondrian)** [![GitHub stars](https://img.shields.io/github/stars/pentaho/mondrian?style=social&color=white)](https://github.com/pentaho/mondrian/stargazers)  
  **Classic open-source ROLAP (Relational OLAP) engine** written in Java, executing **MDX queries** against relational databases with XMLA support. **Best for**: traditional BI stacks needing MDX/XMLA cube semantics over SQL warehouses.

- **[Epiphany](https://github.com/WilliamSmithEdward/Epiphany)** [![GitHub stars](https://img.shields.io/github/stars/WilliamSmithEdward/Epiphany?style=social&color=white)](https://github.com/WilliamSmithEdward/Epiphany/stargazers)  
  **Self-hostable, in-memory multidimensional OLAP server** (MIT)—**the closest open-source equivalent to TM1/Planning Analytics**. **Modeling**: cubes over dimensions with numeric, consolidated, and string elements; **Model-as-code** in Git. **Query**: MDX-based subsets, views, and **pivot grid with write-back**. **Best for**: teams wanting a self-hosted, TM1-style OLAP server with write-back, MDX, and Git-versioned models.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Classic multidimensional OLAP vs. columnar analytical databases are distinct**: Oracle Essbase, IBM TM1, Microsoft Analysis Services, Jedox, Pigment, and Epiphany are **cube-based OLAP engines**—they model data as dimensions and measures with MDX-style querying and write-back for planning. Apache Druid, ClickHouse, StarRocks, Apache Doris, DuckDB, and Apache Pinot are **columnar analytical databases**—they optimize for high-concurrency aggregation over large datasets but do not provide cube modeling or write-back planning.
- **Druid does not support low-latency updates of existing records**: It supports streaming inserts but **not streaming updates**—updates are done using background batch jobs.
- **TM1 and Planning Analytics are not interchangeable terms**: **TM1 is the functional database engine**; **IBM Planning Analytics is the integrated business planning application** powered by TM1.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multidimensional-OLAP-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multidimensional-OLAP-Database&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Multidimensional-OLAP-Database**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new OLAP tools or benchmarks
- 📢 **Sharing** it with your data engineering and FP&A community

☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

**Made for data architects, FP&A teams, and developers evaluating multidimensional OLAP and analytical database infrastructure.**
