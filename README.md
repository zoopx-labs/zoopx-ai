<div align="center">
  <img src="zoopx.png" alt="ZoopX Logo" width="120" />
  <h1>ZoopX AgentOps on Databricks</h1>
  <p>Autonomous SRE agent for Web3 and cloud estates, built 100% on Databricks.</p>
  <a href="https://github.com/zoopx-labs/zoopx-ai">GitHub Repo</a>
</div>

## About
ZoopX AgentOps is an autonomous DevOps/SRE agent that observes telemetry, reasons over system state, and executes safe actions with human-in-the-loop approvals. This repository contains the Databricks-first implementation artifacts: Delta Live Tables pipelines, Workflows, Model Serving assets, Vector Search indexing jobs, and operational notebooks.

## What we’re building
- End-to-end ingestion and enrichment using Databricks DLT + Autoloader (notification mode)
- Knowledge RAG over runbooks/SOPs with Vector Search
- Reasoning via Databricks Model Serving (instruction-tuned LLM)
- Human-in-the-loop approvals (Slack) integrated with Workflows
- Safe tooling adapters for Terraform/GCP/Prometheus with audit logs
- Dashboards in Databricks SQL for SLOs and operations

## Project structure (Databricks-native)
```
/Agentic AI
├─ notebooks/          # Enrich, Reason, Execute notebooks (dev friendly)
├─ dlt/                # Delta Live Tables pipelines (bronze/silver/gold)
├─ workflows/          # Workflow JSON/YAML definitions, jobs API payloads
├─ tools/              # Python adapters (Terraform, GCP SDK, Prometheus)
├─ sql/                # Databricks SQL queries and dashboard JSON
├─ repos/              # Synced runbooks/SOPs repo mounting guidance
├─ ZoopX-AI.md         # High-Level Design (HLD)
├─ ZoopXAI_LLD.md      # Low-Level Designs (LLDs)
├─ README.md           # This file
└─ .gitignore
```

## Quick start (Databricks)
1. Create or select a Unity Catalog-enabled workspace.
2. Sync your runbooks/SOPs Git repository into Databricks Repos.
3. Import notebooks from `notebooks/` and configure a cluster.
4. Configure DLT pipeline from `dlt/` with Pub/Sub notification mode.
5. Deploy Model Serving endpoint; create Vector Search index for knowledge base.
6. Create a Workflow referencing the Enrich → Reason → Approve → Execute notebooks.
7. Connect Slack app credentials via Databricks Secrets; test approval flow.

## Environments
- dev → staging → prod; separate workspaces/projects recommended.
- Use Secrets for credentials; avoid plaintext configs.

## Repository
- GitHub: https://github.com/zoopx-labs/zoopx-ai.git

## License
TBD by ZoopX Labs.
