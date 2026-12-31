# Launch kit: seo-geo-skills
Repo: https://github.com/SandrineZambou/seo-geo-skills
Best time: Tuesday to Thursday, 15:00-18:00 Paris (next window: Tue 5 Jan 2027). Answer every comment in the first 2 hours.
Visual: README hero + animated demo (assets/demo.svg), or a screen recording of an audit running on your own site.

## LinkedIn (Sandrine's voice; link in first comment)
"Why aren't we ranking?" and "Why doesn't ChatGPT recommend us?" are now the same question.

AI answers mostly draw on pages that are crawlable, indexed and trusted. So I stopped treating SEO and GEO as two projects.

I open-sourced SEO + GEO Skills: 10 skills for Claude, Codex and Cursor that audit, fix and measure both, and write a report your boss or client can actually read.

What I like most: it refuses to invent numbers. No made-up traffic, no fake search volumes, no "AI citation rate" pulled from nowhere. If it can't see the data, it tells you which export would answer the question.

Three ways I use it:
1. Checking which AI bots can read our site, and separating "visible in ChatGPT" from "used for training"
2. Running the same 24-prompt panel every month to see who AI recommends instead of us
3. Rewriting key pages so the answer comes first and every fact stays

Free, MIT. Link in the first comment. If it's useful, a star helps other marketers find it.

First comment: https://github.com/SandrineZambou/seo-geo-skills

## X thread
1/ "Why aren't we ranking?" and "Why doesn't ChatGPT recommend us?" are the same question now. I open-sourced 10 skills that audit both. 🧵
2/ seo-geo-audit: one scorecard across 8 areas (crawl, performance, on-page, schema, AI crawlers, citability, entity, AI visibility). Every score shows its evidence. No evidence = "Not assessed".
3/ ai-crawler-access: OAI-SearchBot vs GPTBot, Claude-SearchBot vs ClaudeBot. Stay visible in AI answers, decide training separately. Writes the robots.txt + CDN checklist.
4/ ai-visibility-check: a fixed prompt panel across ChatGPT, Perplexity, Gemini, Claude, AI Overviews. Mention rate, citation rate, share of voice, and who wins the prompts you lose.
5/ citability-rewrite: answer-first sections AI can quote, with a fact-check table proving nothing was added or dropped.
6/ The rule across all 10: never invent a metric. Missing data becomes "what we could not check".
7/ Free, MIT, works in Claude Code, Claude.ai, Codex, Cursor: github.com/SandrineZambou/seo-geo-skills
(Attach: demo GIF/screenshot of the README.)

## r/ClaudeAI
Title: I built 10 open-source skills for SEO + AI search (GEO) audits that refuse to invent metrics
Body: I'm a CMO and kept getting AI-generated SEO audits full of confident, made-up traffic numbers and search volumes. So I wrote a skill pack where every score must show its evidence, unassessed areas say so, and missing data turns into a list of exports to get.
It covers technical SEO, on-page, schema, AI crawler access (search vs training bots), citability rewrites, entity consistency, a repeatable AI visibility prompt panel, keyword intent maps and site migrations. Two standard-library Python scripts (page snapshot, robots.txt check for 17 AI/search bots).
Install: `npx skills add SandrineZambou/seo-geo-skills` or as a Claude Code plugin. MIT. Feedback very welcome, especially on bot names and checks I missed.
https://github.com/SandrineZambou/seo-geo-skills

## Show HN
Skip: SEO skill packs already exist (claude-seo, geo-seo-claude). Not novel enough for Show HN.
