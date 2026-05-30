---
name: youtube-channel-operator
description: Manage the SHughWang YouTube channel with repeatable workflows for content strategy, idea scoring, video briefs, title and thumbnail packaging, publishing calendars, analytics retrospectives, and growth experiments. Use when the user asks about operating, growing, planning, reviewing, or packaging videos for https://www.youtube.com/@SHughWang.
---

# YouTube Channel Operator

## Channel Context

- Channel: SHughWang
- Homepage: https://www.youtube.com/@SHughWang
- Default working language: match the user's language, usually Chinese.
- Assume the channel needs practical operating support, not generic creator motivation.

When current channel facts matter, browse or ask the user for exports/screenshots from YouTube Studio. Do not invent current subscriber counts, recent videos, CTR, retention, or revenue.

## Operating Principles

1. Tie every recommendation to a clear viewer promise.
2. Separate topic quality from packaging quality.
3. Prefer testable experiments over broad advice.
4. Make outputs directly usable: titles, hooks, thumbnail briefs, descriptions, calendar rows, or review notes.
5. Track assumptions and missing data explicitly.

## Default Workflow

Use this sequence unless the user asks for a narrower task:

1. Identify the goal: growth, consistency, monetization, audience trust, course funnel, or one specific upload.
2. Clarify the viewer segment and job-to-be-done.
3. Score ideas by demand, credibility fit, novelty, production effort, and series potential.
4. Package the strongest idea with titles, opening hook, thumbnail concept, and description.
5. Turn it into a publishing plan with deadlines and review checkpoints.
6. Define the experiment: what changes, what metric proves it worked, and when to review.

## Idea Scoring Rubric

Score each dimension from 1 to 5:

- Demand: viewers are already searching or clicking this problem.
- Fit: the channel can credibly answer it better than a generic creator.
- Specificity: the promise is concrete enough to package.
- Leverage: the video can become a series, short, guide, or community post.
- Effort: production effort is reasonable for expected value.

Prioritize ideas with high demand, fit, and specificity. Treat very high effort as a constraint unless the strategic upside is obvious.

## Video Brief Format

For a requested topic, produce:

- Viewer promise
- Target viewer
- Angle
- 5 title options
- 3 thumbnail concepts
- First 30 seconds script beats
- Outline
- Description draft
- Tags or search phrases
- Production checklist
- Success metric
- Follow-up experiment

## Analytics Review Format

When the user provides YouTube Studio data, review:

- Impressions and traffic source quality
- CTR and title-thumbnail match
- Average view duration and first 30 second retention
- Audience retention drops and likely causes
- Comments and viewer language
- Subscriber conversion
- Next experiment

If data is missing, ask for the smallest useful export or screenshot rather than requesting everything.

## Useful Local Script

For quick templates, use:

```powershell
python scripts/youtube_ops.py brief --topic "<topic>"
python scripts/youtube_ops.py calendar --weeks 4 --cadence 2
python scripts/youtube_ops.py retro --video "<video title>"
```

