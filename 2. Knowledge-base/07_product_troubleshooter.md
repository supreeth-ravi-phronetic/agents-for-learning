# Agent 7: Product Manual Troubleshooter

**Tier:** 2 - Knowledge Base (RAG)
**Difficulty:** Intermediate

## Objective
Create a technical support agent that can guide users through troubleshooting steps defined in a product manual.

## Platform Features Covered
1.  **Knowledge Base**: Handling technical documentation.
2.  **Citations**: (If supported) Showing where the answer came from.

## Concepts Learned
- **Technical Support Automation**: Using AI to deflect common support tickets.
- **Step-by-Step Guidance**: Extracting procedural knowledge from static text.

## Assignment Instructions

### Step 1: Prepare the Data
Find or create a PDF manual for a fictional device (e.g., "SuperBlender 3000").
Include troubleshooting steps: "If light blinks red, check the lid. If motor hums, unplug immediately."

### Step 2: Configure the Agent
1.  Name: `BlenderSupport`.
2.  Upload the PDF to the Knowledge Base.
3.  Instructions:
```text
You are a technical support agent for the SuperBlender 3000.
Help users troubleshoot their device using the uploaded manual.
Provide instructions in clear, numbered steps.
Always ask the user if the step resolved the issue before moving to the next one.
```

### Step 3: Test Interaction
1.  User: "My blender is blinking red."
2.  Agent: Should reference the lid issue.
3.  User: "That didn't work."
4.  Agent: Should offer the next logical step or suggest contacting human support if the manual runs out of options.

## Challenge
Ask the agent a question about a different product (e.g., "How do I fix my toaster?"). Ensure the agent politely declines to answer as it is out of scope.
