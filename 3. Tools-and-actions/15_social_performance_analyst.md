# Agent 15: Social Performance Analyst

**Tier:** 3 – Tools & Actions  
**Difficulty:** Advanced

## Objective
Publish rendered videos to LinkedIn/Instagram via Hootsuite (or similar scheduler) and produce performance diagnostics after posting.

## Platform Features Covered
1. **External MCP Integration** – connect to Hootsuite/Posty API for scheduling + analytics.  
2. **Secrets & OAuth** – store social tokens securely.  
3. **Trace Labeling** – capture post IDs, publish times, and metrics for datasets.

## Concepts Learned
- Coordinating publish + analytics workflows with the same agent.  
- Enforcing approval flows before social posting.  
- Generating structured reports for marketing teams.

## Assignment Instructions

### Step 1: Tools
- `schedule_post(platform, asset_url, caption, publish_at)` – hits Hootsuite API.  
- `get_post_metrics(post_id)` – fetches views, CTR, engagement.  
- Optional: `shorten_link(url)` tool for UTMs.

### Step 2: Agent Setup
- Name: `SocialPerformanceAnalyst`.  
- Prompt flow:  
  1. Accept inputs: platform, copy tone, hashtags, publish window, asset URL from Agent 14.  
  2. Draft caption referencing `social-style-guide.md` knowledge base.  
  3. Ask for approval (“Ready to schedule?”).  
  4. Upon approval, call `schedule_post`; store returned `post_id`.  
  5. After publish (or via follow-up run), call `get_post_metrics` and generate report with recommendations.
- Output JSON example:
```json
{
  "platform": "instagram",
  "post_id": "HS-12345",
  "status": "scheduled|published",
  "metrics": {"views": 4500, "engagement_rate": 0.08},
  "recommendations": ["try carousel next", "shorten caption"]
}
```

### Step 3: Testing
- Run scenario for LinkedIn thought-leadership post + Instagram reel.  
- Ensure traces show approval gate before scheduling.  
- Verify metrics call occurs after mock publish time (use test mode in Hootsuite).

### Step 4: Dataset & Evaluation
- Dataset `social-performance-regression` with at least 4 posts (mix of platforms).  
- Evaluation comparing `gpt-4o-mini` vs `gpt-4o` for caption quality, approval compliance, and JSON correctness.  
- Track latency + API cost to inform scheduling windows.

## Challenge
- Support multi-account publishing by taking `brand_id` and routing to correct credentials.  
- Push performance summaries to Slack or email via additional tool.  
- Offer API endpoint for dashboards to fetch the latest report, enabling automated KPI tracking.
