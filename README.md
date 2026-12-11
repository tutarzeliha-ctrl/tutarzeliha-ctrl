# Hi, I'm Zeliha 👋

Analytics Engineer with 8+ years in e-commerce operations. I build tested,
monitored data pipelines and care about numbers people can trust.

🌐 [Portfolio](https://tutarzeliha-ctrl.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/zeliha-tutar/) · 📄 [CV](https://tutarzeliha-ctrl.github.io/assets/Zeliha_Tutar_CV.pdf)

## Featured projects

**[ask-the-metrics](https://github.com/tutarzeliha-ctrl/ask-the-metrics)**:
Ask e-commerce metrics in plain English. An LLM (Groq) picks from metrics defined in dbt MetricFlow; it never writes SQL, and every change is measured by an eval set.

- **v0.1 Assistant:** a validator rejects unknown metrics, bad dates, unsafe filter values and categories that don't exist in the data, so "Sneakers" is refused instead of reading as zero sales.
- **v0.1 Eval:** 25 questions in 13 categories; gpt-oss-120b and gpt-oss-20b both 25/25. A ranking rule fixed one failure and broke an older question; the outdated expectation was fixed and the question was not reworded.
- **v0.1 Safety + CI:** hidden instructions are ignored and flagged, scored on every question (0 false alarms); CI runs offline tests and checks the eval set itself, with no API keys.

**[ecom-elt-platform](https://github.com/tutarzeliha-ctrl/ecom-elt-platform)**:
Terraform → BigQuery → dbt → GitHub Actions on Google Cloud, on the public thelook_ecommerce dataset.

- **v0.1 Infrastructure:** datasets, a least-privilege dbt identity and a budget, all in Terraform; dbt-runner was denied (403) writing raw and allowed writing ci, tested with its own identity.
- **v0.2 Load + dbt:** partitioned raw layer (the same one-month query scans 58× less) and an incremental mart; a deliberately broken incremental filter ran "OK" and only the reconciliation test failed it.
- **v0.3 Keyless CI:** GitHub Actions authenticates through Workload Identity Federation, no service account key; every run checks that dbt-runner still cannot write raw.
- **v0.3.1 Slim CI:** production deploy on merge; a pull request built 10 of 28 nodes, reading unchanged models from production (`--defer`).
- **v0.4 Cost + rebuild:** measured spend 0.28% of the free tier; a 10 GiB daily query cap refused a query when set to 0; all 30 resources destroyed and rebuilt from code without edits.
- **v0.5 Metric layer:** six metrics defined once in MetricFlow; net revenue, gross revenue and orders matched independent SQL for 2019–2026 (24 of 24 values); CI compiles every metric, because validation alone passed a misspelled dimension.

**[realtime-cdc-lakehouse](https://github.com/tutarzeliha-ctrl/realtime-cdc-lakehouse)**:
PostgreSQL → Debezium → Kafka → DuckDB/Parquet → dbt → Airflow, running locally in Docker.

- **v1.0 CDC:** transactional consumer; replaying the topic from the start produced no duplicate rows (verified live).
- **v1.1 Analytics:** dbt models, SCD2 snapshot and daily status history, reconciled with the published snapshot.
- **v1.2 Orchestration:** Airflow freshness and connector checks; a stopped consumer and a stopped connector both raised alerts in live tests.
- **v1.3 CI:** GitHub Actions runs 53 tests and a dbt build on every push; a deliberately broken test turned it red.
- **v1.4 Dead letters:** a bad message is stored with its offset and error, and the stream continues.
- **v1.5–v1.6 Slot monitoring + heartbeat:** Airflow alerts when PostgreSQL keeps too much WAL; a 60-second heartbeat released 15.6 MB on its own in about 6 minutes.

## Other projects

| Project | What it shows |
| :--- | :--- |
| [sepetix-dbt-analytics](https://github.com/tutarzeliha-ctrl/sepetix-dbt-analytics) | dbt staging/mart models and tests on e-commerce data |
| [ecommerce-retention-analytics](https://github.com/tutarzeliha-ctrl/ecommerce-retention-analytics) | dbt + BigQuery retention models, snapshot and CI |
| [enterprise-data-observability](https://github.com/tutarzeliha-ctrl/enterprise-data-observability) | Airflow data quality checks, Streamlit dashboard, optional Slack alerts |
| [data-quality-airflow-pipeline](https://github.com/tutarzeliha-ctrl/data-quality-airflow-pipeline) | Medallion pipeline with Polars, DuckDB and quality gates |
| [agentic-data-quality](https://github.com/tutarzeliha-ctrl/agentic-data-quality) | Prototype: rule-based checks with LLM explanations |

All projects are portfolio work, built locally or on free tiers, on synthetic
or public data. Each README lists what was tested and what was not.

## Stack

**Core:** SQL · Python · dbt · Airflow · BigQuery

**Used in projects:** Terraform · Google Cloud · MetricFlow · Groq (LLM) · PostgreSQL · Kafka · Debezium · DuckDB · Docker · PySpark · Streamlit · GitHub Actions
