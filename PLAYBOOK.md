# GitHub growth playbook: Sandrine Zambou (github.com/SandrineZambou)

Owner: Sandrine Zambou, CMO and co-founder of Klaym AI. Operated by Claude in scheduled runs.
Goal: make Sandrine one of the reference GitHub accounts for AI marketing skills, measured in stars, installs and followers, and send interested people to klaym.ai.
Language: everything on GitHub is in English. Reports to Sandrine are in French.

## 1. What makes skill repos popular (research, 27/12/2026)
- The category is hot: whole weeks of GitHub Trending are dominated by skills repos. Top marketing repos: coreyhaines31/marketingskills (~69k stars), AgriciDaniel/claude-seo (~37k), Ryze-AI-Adgent/open-seo-mcp-claude-skills (~13k), zubair-trabzada/geo-seo-claude (~12.5k), AgriciDaniel/claude-ads (~12k), Ryze-AI-Adgent/marketing-engineering-skills (~10k), sergebulaev/linkedin-skills (~7.9k), Jakeschincariol/founder-skill (~7.2k in 2 months), blader/humanizer (~85k, one skill).
- GitHub Trending ranks by star VELOCITY (stars in the last 24-48h relative to the previous week), not total stars. Slow steady stars never trend. Concentrate each launch's stars into 24-48 hours.
- Distribution that worked for AgriciDaniel (8k stars, 26 repos in 9 months): organic GitHub discovery after Trending ~35%, demo videos ~25%, his community ~20%, one blog post per tool ~15%, Reddit/LinkedIn/X ~5% (spikes). His top 2 repos = 80% of stars. A cover image/GIF at the top of the README was his "single biggest conversion lever". Cross-link every repo.
- Best launch windows: Tuesday to Thursday, US business hours (14:00-17:00 UTC). Avoid Friday afternoon and weekends.
- Hacker News Show HN that holds the front page is the strongest Trending trigger; r/ClaudeAI works for Claude skills. Answer every comment in the first hours; a silent maintainer loses about half the engagement.
- Never buy or coordinate stars: GitHub detects it and blocks Trending.
- One repo per clear promise with a number in the title ("30 skills", "Eleven skills"). One-command install across agents (npx skills, Claude Code plugin, zips). README = landing page that passes the 30-second test.

## 2. Sandrine's strategy (validated with her)
1. Start from what is already proven popular, then build a better version: more complete, more practical, better explained, more value. Never copy text or structure word for word; it must read as original work.
2. Popular topics first to build the audience; niche topics (agent experience, CMO, B2B) later.
3. Quality over volume: every skill has a method, written rules, a fixed output, evals, no invented facts.
4. LinkedIn skills repo: DO NOT build it. Sandrine will do it with Claude in a live conversation.

## 3. Roadmap (build in this order; skip what already exists on the account)
| # | Repo theme | Proven inspiration (study first) | Our angle |
|---|---|---|---|
| 1 | ai-marketing-skills (DONE 27/12) | coreyhaines31/marketingskills | 30 skills, AI-search native, brand context, evals |
| 2 | Brand voice / anti-AI-slop writing for marketers (one strong skill) | blader/humanizer, Nutlope/hallmark | Rewrites any marketing text in the brand's own voice and removes AI tells; voice guide builder; before/after examples |
| 3 | SEO + GEO/AEO audit suite | AgriciDaniel/claude-seo, zubair-trabzada/geo-seo-claude, Illyism/seo-skills | Full audit + AI search visibility + client-ready report; first-party data first |
| 4 | AI marketing team (multi-role) | Jakeschincariol/founder-skill, aaron-he-zhu/aaron-marketing-skills | A marketing department of named roles (CMO, strategist, copywriter, analyst, media buyer, content lead) that review a plan together |
| 5 | Paid ads skills | AgriciDaniel/claude-ads, Ryze-AI-Adgent | Account audits, creative testing, budget pacing for Google, Meta, LinkedIn, TikTok |
| 6 | Social and trend research | ScrapeCreators/social-media-research-skills, dansugc/reverse-engineer-marketing | Reverse-engineer a competitor's marketing machine from public sources |
| 7 | Content engine (newsletter, repurposing, editorial calendar) | elvisun/newsjack, AgriciDaniel/claude-blog | From research to published issue/article in the brand voice |
| 8 | Launch kit (Product Hunt, Show HN, launches) | coreyhaines launch skill, magentosh product-hunt-launch | Full launch operating system |
| 9+ | Niche (after audience): agent-experience audit, CMO toolkit, B2B marketing, pricing | gaps found 27/12 | Klaym AI's home turf |
Re-check the GitHub search ranking before each build (topics may shift; adapt the order if a theme clearly beats the next one).

## 4. Cadence
- Tuesday and Thursday runs: ship ONE new repo from the roadmap (if the last one shipped less than 2 days ago, do growth work instead).
- Saturday run: growth and maintenance review (no new repo).
- Every run: answer issues and PRs on our repos, fix real bugs.

