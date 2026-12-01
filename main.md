::: center
**DAYIM SHAH**\
Bengaluru, India dayimshah321@gmail.com +91 70068 19661 [LinkedIn](#)
[GitHub](#) [Portfolio](#)
:::

# Experience {#experience .unnumbered}

**Python Intern, Kodnest**May 2026 to Present

- Developed Python scripts to automate data processing and repetitive
  tasks.

- Used Pandas and NumPy for data manipulation, cleaning, and analysis.

- Worked with SQL databases to retrieve, update, and manage structured
  data.

- Applied debugging and problem-solving techniques to improve code
  quality and efficiency.

# Education {#education .unnumbered}

**Vellore Institute of Technology**2022 to 2026

B.Tech Computer Science and Engineering; GPA: 7.75

**Shemford Futuristic**2019 to 2021

Higher Secondary (12th); 91.2

# Skills {#skills .unnumbered}

  -------------------------- ---------------------------------------------------------------------------------------------------------------------
  **Languages**              Python, SQL, TypeScript
  **Data Engineering**       Apache Kafka, Debezium, Apache Airflow, Apache Iceberg, dbt, Snowflake, Spark/PySpark, ETL/ELT, CDC
  **Cloud & Infra**          AWS (S3, DynamoDB, RDS, Lambda), Azure (ADLS Gen2, Cosmos DB, Databricks), Terraform, Docker, CI/CD, GitHub Actions
  **Databases & Modeling**   PostgreSQL, MySQL, Redis; Dimensional Modeling, SCD Type-2, Partitioning, Parquet, Medallion Architecture
  **Analytics & BI**         Cohort / Funnel / Retention Analysis, A/B Testing, Power BI (DAX), FastAPI, React
  -------------------------- ---------------------------------------------------------------------------------------------------------------------

# Projects {#projects .unnumbered}

**Pulse: Real-Time Cross-Cloud Streaming Analytics**[Live Demo](#)
[GitHub](#)

- Built a live pipeline streaming events from AWS to Azure through Kafka
  that guarantees **no record is lost or duplicated**, even when a
  worker crashes mid-transfer, by writing to a ledger before committing
  Kafka offsets and verifying it by replaying the full stream and
  observing zero duplicates.

- Added a cross-cloud reconciliation check that **blocks publishing
  unless both clouds' event counts and revenue totals match exactly**,
  so the dashboard can never surface silently-wrong numbers.

- Processed \~50K events across a 30-day window through a Bronze,
  Silver, and Gold lakehouse (raw JSON to Parquet to served metrics),
  with funnels, revenue trends, and retention cohorts.

- Provisioned the full two-cloud stack as code (Terraform) and ran it
  unattended 24/7 via GitHub Actions, feeding a live Next.js dashboard.

**Rewind: Safe Backfill Orchestration for Time-Partitioned Data**[Live
Demo](#) [GitHub](#)

- Built an engine that safely reprocesses historical data by
  reprocessing **only the partitions that need it** and excluding the
  live-owned window, so backfills never double-count against the live
  pipeline.

- Made publishing **idempotent and all-or-nothing** via a content-keyed
  ledger and atomic pointer-swap, gated by a reconciliation check (row
  counts, key-set diff, control totals) that blocks any data-losing
  publish.

- Delivered end to end as a FastAPI service, CLI, and Next.js control
  room over Kafka + Debezium CDC + an Airflow DAG, Dockerized and
  deployed.

- Covered with a 40-test suite that injects crashes, concurrency, and
  faults to **prove the pipeline recovers without data loss**.

**Prism: Product Analytics Platform**[Live Demo](#) [GitHub](#)

- Built a full analytics stack (warehouse, API, dashboard) over **1.1M
  events in a 13-table PostgreSQL warehouse**, answering retention,
  funnel, cohort, and revenue questions with an A/B-testing layer
  (statistical significance, power analysis).

- Planted known patterns in generated data and verified the SQL layer
  rediscovered them blind; wrote **330 invariant-based tests** (rules
  the numbers must always obey) instead of hardcoded values, so they
  hold as data changes.

- Served results through a Redis-cached FastAPI into a React dashboard,
  plus a Power BI model for churn, ARPU, and lifetime value, deployed on
  Neon, Render, and Vercel.

# Certifications {#certifications .unnumbered}

- **AWS Certified Cloud Practitioner** (cloud services, architecture,
  security, pricing models)

- **Oracle Cloud Infrastructure Foundations Associate** (compute,
  networking, storage, IAM)
