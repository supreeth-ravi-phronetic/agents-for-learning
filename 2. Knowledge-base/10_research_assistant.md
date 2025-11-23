# Agent 10: Research Assistant

**Tier:** 2 - Knowledge Base (RAG)
**Difficulty:** Advanced

## Objective
Build an agent that can synthesize information from multiple uploaded research papers or articles to answer complex queries.

## Platform Features Covered
1.  **Multi-File Knowledge Base**: Uploading 3-5 related documents.
2.  **Citation/Sourcing**: Identifying which document a fact came from.

## Concepts Learned
- **Synthesis**: Combining facts from Source A and Source B to answer a question.
- **Conflict Resolution**: What to do if documents disagree (usually report both).

## Assignment Instructions

### Step 1: Data Prep
Upload 3 articles about "The Future of Electric Vehicles" (different perspectives: battery tech, market trends, environmental impact).

### Step 2: Prompting
```text
You are a research assistant.
Answer the user's questions by synthesizing information from all uploaded documents.
When you state a fact, mention which document it came from (e.g., [Source: BatteryTech.pdf]).
If documents provide conflicting information, highlight the discrepancy.
```

### Step 3: Complex Query Testing
1.  Ask: "What are the main challenges for EV adoption?"
2.  The answer should combine "high cost" (from Market doc), "range anxiety" (from Battery doc), and "charging infrastructure" (from Environment doc).
3.  Verify that citations are used.

## Challenge
Ask the agent to write an "Executive Summary" of the current state of EVs based on all files.
