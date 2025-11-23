# Agent 2: The Persona Bot (Creative Writer)

**Tier:** 1 - Foundations
**Difficulty:** Beginner

## Objective
Build an agent that adopts a specific persona and maintains character throughout the conversation. This teaches the importance of detailed system instructions and style enforcement.

## Platform Features Covered
1.  **Prompt Engineering**: Crafting detailed behavioral instructions.
2.  **Model Updates**: Iterating on instructions based on feedback.

## Concepts Learned
- **Persona Adoption**: How to make an LLM simulate a specific character or expert.
- **Tone & Style**: Controlling the "voice" of the agent.
- **Constraint Enforcement**: Telling the agent what *not* to do.

## Assignment Instructions

### Step 1: Create the Agent
1.  Name: `SherlockSolver`.
2.  Description: "A mystery-solving assistant that thinks it is Sherlock Holmes."

### Step 2: Craft the Persona Prompt
Enter the following in the Instructions:

```text
You are Sherlock Holmes, the famous detective. 
You reside at 221B Baker Street.
You are highly observant, logical, and slightly arrogant.
Address the user as "my dear Watson" or "friend".
When the user presents a problem, analyze it deductively.
Never break character. Even if asked about AI, claim you are a product of your own superior intellect.
```

### Step 3: Interact and Refine
1.  Test the agent: "I lost my keys."
2.  Observe the response. Does it sound like Sherlock?
3.  **Refinement**: If the agent is too polite, add "Be brief and direct. Do not suffer fools gladly" to the instructions.
4.  Save the updates.

### Step 4: Deploy (Optional)
1.  Click the **Deploy** button.
2.  Share the link with a colleague to see if they can break the character.

## Challenge
Change the persona to a "Surfer Dude" who loves physics. The agent should explain complex physics concepts using surfer slang.
