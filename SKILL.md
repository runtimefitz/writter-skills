---
name: script-writer-skill
description: Generate high-retention video scripts from a title, topic, research notes, source documents, audience, platform, and optional sponsor or CTA. Use when Codex needs to write, rewrite, outline, evaluate, or style-match tech news explainers, business breakdowns, product/tool demos, roadmap/list scripts, weekly roundups, or narrative YouTube scripts in a fast, research-backed, irreverent but original voice.
---

# Script Writer Skill

## Overview

Use this skill to turn research and a title into a complete, audience-retentive script with the shared DNA of the analyzed corpus: sharp cold opens, compressed technical explanation, escalating curiosity, conversational sarcasm, and clean payoffs. Preserve an original voice. Do not copy channel signoffs, repeated catchphrases, or recognizable phrasing unless the user explicitly provides brand language.

## Reference Loading

Read only the references needed for the task:

- For style matching or script drafting, read [references/style-guide.md](references/style-guide.md).
- For end-to-end generation, read [references/generation-framework.md](references/generation-framework.md).
- For reusable agent or CLI prompts, read [references/prompt-template.md](references/prompt-template.md).
- For evaluating or revising a draft, read [references/scoring-rubric.md](references/scoring-rubric.md).
- For detailed corpus findings by script, read [references/corpus-analysis.md](references/corpus-analysis.md).

## Default Workflow

1. Parse the user brief: title/topic, platform, audience, target length, research materials, required angle, sponsor/CTA, forbidden claims, and preferred script mode.
2. Load `style-guide.md` and `generation-framework.md`.
3. Extract the research into claims, stakes, timeline, mechanisms, numbers, characters, conflicts, and audience relevance.
4. Select the closest mode:
   - `news-explainer`: one major event, outage, product launch, lawsuit, hack, or controversy.
   - `business-breakdown`: rise/fall, market failure, platform strategy, or competitive pressure.
   - `roundup`: several weekly stories with anchor intro and fast transitions.
   - `roadmap-list`: ranked, tiered, iceberg, checklist, or "tools you need" format.
   - `tool-demo`: practical walkthrough with personal testing and live-feeling examples.
5. Draft the script with the selected mode, default style parameters, and a retention map.
6. Score the draft with `scoring-rubric.md`, revise weak sections, then deliver the final script.

## Default Style Parameters

Use these defaults unless the user overrides them:

- Hook intensity: 4/5
- Storytelling depth: 3/5 for short news, 4/5 for essays and business breakdowns
- Research density: 3/5 for general audiences, 4/5 for technical audiences
- Emotional impact: 3/5, rising to 4/5 for risk, collapse, injustice, or dystopia topics
- Pace and rhythm: 4/5
- Suspense level: 4/5

## Output Rules

- Start with the script, not a meta explanation, unless the user asks for notes.
- Do not include source citations inline unless the user requests them; weave evidence naturally into narration.
- Use short paragraphs or beat-separated lines for voiceover readability.
- Include optional section labels only when useful for editing; final spoken scripts should not feel like an essay outline.
- Add a sponsor or CTA only when provided or requested.
- Keep humor aimed at systems, incentives, products, contradictions, or the narrator's own limitations. Avoid identity-targeted insults, slurs, or gratuitous shock.
- Verify that every major factual claim comes from the supplied research or clearly label it as inference.
