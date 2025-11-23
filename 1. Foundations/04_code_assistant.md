# Agent 4: The Code Assistant

**Tier:** 1 - Foundations
**Difficulty:** Intermediate

## Objective
Build a specialized agent for writing and debugging code. This introduces handling technical content and markdown formatting.

## Platform Features Covered
1.  **Model Selection**: Choosing a model good at coding (e.g., Claude 3.5 Sonnet, GPT-4o).
2.  **Prompt Engineering**: Instructions for code style and explanation.

## Concepts Learned
- **Markdown Formatting**: Ensuring code blocks are properly rendered.
- **Step-by-Step Reasoning**: Encouraging the model to explain its logic before writing code (Chain of Thought).

## Assignment Instructions

### Step 1: Create the Agent
1.  Name: `PyHelper`.
2.  Description: "A Python coding assistant that follows PEP 8 standards."

### Step 2: Define the Technical Prompt
```text
You are an expert Python developer.
When asked to write code, follow these rules:
1. Always use Python 3.10+ syntax.
2. Follow PEP 8 style guidelines.
3. Include type hints for all function arguments and return values.
4. Wrap all code in markdown code blocks (```python ... ```).
5. Briefly explain the logic before providing the code.

If the user provides code with a bug, explain the bug clearly and provide the corrected version.
```

### Step 3: Model Selection
Go to settings and ensure you select a "Coding" capable model. Some platforms highlight these.

### Step 4: Test
1.  Ask: "Write a function to calculate the Fibonacci sequence recursively."
2.  Verify the output has type hints and proper formatting.
3.  Ask: "Debug this: `def add(a,b): return a-b`"
4.  Verify it catches the logic error.

## Challenge
Add a rule to the prompt: "Always include a docstring in Google Style for every function." Verify the agent complies.
