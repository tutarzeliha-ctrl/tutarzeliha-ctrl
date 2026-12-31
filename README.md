# Hi, I'm Zeliha 👋

Analytics Engineer with 8+ years in e-commerce operations. I build tested,
monitored data pipelines and care about numbers people can trust.

🌐 [Portfolio](https://tutarzeliha-ctrl.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/zeliha-tutar/) · 📄 [CV](https://tutarzeliha-ctrl.github.io/assets/Zeliha_Tutar_CV.pdf)

## Featured projects

**[ask-the-metrics](https://github.com/tutarzeliha-ctrl/ask-the-metrics)**:
Ask e-commerce metrics in plain English. An LLM (Groq) picks from metrics defined in dbt MetricFlow; it never writes SQL, and every change is measured by an eval set.

- **v0.1 Assistant:** a validator rejects unknown metrics, bad dates, unsafe filter values and categories that don't exist in the data, so "Sneakers" is refused instead of reading as zero sales.
- **v0.1 Safety + CI:** hidden instructions are ignored and flagged, scored on every question (0 false alarms); CI runs offline tests and checks the eval set itself, with no API keys.
- **v0.2 Rules file:** metric definitions, default filters and prohibitions live in one `METRICS_CONTEXT.md` that the model reads on every question; 30 questions, both models 30/30.
- **v0.3 Rankings:** top-N questions answered by MetricFlow ordering, not by the model; ties at the cut are reported instead of silently dropped; a comparison default rule and retries on invalid JSON; 35 questions, gpt-oss-120b and gpt-oss-20b both 35/35.
- **v0.4 Evaluation harness:** 35/35 was measured on the questions the prompt was tuned on, so the set grew to 102 with a 32-question holdout that is never used for tuning. Every run logs tokens, latency and cost to MLflow. gpt-oss-120b scored 70/70 on two dev runs and 32/32 on the holdout; gpt-oss-20b missed the ignored-instruction flag on the same two questions in all three runs, so 120b stays the default at about 2.7× the cost.

**[ecom-elt-platform](https://github.com/tutarzeliha-ctrl/ecom-elt-platform)**:
Terraform → BigQuery → dbt → GitHub Actions on Google Cloud, on the public thelook_ecommerce dataset, with a Power BI report and a Databricks port reconciled against it, a model served with FastAPI and tracked in MLflow, and the same least-privilege setup on Azure.

- **v0.1 Infrastructure:** datasets, a least-privilege dbt identity and a budget, all in Terraform; dbt-runner was denied (403) writing raw and allowed writing ci, tested with its own identity.
- **v0.2 Load + dbt:** partitioned raw layer (the same one-month query scans 58× less) and an incremental mart; a deliberately broken incremental filter ran "OK" and only the reconciliation test failed it.
- **v0.3 Keyless CI:** GitHub Actions authenticates through Workload Identity Federation, no service account key; every run checks that dbt-runner still cannot write raw.
- **v0.3.1 Slim CI:** production deploy on merge; a pull request built 10 of 28 nodes, reading unchanged models from production (`--defer`).
- **v0.4 Cost + rebuild:** measured spend 0.28% of the free tier; a 10 GiB daily query cap refused a query when set to 0; all 30 resources destroyed and rebuilt from code without edits.
- **v0.5 Metric layer:** six metrics defined once in MetricFlow; net revenue, gross revenue and orders matched independent SQL for 2019–2026 (24 of 24 values); CI compiles every metric, because validation alone passed a misspelled dimension.
- **v0.5.1 Power BI:** a one-page dashboard on the mart whose DAX measures repeat the metric layer's status rules; 6 of 6 values match BigQuery SQL.
- **v0.5.2 Databricks port:** the same raw data as Delta tables in bronze / silver / gold; 4 of 4 row counts and 6 of 6 values match BigQuery; an idempotent `MERGE` (181,018 rows, then 0 on re-runs), a `CHECK` constraint that rejects unknown statuses, and a recovery drill where a deleted 18,047 rows left net revenue unchanged and `RESTORE` brought every value back.
- **v0.6 Model serving:** a baseline return model served with FastAPI in a non-root Docker image (p95 8 ms locally); 9 API tests and a container smoke test run in CI on every pull request.
- **v0.7 MLflow:** training runs tracked and the best one registered; moving the `champion` alias changed the served model with no code change.
- **v0.8 Azure:** ADLS Gen2, Key Vault and a managed identity in Terraform; the identity can write to one container and read one secret, and tests run as that identity were refused listing the other container and reading the other secret (`ForbiddenByRbac`). Destroyed and rebuilt from code with the same four results.
- **v0.8.1 Keyless CI on Azure:** GitHub Actions signs in as the app's identity with OIDC, no stored secret, and checks 2 allowed and 2 refused actions on every change to main. The first two runs failed for real reasons (an OIDC subject that carries owner and repo IDs, and GitHub's `bash -e` ending the step on an expected refusal); both are fixed and documented.

**[realtime-cdc-lakehouse](https://github.com/tutarzeliha-ctrl/realtime-cdc-lakehouse)**:
PostgreSQL → Debezium → Kafka → DuckDB/Parquet → dbt → Airflow, running locally in Docker; since v2.1 the same topic also feeds ClickHouse.

- **v1.0 CDC:** transactional consumer; replaying the topic from the start produced no duplicate rows (verified live).
- **v1.1 Analytics:** dbt models, SCD2 snapshot and daily status history, reconciled with the published snapshot.
- **v1.2 Orchestration:** Airflow freshness and connector checks; a stopped consumer and a stopped connector both raised alerts in live tests.
- **v1.3 CI:** GitHub Actions runs 53 tests and a dbt build on every push; a deliberately broken test turned it red.
- **v1.4 Dead letters:** a bad message is stored with its offset and error, and the stream continues.
- **v1.5–v1.6 Slot monitoring + heartbeat:** Airflow alerts when PostgreSQL keeps too much WAL; a 60-second heartbeat released 15.6 MB on its own in about 6 minutes.
- **v2.0.1 Baseline:** profiled before optimising; throughput fell from 45.0 to 24.6 msg/s as the table grew, and the bottleneck moved from DuckDB writes to the Parquet export.
- **v2.0.2 Micro-batching:** one transaction, export and commit per batch; 6.5× throughput at batch 100 (8.6× at 500), paid for with higher latency (p50 0.7 s → 1.7 s), measured and documented.
- **v2.0.3 Backpressure:** at 100 rows/s for 60 s the backlog stayed in Kafka (max lag 150 vs 1,844 one at a time) and consumer memory stayed at 47–53 MB; 6,000/6,000 rows verified.
- **v2.0.4 Crash recovery:** forced crashes at four points in the commit path, each predicted and passed; random process kills ended with 6,000/6,000 rows, no loss, no duplicates.
- **Maintenance (Dec 2026):** a test with the same order changed twice in one batch reproduced an internal error in DuckDB 0.10.0; DuckDB 2.0.1 passes it and the full suite (103 tests). CI also runs `ruff check` and `ruff format --check`.
- **v2.1 ClickHouse:** a `ReplacingMergeTree` versioned by Kafka offset, with delete flags, fed by a Kafka engine table; missing orders backfilled from the Parquet snapshot at version 0 (a second run added nothing); reconciled against PostgreSQL with a full outer join: 7 of 7 orders, no differences. Not yet read by dbt or Airflow.

## Other projects

| Project | What it shows |
| :--- | :--- |
| [sepetix-dbt-analytics](https://github.com/tutarzeliha-ctrl/sepetix-dbt-analytics) | dbt staging/mart models and tests on e-commerce data |
| [ecommerce-retention-analytics](https://github.com/tutarzeliha-ctrl/ecommerce-retention-analytics) | dbt + BigQuery retention models, snapshot and CI |
| [data-quality-airflow-pipeline](https://github.com/tutarzeliha-ctrl/data-quality-airflow-pipeline) | Medallion pipeline with Polars, DuckDB and quality gates |
| [agentic-data-quality](https://github.com/tutarzeliha-ctrl/agentic-data-quality) | Prototype: rule-based checks with LLM explanations |

All projects are portfolio work, built locally or on free tiers, on synthetic
or public data. Each README lists what was tested and what was not.

## Stack

**Core:** SQL · Python · dbt · Airflow · BigQuery

**Used in projects:** Terraform · Google Cloud · Azure · MetricFlow · Databricks / Delta Lake · Power BI (DAX) · FastAPI · MLflow · Groq (LLM) · PostgreSQL · Kafka · Debezium · DuckDB · ClickHouse · Docker · PySpark · Streamlit · GitHub Actions
