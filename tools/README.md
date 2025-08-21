# Tools Adapters

This folder will contain lightweight, audited wrappers around external tools and APIs, callable from Databricks notebooks or Workflows.

Planned adapters:
- query_prometheus.py
- terraform_adapter.py
- gcp_sdk_adapter.py

All adapters must be idempotent, validate inputs against JSON Schema, and log results to Delta.
