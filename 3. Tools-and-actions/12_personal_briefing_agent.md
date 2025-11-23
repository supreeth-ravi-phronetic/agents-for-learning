# Agent 12: Personal Briefing Agent

**Tier:** 3 – Tools & Actions  
**Difficulty:** Intermediate/Advanced

## Objective
Create a daily personal-briefing agent that aggregates emails, task lists, weather, and commute info, then produces a prioritized briefing delivered via chat or API.

## Platform Features Covered
1. **Multiple Tools** – email summary tool, task manager API, weather lookup (Feature 13a).  
2. **Secret Vault** – store tokens for Gmail/Outlook, task apps, transit feeds.  
3. **Dataset Creation** – capture editable outputs for future personalization experiments.

## Concepts Learned
- Normalizing heterogeneous data sources into a consistent template.  
- Guarding against sensitive data leakage with prompt rules + trace redaction.  
- Delivering the same briefing via chat bubble and HTTPS endpoint.

## Assignment Instructions

### Step 1: Tools & Knowledge
- Tools:  
  - `getEmailSummary(label)` → returns top 3 threads.  
  - `getTaskList(board)` → fetches tasks w/ due dates.  
  - `getWeather(lat,lng)` or transit API for commute.  
- Knowledge base: `personal-operating-manual.md` containing goals, focus areas, preferred briefing style.

### Step 2: Build Agent
- Name: `DailyBriefing`.  
- Prompt structure:  
  - Pull priorities from knowledge base.  
  - Always call tools in sequence email → tasks → weather.  
  - Output markdown sections `Top Priorities`, `Meetings`, `Reminders`, `Weather/Commute`.  
  - Append JSON summary for downstream automations.

### Step 3: Delivery Surfaces
- **Chat Bubble:** embed on personal homepage; include quick actions (“Add to task list”).  
- **API:** enable `/personal/briefing` endpoint returning JSON; document sample payload.  
- **Notifications:** optional webhook that pings Slack/Discord with the briefing link.

### Step 4: Dataset & Evaluation
- Save five briefing sessions into dataset `daily-briefing-eval`.  
- Evaluation: compare `gpt-4o-mini` vs `gpt-4o` at temp 0.2, checking tool coverage and section completeness.  
- Record latency + token metrics to tune future scheduling.

## Challenge
- Add an “urgent filter” that escalates if new emails/tasks include keywords (e.g., “invoice”, “onsite”).  
- Allow the agent to create follow-up calendar holds by calling the calendar tool from Agent 11.  
- Provide a “lite API” response (<500 characters) for smartwatch surfaces.
