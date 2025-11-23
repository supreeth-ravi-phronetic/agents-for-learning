# Agent 16: Regulatory Compliance API

**Tier:** 4 – Advanced Platform  
**Difficulty:** Advanced / Business

## Objective
Expose a compliance analyst agent as a monetized API that ingests policies, regulations, and internal controls, then returns actionable gap reports that other products or workflows can consume.

## Core Concepts Reinforced
- **Agent as API** – sync + streaming HTTPS endpoints with scoped keys.  
- **Knowledge Base Uploads** – regulations, internal policies, historical audits.  
- **Marketplace Monetization** – tiered pricing + developer margins.  
- **Trace → Dataset → Evaluation** – ensure reliability before charging.

## Assignment Steps

### 1. Define the Solution
- Name: `RegShieldAPI`.  
- Inputs: `industry`, `jurisdiction`, `policy_excerpt`, `evidence_links`.  
- Output JSON:
```json
{
  "risk_score": 0-100,
  "violations": [
    {"clause": "...", "impact": "high", "remediation": "...", "source_id": "..."}
  ],
  "evidence_gaps": ["..."],
  "next_audit_actions": ["..."]
}
```
- Upload knowledge bases:
  - `regulations_<region>.pdf` (chunk 900/150).  
  - Internal control manuals.  
  - Past audit findings.  
- Prompts must cite `source_id` for every violation.

### 2. Configure Agent-as-API
- Enable HTTPS + streaming endpoints.  
- Create API key `regshield-svc`.  
- Document cURL + Node/Python examples for `/v1/agents/regshieldapi:run`.  
- Capture trace tagging: `channel=api`, `domain=compliance`, `jurisdiction=gdpr`.  
- Store sample request/response pairs inside the markdown for easy copy/paste.

### 3. Tools & Guards
- Optional MCP tool `fetchRegUpdate(jurisdiction)` to pull latest clauses.  
- Tool `createAuditTicket(issue)` to log findings in Jira/ServiceNow.  
- Instruction flow:
  1. Retrieve relevant regulation snippets.  
  2. Compare against provided policy excerpt.  
  3. Score risk + propose remediation.  
  4. If `risk_score > 70`, auto-create audit ticket via tool (after confirming metadata).  
- Use trace review to ensure tool calls include minimal necessary data.

### 4. Monetize & Publish
- Pricing suggestion:
  - Free tier: 50 checks/month (no auto-ticketing).  
  - Pro tier: $4/check, includes ticketing + streaming analysis.  
  - Developer margin: 40%.  
- Publish marketplace listing “RegShieldAPI – embed compliance checks anywhere” with Postman collection + SLA.

### 5. Dataset & Evaluation
- Convert 8 diverse traces into dataset `regshield-benchmark`.  
- Evaluation setup:
  - Models: `gpt-4o` (temp 0.15) vs `sonnet-3.5` (temp 0.1).  
  - Metrics: JSON validity, citation coverage, risk score stability, ticket auto-creation accuracy.  
- Include evaluation summary + charts in the assignment so learners can analyze trade-offs.

## Challenge
- Add regional gating: certain jurisdictions only available on Pro tier (enforced via metadata).  
- Emit telemetry (latency, tool success rate) in trace metadata and visualize in dashboard.  
- Offer a CLI snippet that rotates API keys + demonstrates pagination through historical checks.
