# Agent 20: Capstone Integration Orchestrator

**Tier:** 4 – Advanced Platform  
**Difficulty:** Expert / Capstone

## Objective
Ship a final, comprehensive agent that stitches together every concept from the program. The agent ingests a learner’s artifacts (prompts, tools, datasets, experiments), architects an upgraded end-to-end assistant, provisions the right surfaces, and delivers a readiness report that proves mastery.

## Core Concepts Reinforced
1. **Meta-Orchestration** – compose prior agents (planner, researcher, toolsmith, analyst) into a single workflow.  
2. **Knowledge Harvesting** – pull notes, KB entries, traces, and datasets into a unified summary.  
3. **Surface Fusion** – deploy the final agent to chat, Livekit, API, and microsite with consistent capabilities.  
4. **Evaluation & Observability** – Run regression suites, latency checks, UX smoke tests, and goal tracking.  
5. **Safety & Governance** – confirm policy coverage, secrets hygiene, rollback plans, and audit trails.  
6. **Reflection & Next Steps** – generate a learning retrospective plus recommendations for future experimentation.

## Assignment Breakdown

### Stage 1: Archive & Intake
- Crawl the learner’s workspace, KBs, MCP configs, and experiment logs.  
- Normalize artifacts into a `capstone-inventory` KB entry with links, owners, and gaps.  
- Call helper agents (`PromptHistorian`, `ToolIndexer`, `EvalCollector`) to accelerate the scrape.

### Stage 2: Blueprinting
- Run `CapabilityMapper` to align collected assets with the target capstone use case.  
- Produce an architecture doc that maps surfaces, toolchains, eval suites, and governance checkpoints.  
- Store blueprint + diagrams inside `capstone-master-plan`.

### Stage 3: Build & Surface Provisioning
- Reuse or scaffold tools/agents needed for the blueprint; register any external MCP servers.  
- Wire chat, Livekit session kit, microsite, and API surface so they expose the same goal tracker.  
- Sync secrets via secure vault APIs and double-check permission scopes.

### Stage 4: Validation & Observability
- Execute regression suites, UX scripts, safety tests, and latency monitors; attach traces.  
- Publish a readiness dashboard that flags blockers vs shippable criteria.  
- If issues arise, open looping tasks with the relevant helper agents and track status.

### Stage 5: Graduation Package
- Generate a learner-facing retrospective summarizing key wins, metrics, and improvement areas.  
- Draft a “next experiments” backlog plus pointers to advanced resources.  
- Export a bundle (blueprint, dashboard, recordings, datasets) for portfolio or stakeholder review.

## Challenge
- Provide a single-command redeploy script that can recreate every surface + dataset from scratch.  
- Maintain live parity between chat/API/microsite outputs even as updates roll out mid-demo.  
- Auto-escalate to a reviewer agent if safety, latency, or data-quality thresholds are breached during validation.
