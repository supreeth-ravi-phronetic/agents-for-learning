# Agent 19: Data Intelligence Pipeline

**Tier:** 4 – Advanced Platform  
**Difficulty:** Expert

## Objective
Create an internal agent that ingests analytics events, quality checks them, enriches the records with business context, and writes back to multiple destinations (knowledge base, warehouse, dataset) for downstream governance and search.

## Core Concepts Reinforced
1. **Batch / Pipeline Automation** – treat the agent as a streaming worker triggered by queues/webhooks.  
2. **Knowledge Base Write-Back** – convert structured insights into Markdown that other agents retrieve.  
3. **Dataset + Evaluation** – continuously benchmark tagging and anomaly detection.  
4. **Tool Observability** – log latency, retries, and failure metrics per step.

## Pipeline Flow
1. Receive webhook with event batch (`dataset`, `anomalies`, `owner`).  
2. Validate schema + PII compliance.  
3. Enrich with business metadata (team, KPI mapping).  
4. Summarize anomalies + recommended actions.  
5. Persist to:
   - Knowledge base `data-quality-notebook`.  
   - Dataset `data-intel-benchmark`.  
   - Warehouse table via tool.

## Assignment Steps

### 1. Tools
| Tool | Purpose |
| --- | --- |
| `validateSchema(dataset_id)` | Checks column types, missing fields. |
| `scanPII(records)` | Returns findings + severity. |
| `fetchKpiContext(metric_id)` | Maps metrics to owners/SLOs. |
| `writeKnowledgeEntry(markdown)` | Adds entry to KB. |
| `writeWarehouseRecord(record)` | Upserts structured JSON to analytics DB. |

### 2. Agent Configuration
- Name: `DataIntelligence`.  
- Prompt instructions: ingest JSON payload, run validation, call tools in order, and output sections `Summary`, `Risks`, `Next Actions`, `Metadata`.  
- Require citations referencing knowledge base IDs or tool outputs.  
- For critical PII findings, automatically add `alert=true` flag so downstream workflows can trigger paging.

### 3. Knowledge Base Format
```
## {{dataset_name}} – {{date}}
- Owner: ...
- Schema Issues: ...
- PII Findings: ...
- KPI Impact: ...
- Recommended Fix:
```
Ensure each entry stores `source_id` to allow retrieval by compliance or analytics agents later.

### 4. Dataset & Evaluation
- Convert 12 processed batches into dataset `data-intel-benchmark`.  
- Evaluate `gpt-4o` vs `sonnet-3.5` with temps 0.1/0.2 focusing on: citation accuracy, risk classification consistency, and JSON validity.  
- Schedule evaluations weekly; log results as trace attachments.

### 5. Deployment & API
- Expose HTTPS endpoint `/data/intelligence` secured with HMAC.  
- Provide sample payload + CLI ingestion script.  
- Enable chat bubble “Quality Inbox” that lets stakeholders query the latest findings using the knowledge base entries.

## Challenge
- Support multimodal attachments (CSV, chart screenshots) by invoking an OCR/vision tool before summarizing.  
- Automatically trigger downstream evaluations whenever a new dataset row is added.  
- Add a Livekit Meet “data review” mode that narrates key anomalies and opens tickets via tool if severity exceeds thresholds.
