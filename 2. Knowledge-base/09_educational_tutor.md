# Agent 9: Educational Tutor

**Tier:** 2 - Knowledge Base (RAG)
**Difficulty:** Intermediate

## Objective
Create a tutor that helps students learn a subject by quizzing them based on uploaded study materials.

## Platform Features Covered
1.  **Knowledge Base**: Textbooks or lecture notes.
2.  **Interactive Mode**: Q&A loop.

## Concepts Learned
- **Socratic Tutoring**: Guiding the user to the answer rather than giving it.
- **Quiz Generation**: Creating dynamic content from static data.

## Assignment Instructions

### Step 1: Prepare Content
Upload a text file about "The Solar System" (Planets, orbits, facts).

### Step 2: Configure the Tutor
1.  Name: `AstroTutor`.
2.  Instructions:
```text
You are a helpful astronomy tutor.
Use the uploaded material to help the student learn.
When the user says "Start Quiz", generate a multiple-choice question based on the material.
Wait for their answer.
If correct, congratulate them and ask another question.
If incorrect, explain why and try a simpler question.
```

### Step 3: Test the Loop
1.  User: "Start Quiz".
2.  Agent: "Which planet is closest to the sun? A) Venus B) Mercury..."
3.  User: "B".
4.  Agent: "Correct! Next question..."

## Challenge
Ask the agent to create a "Study Plan" for the week based on the material, breaking it down into daily topics.
