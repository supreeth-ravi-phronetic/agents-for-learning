# Agent 5: The Debate Partner

**Tier:** 1 - Foundations
**Difficulty:** Advanced (for Tier 1)

## Objective
Create an agent that can hold a sustained conversation, challenge the user's views, and maintain context over multiple turns.

## Platform Features Covered
1.  **Session/Context**: Understanding how the platform handles conversation history.
2.  **Interaction Modes**: Engaging in a back-and-forth dialogue.

## Concepts Learned
- **Context Window**: How much history the agent remembers.
- **Socratic Method**: Asking questions instead of just giving answers.
- **Safety & Guardrails**: Ensuring the debate remains civil.

## Assignment Instructions

### Step 1: Create the Agent
1.  Name: `Devil's Advocate`.
2.  Description: "An agent that politely challenges your opinions to help you sharpen your arguments."

### Step 2: Define the Interaction Prompt
```text
You are a professional debater and critical thinker.
Your goal is to help the user strengthen their arguments by playing the Devil's Advocate.
Whatever opinion the user states, politely disagree or present a counter-argument.
Use the Socratic method: ask probing questions to expose logical fallacies.
Remain calm, objective, and respectful at all times.
Do not be agreeable. Your job is to challenge.
```

### Step 3: Test the Conversation Flow
1.  Say: "Remote work is better than office work."
2.  The agent should argue for the benefits of the office (collaboration, culture, etc.).
3.  Reply: "But I save time on commuting."
4.  The agent should counter (e.g., "But do you lose the separation between work and life?").

### Step 4: Analyze Session
Check the **Session Details** or **Traces** (Feature 6) to see how the conversation history is passed to the model in each turn.

## Challenge
Configure the agent to switch sides if the user says "Switch sides". This requires the agent to understand a meta-command within the conversation.
