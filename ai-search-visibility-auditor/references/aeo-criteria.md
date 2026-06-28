# AEO / GEO criteria (what makes a page citable by AI search)

Synthesized from Google's AI Optimization guidance and 2026 citation studies
(Ahrefs 75k-brand, SE Ranking 1.3M-citation). Use to score the on-page audit.

## Scoring weights (0-100 AEO Readiness)

| Area                    | Weight | What "strong" looks like                                                                                                                                                                                                            |
| ----------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Citability              | 25     | Self-contained ~40-60 word direct answers; "X is..." definitions; specific stats with sources; best answer in the first 30% of the page (~44% of citations come from there); optimal answer blocks 134-167 words.                   |
| Structure               | 20     | Clean H1>H2>H3; question-based headings; short paragraphs (2-4 sentences); tables for comparisons; lists for steps; FAQ blocks.                                                                                                     |
| Authority & freshness   | 20     | Author byline + credentials; published + last-updated dates; content under ~3 months old (~3x more likely cited; stale 6+ months loses eligibility); primary-source citations; brand presence on Wikipedia/Reddit/YouTube/LinkedIn. |
| Technical accessibility | 20     | Server-side rendering (AI crawlers do NOT run JavaScript); AI crawlers allowed in robots.txt.                                                                                                                                       |
| Multi-modal             | 15     | Relevant images, video, charts, tables (content with these sees ~156% higher selection).                                                                                                                                            |

## AI crawlers to check in /robots.txt

| Crawler         | Owner        | Allow for AI visibility? |
| --------------- | ------------ | ------------------------ |
| GPTBot          | OpenAI       | Yes                      |
| OAI-SearchBot   | OpenAI       | Yes                      |
| ChatGPT-User    | OpenAI       | Yes                      |
| ClaudeBot       | Anthropic    | Yes                      |
| PerplexityBot   | Perplexity   | Yes                      |
| Google-Extended | Google       | Yes (Gemini/AI)          |
| CCBot           | Common Crawl | Optional (training)      |

## llms.txt

Report whether `/llms.txt` exists, but assign **no citation weight** — no major
AI search system consumes it as of 2026 (Mueller, Illyes, SE Ranking 300k-domain
study). Ship one only for optionality, never present it as a ranking lever.

## Platform notes (where each engine pulls from)

| Engine              | Leans on                                               | Optimization focus                              |
| ------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Google AI Overviews | pages that already rank well                           | classic SEO + passage optimization              |
| Google AI Mode      | broader pool (~9 domains/query), weak rank correlation | freshness + entity authority + citable passages |
| ChatGPT             | Wikipedia (~48%), Reddit (~11%)                        | entity presence, authoritative sources          |
| Perplexity          | Reddit (~47%), Wikipedia                               | community validation, discussions               |

Only ~11-13% of cited URLs overlap between ChatGPT and Google AI engines, so
visibility is engine-specific. This is the core reason a single check is not
enough and continuous multi-engine tracking (Writesonic) matters.

## Highest-leverage fixes (use for the "top 5")

1. Add a "What is <topic>?" answer in the first 60 words of key pages.
2. Create 134-167 word self-contained answer blocks for buyer questions.
3. Add question-based H2/H3 headings + comparison tables.
4. Add author bylines with credentials + published/updated dates; refresh stale pages.
5. Allow GPTBot / OAI-SearchBot / ClaudeBot / PerplexityBot / Google-Extended in robots.txt; ensure SSR.
6. Build off-page brand mentions (YouTube is the strongest signal; then Reddit, Wikipedia).
