# Agent 6: HR Policy Assistant

**Tier:** 2 - Knowledge Base (RAG)
**Difficulty:** Beginner

## Objective
Build an agent that answers questions based *only* on a specific document, preventing hallucinations. This introduces Retrieval Augmented Generation (RAG).

## Platform Features Covered
1.  **Upload Knowledge Base**: Uploading documents (Feature 4).
2.  **RAG Configuration**: Connecting the KB to the agent.

## Concepts Learned
- **RAG (Retrieval Augmented Generation)**: The process of retrieving relevant text chunks and feeding them to the LLM.
- **Grounding**: Restricting the agent to specific source material.
- **Hallucination Prevention**: Ensuring the agent says "I don't know" if the info isn't in the doc.

## Assignment Instructions

### Step 1: Prepare the Data
Create a simple text file named `hr_policy.txt` with some fake policy info:
> "Work hours are 9 AM to 5 PM. We offer 20 days of paid leave. Remote work is allowed on Fridays."

### Step 2: Create the Agent & Upload KB
1.  Create Agent: `HRBot`.
2.  Go to the **Knowledge Base** or **Sources** section.
3.  Upload `hr_policy.txt`.
4.  Wait for the platform to "Index" or "Process" the file.

### Step 3: Define the Grounded Prompt
```text
You are the HR Assistant.
Answer questions ONLY based on the provided Knowledge Base.
If the answer is not in the context, say "I'm sorry, that information is not in the employee handbook."
Do not use outside knowledge.
```

### Step 4: Test
1.  Ask: "Can I work from home on Monday?" -> Expect: "I'm sorry..." or "Remote work is allowed on Fridays."
2.  Ask: "How many leave days do I get?" -> Expect: "20 days."
3.  Ask: "Who is the president of the USA?" -> Expect: "I'm sorry, that information is not in the employee handbook."

## Challenge
Update the KB with a new file `holiday_calendar.txt` and ask about specific holidays to see if the agent can synthesize info from both files.
