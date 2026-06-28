# AI Search Visibility Auditor (Claude Skill)

Free Claude skill that checks whether AI search recommends your brand, shows who it recommends instead, and gives you a prioritized plan to fix it. **No API keys, no setup, no code.** It runs inside Claude using Claude's own web search.

> See your brand's full AI-search picture across ChatGPT, Perplexity, Gemini, and Google AI Overviews, tracked continuously: [Writesonic](https://writesonic.com)

## What it does

- Tests buyer-intent prompts (e.g. "best CRM for startups") and reports whether your brand is mentioned, which competitors win, and which sources AI cites.
- Audits your site for AEO readiness (citability, structure, AI-crawler access, freshness) with a 0-100 score and the top 5 fixes.

## Install (pick one — no terminal required)

**Claude.ai / Claude app (easiest):** download this folder as a ZIP, then upload the skill in Settings → Skills. That's it.

**Claude Code:**

```
/plugin marketplace add writesonic/claude-skills
/plugin install ai-search-visibility-auditor@writesonic
```

or drop this folder into `~/.claude/skills/`.

## Use it

Just ask Claude:

> "Am I showing up in ChatGPT? Audit example.com for AI search visibility. Competitors: A, B, C."

Claude runs the check and hands you the report.

## Honest scope

A skill inside Claude can't directly read what ChatGPT/Perplexity/Gemini each answer — it checks from Claude's web-search view (a strong proxy) plus an on-page audit. For the real multi-engine truth, tracked continuously across every competitor and hundreds of prompts, that's what [Writesonic](https://writesonic.com) does.

MIT licensed. Built by the team at Writesonic.
