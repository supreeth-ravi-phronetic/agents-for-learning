# Agent 13: Veo Prompt Crafter

**Tier:** 3 – Tools & Actions  
**Difficulty:** Intermediate

## Objective
Create an agent that helps marketers craft high-quality prompts/storyboards for Veo (or any text-to-video model) and then triggers a draft render via a tool call.

## Platform Features Covered
1. **Tool Creation** – define `submit_veo_prompt` MCP tool that forwards structured prompts to Veo’s API.  
2. **Knowledge Base Upload** – store brand guidelines or past scripts.  
3. **Trace Review** – capture the storyboard + tool payload for dataset creation.

## Concepts Learned
- Mapping creative briefs into structured JSON instructions.  
- Passing safety and style parameters into tool calls.  
- Generating reusable datasets for evaluating video prompts later.

## Assignment Instructions

### Step 1: Build the Tool
1. Tools → New Tool → `submit_veo_prompt`.  
2. Endpoint: placeholder `https://api.veo.example.com/v1/videos`.  
3. Parameters:
   - `prompt` (string) – the narrative description.  
   - `visual_style` (enum) – `cinematic`, `product_shot`, `motion_graphic`.  
   - `duration_seconds` (int).  
   - `aspect_ratio` (string) – `9:16`, `1:1`, etc.  
4. Configure authentication via secret `VEO_API_KEY`.

### Step 2: Create the Agent
- Name: `VeoPromptCrafter`.  
- System instructions: “You are a creative director that converts loose ideas into Veo-ready prompts.”  
- Developer instructions:
  - Ask for required fields (theme, CTA, duration).  
  - Reference brand guidelines from `brand-style.md`.  
  - Produce markdown storyboard plus a JSON block with `prompt`, `visual_style`, `duration_seconds`, `aspect_ratio`.  
  - Call `submit_veo_prompt` once the JSON is ready; capture tool response in final answer.

### Step 3: Test Flow
1. User: “Need a 15s teaser for our spring sneaker drop. Fast cuts, neon lighting.”  
2. Watch traces: agent gathers missing info, builds storyboard + JSON, calls Veo tool, and surfaces returned video URL/job ID.

### Step 4: Dataset Prep
- Mark high-quality sessions as editable outputs.  
- Convert at least three into dataset `veo-prompt-catalog`.  
- Note variables (style, aspect ratio) for future evaluations.

## Challenge
- Extend the tool schema with `audio_style` and `safety_label`.  
- Ask copilot to enforce “no more than 60 words per scene” and compare trace diffs.  
- Try running the agent via API to simulate an external CMS requesting prompts.
