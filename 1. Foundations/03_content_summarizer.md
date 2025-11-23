# Agent 3: The Content Summarizer

**Tier:** 1 - Foundations
**Difficulty:** Beginner

## Objective
Build an agent that takes long-form text (articles, emails, reports) and condenses it into a concise summary with key takeaways.

## Platform Features Covered
1.  **Prompt Engineering**: Instructions for constraints (length, format).
2.  **Input Processing**: Handling variable length user inputs.

## Concepts Learned
- **Summarization**: The art of retaining meaning while reducing token count.
- **Formatting Constraints**: Teaching the model to output specific structures (e.g., Bullet points vs. Paragraphs).
- **Information Density**: Controlling how much detail is preserved.

## Assignment Task
Create an agent named `SummarizerBot` that:
1.  Accepts any text input.
2.  Outputs a 1-sentence high-level summary.
3.  Follows it with exactly 3 bullet points of key details.
4.  Uses a professional and neutral tone.

## Challenge
Modify the agent to detect the *sentiment* of the text (Positive/Negative/Neutral) and add it as a tag at the top of the summary.
