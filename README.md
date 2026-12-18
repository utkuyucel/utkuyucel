AI-native Data Engineer on GCP, in data since 2022. I build and run data platforms end to end with BigQuery, dbt, Apache Airflow and Terraform, focused on data governance, data quality, observability and cost.

My professional work lives in private company repositories: ELT and reverse ETL on a platform of 200+ Airflow DAGs running dbt on Kubernetes, a table lifecycle platform for a BigQuery warehouse of 9,000+ tables, and a migration from batch loads to event streaming on Pub/Sub. The projects below are my own.

## How I use AI

Agents do the legwork, I own the design, the review and the result. My daily setup is Claude Code with custom skills, hooks and MCP. At work, every pull request of mine passes an enforced AI code review that I measure with LLM evals.

## Projects

- [guarded-sql-mcp](https://github.com/utkuyucel/guarded-sql-mcp): MCP server that lets an AI agent query a DuckDB database through a policy, tested by attacking it: with all four guard layers on, 0 of 118 attack queries get through and all 15 honest queries still work.
- [Frostbyte](https://github.com/utkuyucel/Frostbyte): Python CLI that compresses, versions and restores large data files, local first, with tests and CI.
- [Catchme](https://github.com/utkuyucel/Catchme): real-time CDC pipeline from PostgreSQL to MySQL with Debezium, Kafka and Python, on Docker Compose.
- [bifx](https://github.com/utkuyucel/bifx): Borsa Istanbul Fear Index, a plugin-based pipeline that turns market, currency and sentiment data into a 0 to 100 score.
- [earthquake-tracker](https://github.com/utkuyucel/earthquake-tracker): earthquake data pipeline into PostgreSQL on AWS RDS with bronze and silver layers.
- [ibb-traffic-prediction](https://github.com/utkuyucel/ibb-traffic-prediction): collects Istanbul traffic data and predicts it with machine learning, in Docker.
- [fundratetracker](https://github.com/utkuyucel/fundratetracker): tracks Federal Reserve rate changes with scheduled ETL into PostgreSQL, FastAPI and a Plotly dashboard.

## Core stack

Python, SQL, BigQuery, dbt, Apache Airflow, Terraform, GCP, Git, Bash, Linux, Claude Code, MCP

[LinkedIn](https://www.linkedin.com/in/utku-yucel/)