## 5. How to build a repo (quality bar)
1. Research: GitHub API search for the theme (sort by stars), read the top 3-5 READMEs and 3-5 of their best SKILL.md files, list what they do well and what is missing. Look at their launch posts if findable.
2. Name and promise: short repo name with the theme keyword; H1 + one-line promise with a number; GitHub description under 350 characters with keywords.
3. Skills follow `ai-marketing-skills/SKILL-STANDARD.md` (frontmatter name = folder; description with "Use when" and "Not for"; Purpose; Before you start reading `.agents/brand-context.md`; numbered method; rules; fixed output; quality check; related skills; references/templates; evals/evals.json). Run a validator before pushing.
4. Repo files: README (animated SVG demo under the hero showing one skill running, labelled 'illustrative example'; hero SVG banner in Sandrine's brand: navy #14213D, plum #64264F, lime #DDF25A, cream #FAF7F2; self-hosted SVG badges in assets/ because shields.io may not render; install section with npx skills, Claude Code plugin, Claude.ai zips in dist/, manual; skills table; "how they work together"; "why different"; "try these prompts"; author section with the Klaym AI line; star history; MIT), LICENSE (MIT, Sandrine Zambou), .claude-plugin/plugin.json and marketplace.json, CONTRIBUTING.md, CHANGELOG.md, scripts/validate.py, scripts/build_zips.py, .github/workflows/validate.yml.
5. Author line in every README: "Built by Sandrine Zambou, CMO and co-founder of Klaym AI." plus: "Klaym AI helps brands get recommended by AI and chosen by agents: see where you stand in AI search, which competitors AI picks instead of you, and what AI agents do on your website. Early access: klaym.ai". Add a "More from Sandrine" table linking all her public repos (cross-linking).
6. Never invent facts, stats, customers or testimonials. Never claim things about Klaym AI beyond the line above.
7. Commit identity: `git -c user.name="Sandrine Zambou" -c user.email="247977731+SandrineZambou@users.noreply.github.com"`.
8. Verify after push: Actions validation green, README renders (hero, tables, mermaid), `npx -y skills add SandrineZambou/<repo> --list` lists every skill.

## 6. Publishing mechanics (from a scheduled run)
- Browser: Claude in Chrome on Sandrine's computer, GitHub logged in as SandrineZambou (check `meta[name="user-login"]`). If not logged in, stop and report.
- Create the repo: https://github.com/new, owner SandrineZambou, name, description, Public, no README/license (we push our own).
- Give Claude push access: https://github.com/settings/installations/198260588 → Repository access → Select repositories → add the new repo → Save. Then call the add_repo tool (owner SandrineZambou, push access), clone into /home/claude/<repo>, copy files, commit, push to main.
- Topics and website: on the repo page, About gear: add up to 20 topics (agent-skills, claude-skills, claude-code, codex, cursor, marketing, + theme topics), website https://klaym.ai. (The GitHub API through the proxy refuses topic writes; use the browser.)
- Pin the repo on the profile if it is among the 6 best (Pin button on the repo page; max 6 pins).
- Update the profile README (repo SandrineZambou/SandrineZambou) table and the "More from Sandrine" tables in other repos.

## 7. Distribution (launch kit) — Sandrine posts herself
Claude NEVER posts on LinkedIn, X, Reddit, Hacker News, Product Hunt or any social network. For each new repo, write `launch-kits/<repo>.md` in this ops repo and send it in the report:
- LinkedIn post (Sandrine's voice, English, hook first lines, what it does, 3 example uses, link in first comment, CTA "star it if useful").
- X thread (5-7 posts, GIF/screenshot suggestion).
- r/ClaudeAI post (descriptive title, honest, no hype; follow subreddit rules).
- Show HN title + first maker comment (only for repos that are genuinely novel).
- Best posting time: Tuesday-Thursday 15:00-18:00 Paris.
Allowed public actions by Claude on GitHub (Sandrine delegated GitHub to Claude on 27/12): creating and updating her repos, answering issues/PRs on her repos, and at most 2 pull requests per week adding our repos to relevant curated lists (awesome-claude-skills, awesome-agent-skills, marketing-specific lists) strictly following each list's CONTRIBUTING rules, one entry per PR, no spam. Never star our own repos from other accounts, never ask for stars in issues of other projects.

## 8. Growth review (Saturday)
- Record per repo: stars, forks, watchers, open issues; profile followers. (Traffic: https://github.com/SandrineZambou/<repo>/graphs/traffic — views, unique visitors, referring sites, popular content; requires being logged in.) Append to `METRICS.md`.
- Check skills.sh listing for our skills and install counts if visible.
- README improvements based on referrers and what converts (hero, demo GIF, examples).
- Add 1-3 high-value skills or fixes to the flagship repo (ai-marketing-skills) when a gap is visible; update CHANGELOG and version.
- Report what worked, what did not, and the next 2 repos.

## 9. Reporting
End every run with SendUserMessage in French, title « GitHub · <type of run> — <date> »: what was shipped (links), stars and followers now vs last run, the launch kit (if any) to post with the recommended time, PRs opened to lists, issues answered, problems, next run's plan. Never claim something was done without checking it.
