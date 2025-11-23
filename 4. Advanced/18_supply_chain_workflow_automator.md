# Agent 18: Supply Chain Workflow Automator

**Tier:** 4 – Advanced Platform  
**Difficulty:** Advanced

## Objective
Coordinate a medium-complex workflow that triages supply-chain incidents: ingest telemetry, reconcile inventory mismatches, notify vendors, and update ERP/BI systems. The agent must plan → act → validate and expose progress through chat, API, and webhooks.

## Core Concepts Reinforced
1. **Plan / Act / Validate Templates** – enforce reasoning for multi-step ops.  
2. **Tool Chaining** – warehouse query, vendor API, ERP update, notification hooks.  
3. **Agent-as-API** – triggered by alerts or schedulers.  
4. **Trace Tagging & Datasets** – convert runs into evaluation-ready data.

## Workflow Scenario
“Whenever a SKU’s actual inventory deviates from forecast by >5%, investigate causes, contact the vendor if necessary, and push a mitigation plan to the ERP.”

## Assignment Steps

### 1. Register Tools
| Tool | Purpose |
| --- | --- |
| `fetchInventoryDelta(sku)` | Returns forecast vs actual, warehouse data, sensor anomalies. |
| `queryPurchaseOrders(sku)` | Lists open POs, expected arrival, vendor contacts. |
| `notifyVendor(vendor_id, message)` | Sends structured incident note, returns ticket ID. |
| `updateERPAdjustment(payload)` | Writes recommended transfer/production change. |
| `postOpsAlert(channel, summary)` | Sends recap to Slack/Teams.

### 2. Prompt & Plan Template
```
Plan:
1. Call fetchInventoryDelta.
2. If deviation < threshold, exit with status "monitor".
3. Otherwise queryPurchaseOrders for context.
4. Diagnose root cause + decide mitigation.
5. If vendor delay suspected, call notifyVendor.
6. Call updateERPAdjustment with transfer/production plan.
7. Post Ops alert with summary + next checks.
Validation:
- Retry a failing tool once.
- If ERP reject, roll back and flag human review.
```
Require final JSON:
```json
{
  "sku": "...",
  "deviation_percent": 12.4,
  "root_cause": "vendor_delay",
  "actions": ["expedite PO-123", "transfer 400 units"],
  "vendor_ticket": "VND-99",
  "erp_status": "submitted|failed|skipped"
}
```

### 3. Surfaces
- **Chat Builder:** allow planners to run ad-hoc investigations; include quick buttons ("Reconcile now", "Skip vendor notification").  
- **API/Webhook:** document `POST /ops/supply-chain/analyze` schema; stream step-by-step updates to a webhook for dashboards.  
- **Notifications:** use `postOpsAlert` to publish summary + data tables.

### 4. Traces, Dataset, Evaluation
- Tag traces with `workflow_version`, `sku`, `deviation_percent`, tools invoked.  
- Mark final outputs as editable to curate dataset `supply-chain-automator`.  
- Evaluation: compare `gpt-4o` (temp 0.2) vs `sonnet-3.5` (temp 0.15) scoring tool order accuracy, JSON validity, mitigation completeness.  
- Document failure reasons (e.g., missing vendor_id) and guardrail updates.

### 5. Deployment Guidance
- Enable API key rotation for partner systems.  
- Provide sample Terraform/snippet showing how to trigger agent nightly.  
- Publish read-only dashboard (website auto-publish) summarizing last 10 incidents.

## Challenge
- Add branch for `critical_facility=true`: agent must schedule Livekit Meet with plant managers and attach transcript to the trace.  
- Store latency per tool in metadata and graph mean vs p95 in analytics.  
- Offer paid marketplace tier that unlocks automatic ERP updates while free tier only suggests actions.
