---
name: youtube-channel-manager
description: A fully automated YouTube channel management system that creates, optimizes, and publishes content daily using AI agents with no coding required.
---

# YouTube Channel Manager (No-Code, AI-Agent Driven)

A fully automated YouTube channel management system that creates, optimizes, and publishes content daily using AI agents. **No coding required** - just configure and let AI agents handle your YouTube channel 24/7.

Use this skill when the user wants to run a YouTube channel with an automated workflow that can generate ideas, scripts, assets, metadata, scheduling, and performance optimization on a daily cadence.

## Core outcome
Create a practical, no-code operating system for a YouTube channel where AI agents handle repetitive work 24/7, while the creator focuses on strategy and approvals.

## Operating principles
- Keep the stack no-code or low-code unless the user explicitly asks for engineering-heavy setup.
- Ask for the minimum required configuration once, then automate recurring tasks.
- Add quality gates before publishing to avoid off-brand or risky output.
- Use analytics feedback loops to improve title/thumbnail/hook performance weekly.
- Prioritize consistency over complexity: daily output with stable quality beats sporadic perfection.

## Inputs to collect first
Gather these before designing the automation:
1. Channel niche and target audience.
2. Content format (faceless explainer, Shorts, talking-head, tutorials, etc.).
3. Posting frequency and timezone.
4. Brand constraints (tone, forbidden topics, visual style).
5. Approval mode:
   - Fully automatic publish, or
   - Human review before publish.
6. Tool preferences (Zapier/Make/n8n, Notion/Airtable, Google Drive, etc.).

## Agent architecture
Define specialized agents with clear handoffs:
1. Trend Scout Agent
   - Finds timely topics from search trends, competitor channels, comments, and FAQs.
   - Produces ranked topic backlog with confidence scores.
2. Content Strategist Agent
   - Turns topic into angle, hook variants, and video outline.
   - Ensures audience fit and avoids repetitive coverage.
3. Scriptwriter Agent
   - Drafts long-form script + Shorts cutdowns.
   - Includes retention structures (open loops, pattern interrupts, CTA placement).
4. SEO & Metadata Agent
   - Generates title options, descriptions, chapters, tags, and pinned comments.
   - Scores options for click-through probability and relevance.
5. Creative Production Agent
   - Produces thumbnail briefs, visual prompts, b-roll plans, captions, and voiceover text.
6. QA & Policy Agent
   - Checks factual consistency, plagiarism risk, policy issues, and brand compliance.
7. Publisher Agent
   - Uploads assets, schedules posting, and sets playlists/cards/end screens.
8. Performance Analyst Agent
   - Reviews CTR, AVD, retention drop points, and conversion metrics.
   - Recommends weekly prompt and workflow updates.

## Daily automation pipeline
Use this default sequence:
1. Generate 10-20 topic candidates.
2. Select top 1-3 by score threshold.
3. Produce script and asset package.
4. Run QA checks and auto-fix low-confidence sections.
5. Create 3-5 title variants + 2-3 thumbnail concepts.
6. Publish/schedule based on approval mode.
7. Log outputs and metrics in a tracking database.
8. Trigger next-day ideation using newest analytics.

## Suggested no-code stack
Pick one option per layer:
- Orchestration: Make, Zapier, or n8n.
- Knowledge base: Notion, Airtable, or Google Sheets.
- Asset storage: Google Drive or Dropbox.
- Script + metadata generation: Claude, ChatGPT, or Gemini.
- Design/video tools: Canva, CapCut, Descript, Runway, or Pictory.
- Publishing: YouTube Studio (manual assist) or YouTube Data API connectors.
- Alerts: Slack/Email/Discord summaries for approvals and daily reports.

## Quality gates (must include)
Before publish, verify:
- Hook strength in first 15 seconds.
- Factual claims with source confidence labels.
- Title/thumbnail alignment (no misleading clickbait).
- Clear CTA and audience next step.
- Brand safety and platform policy compliance.

If any critical gate fails, route to human review.

## KPI loop (weekly)
Track and optimize:
- Impressions click-through rate (CTR).
- Average view duration (AVD) and retention curve.
- Returning viewers vs new viewers.
- Subscriber conversion per 1,000 views.
- Revenue proxy metrics (RPM/affiliate conversions if available).

Use KPI changes to adjust prompts, topic selection weights, and thumbnail style rules every 7 days.

## Deliverables format
When asked to implement, provide:
1. Tool stack recommendation tailored to budget.
2. Agent map with responsibilities and trigger conditions.
3. End-to-end workflow diagram (step list is acceptable).
4. Prompt pack for each agent.
5. Daily/weekly SOP checklist.
6. Rollout plan in phases:
   - Phase 1: Assisted automation
   - Phase 2: Semi-autonomous
   - Phase 3: 24/7 autonomous with exception handling

## Ready-to-use kickoff prompt
"Design a no-code, fully automated YouTube channel system for [NICHE] that publishes [FREQUENCY] in [TIMEZONE]. Use AI agents for research, scripting, SEO, thumbnail direction, QA, publishing, and analytics optimization. Include Make/Zapier automations, approval checkpoints, KPI dashboards, and a 30-day rollout plan."
