# Agent 17: Multi-Surface Incident Concierge

**Tier:** 4 – Advanced Platform  
**Difficulty:** Advanced

## Objective
Build a single agent (`IncidentConcierge`) that handles complex ticket management across three entry points: customer-facing chat bubble, on-call Livekit Meet bridge, and HTTPS API used by internal tooling. The agent must keep state synchronized, adapt tone per surface, and log every interaction for auditing.

## Core Concepts Reinforced
1. **Chat Bubble Embed** – triage widget with intake forms + attachments.  
2. **Livekit Meet** – real-time incident bridge with voice cues and escalation steps.  
3. **Agent-as-API** – same agent powering integrations with ticketing/monitoring systems.  
4. **Surface Metadata** – `{{channel}}`, `{{role}}`, `{{severity}}` govern tone + schema.  
5. **Trace Federation** – consolidate all surfaces into one dataset for regression tests.

## Assignment Steps

### 1. Configure the Agent
- Name: `IncidentConcierge`.  
- Prompt instructions:
  - Accept variables `{{channel}}`, `{{user_role}}`, `{{severity}}`.  
  - Channel behaviors:  
    - `chat_bubble`: guide user through intake checklist, collect logs/screenshots, summarize concisely.  
    - `meet`: speak clearly, confirm remediation steps verbally, annotate who owns each action.  
    - `api`: respond with strict JSON (`ticket_update`, `severity`, `actions`, `sla_timer`).  
  - Enforce safety + escalation rules: sev1 requires paging on-call humans.  
- Attach knowledge base of runbooks + SLAs.

### 2. Chat Bubble Intake
- Deploy → Website Embed; customize to show severity selector + upload prompt.  
- Pass metadata `data-channel="chat_bubble"` and `data-role="customer"`.  
- Validate traces: ensure transcripts include attachments, severity tagging, and follow-up instructions.

### 3. Livekit Meet Bridge
- Enable Meet channel, start mock incident call.  
- Confirm agent:
  - Announces rules (“stay muted unless speaking”).  
  - Logs decisions to trace metadata.  
  - Triggers follow-up message in chat bubble summarizing voice conversation.  
- Store audio + transcript attachments for auditing.

### 4. HTTPS API for Internal Tools
- Enable API + streaming.  
- Sample payload:
```json
{
  "channel": "api",
  "user_role": "SRE",
  "severity": "sev2",
  "ticket_id": "INC-4821",
  "telemetry": {...}
}
```
- Provide cURL + SDK samples that show how monitoring systems send updates and receive next actions.  
- Stream intermediate plan/tool steps via webhooks for dashboards.

### 5. Dataset & Evaluation
- Convert one session per surface into dataset `incident-concierge-multisurface`.  
- Build evaluation comparing `gpt-4o` vs `sonnet-3.5` at temp 0.15: metrics include SLA compliance, tone correctness by role, and JSON validity for API runs.  
- Document failure cases and mitigation (e.g., `sonnet-3.5` needed reminders to cite runbooks).

## Challenge
- Add integration with ticketing tool (`updateTicket`, `createPostmortem`) and ensure only API/Meet channels can trigger it.  
- Implement “surface handshake”: agent states which channel it detects and the current severity before proceeding.  
- Track response latency per surface via trace metadata and visualize in a dashboard for capacity planning.
