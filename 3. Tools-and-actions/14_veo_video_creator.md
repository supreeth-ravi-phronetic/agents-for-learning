# Agent 14: Veo Video Creator

**Tier:** 3 – Tools & Actions  
**Difficulty:** Advanced

## Objective
Extend the prompt crafter by chaining Veo render jobs, polling for completion, and handing off download links plus metadata for downstream workflows.

## Platform Features Covered
1. **Multiple Tools** – `submit_veo_prompt`, `check_render_status`, optional `generate_thumbnail`.  
2. **Streaming Responses** – show progress updates while waiting on render.  
3. **Dataset Creation** – capture final outputs for QA.

## Concepts Learned
- Sequencing dependent tool calls.  
- Handling async/polling flows within an agent.  
- Structuring responses for both chat and API consumers.

## Assignment Instructions

### Step 1: Tools
- Reuse `submit_veo_prompt`.  
- Add `check_render_status(job_id)` returning `{status, video_url}`.  
- Optional: `generate_thumbnail(video_url)` for preview images.

### Step 2: Agent Configuration
- Name: `VeoVideoCreator`.  
- Prompt template:  
  1. Collect brief + style.  
  2. Call `submit_veo_prompt`.  
  3. Poll `check_render_status` until `status=completed` or retries exhausted.  
  4. If available, call `generate_thumbnail`.  
  5. Return JSON with `prompt_id`, `video_url`, `thumbnail`, `duration`, `notes`.  
- Ensure streaming mode is enabled so users see status updates (“Rendering… step 2/3”).

### Step 3: Testing & Traces
- Scenario: “Create 20s product hero film with macro shots; deliver 9:16 + 1:1 variants.”  
- Confirm traces show the tool chain and include metadata tags `variant=9:16`.  
- Mark final output as editable for dataset use.

### Step 4: Dataset & Evaluation
- Dataset `veo-video-creator-regression` with at least 4 runs (different durations/ratios).  
- Evaluate `gpt-4o` vs `sonnet-3.5` (temp 0.2) scoring tool order + JSON completeness.  
- Document average render wait time in assignment notes.

## Challenge
- Add fallback: if render fails twice, suggest a revised prompt and wait for user confirmation before retrying.  
- Offer API endpoint returning streaming SSE updates for UI progress bars.  
- Attach final video metadata to knowledge base so future agents can reference previously produced assets.
