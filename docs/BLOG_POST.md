# Grounding Enterprise AI Agents with Google Cloud Knowledge Catalog & OKF v0.2

## Overview
Unstructured policies and cryptic schema codes (`cust_tier_cd`, `rev_adj_flg`, `chnl_src_id`) cause ungrounded analytical agents to misclassify Enterprise VIP customers and include reversed POS transactions in Net Revenue.

## Architecture Implemented (`agenticadk-515706`)
1. **Data Profiling & AutoDQ:** Verified structural hygiene across `auraretail_ds.customers`, `auraretail_ds.orders`, and `auraretail_ds.support_tickets`.
2. **Unstructured Semantic Trust Signals:** Ingested FY2026 policy PDFs and Markdown charters into GCS (`agenticadk-515706-auraretail-kc-signals`) and exposed them via BigQuery Object Table `obj_policy_documents`.
3. **Business Glossary (`us-central1`):** Published standardized retail KPIs (`Net Revenue`, `Enterprise VIP Customer`, `30-Day VIP Refund Exception`, `Revenue Adjustment Flag`).
4. **Bounded Context Set (`auraretail-churn-context` in `us`):** Deployed 9 `OKF v0.2` semantic assets via `@google-cloud/kcmd` and verified runtime retrieval through `LookupContext` and the Knowledge Catalog Remote MCP server (`https://dataplex.googleapis.com/mcp`).
