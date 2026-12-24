<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Data & Financial Analytics Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Focus-FP%26A%20%26%20Enterprise%20BI-0EA5E9?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Updated-December%202026-10B981?style=flat-square" alt="Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome Enterprise Data & Financial Analytics

**Curated Directory of Enterprise Business Intelligence (BI), FP&A Software, Semantic Metric Layers, OLAP Engines & Open-Source Financial Analytics Tools**  
*Focused on Financial Planning & Analysis (FP&A), P&L Reporting, Cash-Flow Forecasting, Spreadsheet-Style Modeling, and High-Performance Analytical Databases.*

**Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Data & Financial Analytics**. These platforms transform raw general ledger, ERP, CRM, and billing records into executive P&L statements, cash-flow forecasts, budget-vs-actual variance reports, multi-dimensional OLAP slice-and-dice models, and interactive boardroom dashboards.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Business Intelligence (BI) & Financial Analytics** market is estimated at **$45B–$55B+ in 2026**, growing at a steady ~10%–12% CAGR as CFOs and data teams modernize legacy spreadsheets into cloud-native FP&A, real-time cash-flow forecasting, and AI-assisted executive reporting.

The sector is **moderately concentrated at the top**—dominated by hyperscaler ecosystems (Microsoft Power BI/Fabric, Google Looker, Salesforce Tableau)—yet **highly fragmented across mid-market FP&A and vertical niches**, where specialized platforms (Datarails, Fathom, Phocas, Sigma Computing) and open-source OLAP/BI tools (Apache Superset, ClickHouse, DuckDB) thrive without a single winner-take-all monopoly.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power BI (Microsoft Fabric)](https://microsoft.com)** | Ubiquitous enterprise BI and financial reporting platform featuring Power Query ETL, DAX financial time-intelligence formulas, paginated statements, and Excel live-connect integration. | **$14/user/month** (Power BI Pro, billed annually) | **Free forever (Power BI Desktop / Fabric Free):** 1 GB model size limit, max 8 scheduled refreshes/day, personal "My Workspace" only (no cloud sharing/collaboration). | **~$3.0T–$3.5T+ market cap** (Microsoft) |
| **[Google Looker & Looker Studio](https://google.com)** | Enterprise BI and embedded analytics platform powered by LookML—ensuring standardized GAAP/SaaS revenue, ARR, and gross-margin definitions across every department. | **$9/user/project/month** (Looker Studio Pro); **$5,000/month** (Looker Standard, ~10 Standard + 2 Dev users) | **Free forever (Looker Studio):** Unlimited reports, up to 5 blended data sources, native Google connectors only, 12-hour refresh on some sources, single-user ownership. **Looker:** **90-day free trial** instance. | **Multi-trillion ($2.0T+) market cap** (Alphabet / Google) |
| **[Tableau (Salesforce)](https://tableau.com)** | Industry-leading visual analytics platform widely used by finance and executive teams for interactive revenue cohorts, margin waterfalls, and governed self-service exploration. | **$15/user/month** (Viewer), **$42/user/month** (Explorer), **$75/user/month** (Creator, billed annually) | **14-day free trial** for Tableau Desktop / Cloud. No permanent free tier for teams (Tableau Public is limited to public dashboards and local CSV/Excel files). | **~$250B+ market cap** (Salesforce; acquired Tableau for $15.7B) |
| **[Sage Data & Analytics](https://sage.com)** | Cloud data management and financial intelligence suite built for Sage ERPs automating multi-entity consolidation, pre-built P&L/balance sheet data models, and executive KPI reporting. | **~$1,000+/year** (custom quote based on users, ERP connectors, and cloud/on-prem deployment) | **No self-service free trial or free tier.** Evaluation requires a guided demo or structured proof-of-concept via a certified Sage partner. | **~£12B–£13B (~$15B–$16B) market cap**; **~$3.3B–$3.7B** annual revenue (The Sage Group plc) |
| **[Zoho Analytics](https://zoho.com)** | Self-service BI and financial data analytics platform featuring Zia AI insights, 500+ ERP/accounting connectors, automated financial ratios, and white-label embedded dashboards. | **$24/month** (Basic, billed annually; $30/month monthly) for 2 users & 500K rows | **Free forever:** 2 users, 10,000 rows, 5 workspaces, unlimited basic reports/dashboards. | **~$12B–$12.5B estimated valuation**; **~$1.4B–$1.5B** annual revenue (Zoho Corp) |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud-native analytics platform offering a familiar spreadsheet UI that compiles financial formulas directly into live SQL queries against billions of warehouse rows in Snowflake, Databricks, and BigQuery. | **~$300/month** (~$15,000+/year annual contracts) | **7-day free trial** with sample data or your own cloud data warehouse connection; production deployment requires a paid contract. | **$3B valuation**; **$200M+ ARR** |
| **[Fathom](https://fathomhq.com)** | Financial analysis, management reporting, and three-way cash-flow forecasting SaaS integrating directly with Xero, QuickBooks, and Sage for multi-entity consolidations and KPI tracking. | **$59/month** (Fathom Pro for 1 company); **$67/month** (Portfolio for up to 100 companies) | **14-day free trial** with full functionality (3-way cash-flow forecasting, consolidations, custom reporting) and unlimited users. | **Part of The Access Group** (multi-billion valuation enterprise software group) |
| **[Domo](https://domo.com)** | Cloud-native Business Intelligence and data experience platform uniting 1,000+ ERP/CRM connectors, Magic ETL pipelines, real-time executive cards, and mobile alerts. | **~$30,000/year** (entry-level credit-based consumption contracts, unlimited users) | **30-day free trial** with enterprise features, no credit card required, and no hard credit limits during evaluation (legacy freemium tier closed). | **$400M acquisition** (core AI/data platform by Progress Software); **~$317M** annual revenue |
| **[Datarails](https://datarails.com)** | Excel-native FP&A platform automating financial consolidation, budget-vs-actual variance analysis, month-end reporting packs, and scenario modeling without forcing finance teams out of spreadsheets. | **~$24,000/year** (entry Professional tier: ~2 finance users, 1 integration) | **No free trial or free tier.** Evaluation is conducted via sales demo and scoping. | **Private** (mid-market FP&A SaaS; ~$50M+ VC raised) |
| **[Phocas](https://phocassoftware.com)** | Cloud BI and FP&A analytics software purpose-built for wholesale, manufacturing, and retail enterprises to analyze P&L statements, rebates, inventory margins, and sales budgets. | **~$1,000/month** (entry-level core BI/FP&A package) | **No free trial or free tier.** Evaluation requires a customized live demo with sales. | **Private** (backed by Accel-KKR; upper-mid-market SaaS) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Ubiquitous open-source visualization and alerting suite supporting PostgreSQL, ClickHouse, and TimescaleDB for real-time payment volume, SaaS MRR, and treasury monitoring dashboards.

- **[OpenBB (`OpenBB-finance/OpenBB`)](https://github.com/OpenBB-finance/OpenBB)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenBB-finance/OpenBB?style=social&color=white)](https://github.com/OpenBB-finance/OpenBB/stargazers)  
  Leading open-source investment research and financial analytics platform integrating macroeconomic indicators, equity/FX market data, and customizable financial analyst workspaces.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Flagship enterprise-ready open-source Business Intelligence and data exploration platform featuring SQL Lab, a lightweight semantic layer, granular RBAC, row-level security, and 40+ visualizations.

- **[NocoDB (`nocodb/nocodb`)](https://github.com/nocodb/nocodb)** [![GitHub Repo stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source Airtable alternative that transforms PostgreSQL or MySQL into a collaborative spreadsheet interface for budgeting templates, department approvals, and financial rollups.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub Repo stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source enterprise business suite providing double-entry general ledger accounting, analytic cost-center accounting, dynamic financial reports, and pivot-table analytics.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub Repo stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source column-oriented OLAP database utilizing vectorized SIMD execution to power sub-second financial aggregations and transaction rollups across billions of ledger rows.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub Repo stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and self-service analytics suite enabling finance and operations teams to build visual queries, drill-through P&L dashboards, scheduled Slack/email pulses, and embedded charts.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Zero-dependency, vectorized in-process analytical SQL OLAP engine ideal for high-speed local financial modeling, Parquet ledger queries, and Python/R FP&A notebooks.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub Repo stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Full-featured open-source ERP and native accounting/BI suite offering multi-company P&L, Balance Sheet, Cash Flow, and budget variance reports.

- **[Actual Budget (`actualbudget/actual`)](https://github.com/actualbudget/actual)** [![GitHub Repo stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white)](https://github.com/actualbudget/actual/stargazers)  
  Local-first, privacy-focused open-source budgeting and cash-flow forecasting tool with envelope budgeting, bank sync, and multi-account reconciliation.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub Repo stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Lightweight, developer-loved open-source SQL query editor and dashboarding tool supporting 40+ databases, parameterized financial reports, scheduled refreshes, and threshold alerts.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub Repo stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, caching, and REST/GraphQL/SQL APIs for Excel, BI tools, and web apps.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering transformation framework for building tested, auditable revenue, COGS, and ARR data marts.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine designed to query massive financial data lakes and federated enterprise databases (Iceberg, PostgreSQL, Snowflake) at interactive speeds.

- **[Grist (`gristlabs/grist-core`)](https://github.com/gristlabs/grist-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern open-source relational spreadsheet-database hybrid combining Excel-compatible and Python formulas, relational tables, granular access rules, and dynamic financial charts.

- **[Perspective (`finos/perspective`)](https://github.com/finos/perspective)** [![GitHub Repo stars](https://img.shields.io/github/stars/finos/perspective?style=social&color=white)](https://github.com/finos/perspective/stargazers)  
  High-performance open-source streaming data visualization and WebAssembly pivot-table engine built in C++ and Rust for interactive financial grids, blotters, and risk analytics.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub Repo stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Code-first open-source Business Intelligence framework allowing FP&A analysts to build fast, reproducible board packs and financial reports using Markdown and SQL in Git.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub Repo stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively on `dbt`—turning version-controlled `dbt` models and financial metric definitions directly into governed self-service BI dashboards.

- **[Fava (`beancount/fava`)](https://github.com/beancount/fava)** [![GitHub Repo stars](https://img.shields.io/github/stars/beancount/fava?style=social&color=white)](https://github.com/beancount/fava/stargazers)  
  Clean, extensible web interface for Beancount double-entry plain-text accounting, offering interactive income statements, balance sheets, and portfolio tracking.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-Financial-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Financial-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Data & Financial Analytics**! 🙌  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own enterprise data stack
- 📢 **Share** it with your finance, FP&A, and data engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!

---

## 🤝 How to Contribute

1. Fork this repository
2. Add or update a SaaS platform or open-source project with accurate, verifiable details
3. Open a Pull Request!

---

## ⚠️ Disclaimer

Pricing, free tier limits, valuations, and GitHub Stars_Counts are subject to change over time. Always verify current terms directly with the respective vendor or repository.
