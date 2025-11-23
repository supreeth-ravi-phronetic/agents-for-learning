# Agent 8: Legal Document Analyzer

**Tier:** 2 - Knowledge Base (RAG)
**Difficulty:** Advanced

## Objective
Build an agent capable of parsing complex legal language and summarizing key points from uploaded contracts.

## Platform Features Covered
1.  **Knowledge Base**: Handling dense, complex text.
2.  **Context Window Management**: Dealing with large documents.

## Concepts Learned
- **Summarization**: Compressing information without losing meaning.
- **Key Entity Extraction**: Identifying dates, parties, and obligations.
- **Disclaimer Traces**: Adding a disclaimer to the output (Feature 6/15).

## Assignment Instructions

### Step 1: Setup
1.  Name: `ContractLens`.
2.  Upload a sample NDA (Non-Disclosure Agreement) or Service Agreement to the KB.

### Step 2: Prompt Engineering for Analysis
```text
You are a legal document assistant.
Your task is to summarize the uploaded contract.
Please extract and list:
1. The parties involved.
2. The effective date and duration.
3. Key obligations of each party.
4. Termination clauses.

WARNING: You are an AI, not a lawyer. Start your response with: "Disclaimer: This is an AI-generated summary and does not constitute legal advice."
```

### Step 3: Test and Verify
1.  Ask: "Summarize this contract."
2.  Check if the disclaimer is present.
3.  Verify the extracted dates and names are accurate against the document.

## Challenge
Upload two different contracts and ask the agent to compare the "Termination Clause" in both. This tests the agent's ability to retrieve and compare specific sections from multiple sources.
