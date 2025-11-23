# Agent 11: Personal Calendar Companion

**Tier:** 3 – Tools & Actions  
**Difficulty:** Intermediate

## Objective
Build a personal agent that knows the user’s preferences, accesses their calendar, and drafts responses or scheduling updates automatically. This is the first step toward “bring your own data” agents.

## Platform Features Covered
1. **Tool Creation** – calendar read/write tool wired via MCP.  
2. **Secret Management** – store OAuth tokens securely.  
3. **Profile Attachments** – upload a private knowledge base (`personal-profile.md`) with bio, working hours, travel constraints.

## Concepts Learned
- Handling sensitive data safely inside prompts/tools.  
- Calling a calendar API for availability lookups and event edits.  
- Logging traces that mask personal data but remain useful for debugging.

## Assignment Instructions

### Step 1: Create Calendar Tools
- `getAvailability(date_range)` → returns busy slots + travel days.  
- `createOrUpdateEvent(payload)` → schedules/reschedules meetings.  
- Test both tools using the platform tool tester before attaching to the agent.

### Step 2: Build the Agent
- Name: `PersonalCalendarCompanion`.  
- Prompt highlights:  
  - Load `personal-profile.md` and reference preferences (e.g., “no meetings after 6pm”).  
  - Accept user metadata `{{relationship}}` (“client”, “friend”).  
  - Always summarize decisions before writing to the calendar tool.  
- Require structured output:
```json
{
  "intent": "propose|confirm|decline",
  "summary": "...",
  "proposed_slots": ["2025-01-15T10:00Z"],
  "actions": ["update_event:abc123"]
}
```

### Step 3: Chat + Traces
- Run sample dialogue: “Can you move tomorrow’s lunch with Priya to next week after 1pm?”  
- Watch the trace to ensure:  
  - Agent reads knowledge base for constraints.  
  - Calls `getAvailability` → `createOrUpdateEvent`.  
  - Response hides sensitive emails using the trace redaction toggle.

### Step 4: Dataset & Evaluation
- Save three anonymized sessions to dataset `personal-calendar-regression`.  
- Evaluate `gpt-4o-mini` vs `gpt-4o` (temp 0.2) for tool order accuracy and preference compliance.

## Challenge
- Add a `notifyContact` tool hitting email/SMS API for quick replies.  
- Support “travel mode”: if the profile says the user is traveling, automatically suggest async updates instead of meetings.  
- Expose an API endpoint so mobile apps can send quick commands (e.g., “delay next meeting by 10 minutes”).
