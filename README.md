<p align="center"><img src="assets/hero.svg" alt="Outrank Anyone: Keyword plans, briefs, programmatic pages and technical checks that make a decision" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/skills-7-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/version-0.6.1-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/license-MIT-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <a href="https://runable.com"><img src="https://img.shields.io/badge/best_on-Runable-6D28D9?style=for-the-badge&labelColor=1a1a2e"></a></p>

<h3 align="center">Keyword plans, briefs, programmatic pages and technical checks that make a decision.</h3>
<p align="center">Skills that make the call, show the number behind it,<br>and never publish, send or spend without a person.</p>

<p align="center"><a href="#-install-in-10-seconds"><b>Install</b></a> &nbsp;·&nbsp; <a href="#the-skills"><b>Skills</b></a> &nbsp;·&nbsp; <a href="#see-what-you-get"><b>Sample output</b></a> &nbsp;·&nbsp; <a href="#run-it-on-runable"><b>Runable</b></a> &nbsp;·&nbsp; <a href="#-all-packs"><b>All packs</b></a></p>

<br>

## ⚡ Install in 10 seconds

```bash
npx skills add chetnaio/outrank-anyone
```

<table>
<tr><td>🟣 <b>Runable</b></td><td>Say <i>"install the skills from github.com/chetnaio/outrank-anyone"</i> in any chat. They're saved to your account and used everywhere.</td></tr>
<tr><td>🟠 <b>Claude Code</b></td><td><code>/plugin marketplace add chetnaio/outrank-anyone</code> then <code>/plugin install outrank-anyone</code></td></tr>
<tr><td>⚪ <b>Cursor · Codex · Gemini CLI</b></td><td><code>npx skills add chetnaio/outrank-anyone</code>, or copy a folder from <code>skills/</code></td></tr>
</table>

> [!TIP]
> Start with `brand-context`. It writes `./brand/` once and every other skill reads it, so you never explain your product twice.

<br>

<a id="the-skills"></a>
<img src="assets/h-the-skills.svg" width="100%" alt="The skills">

<p align="center"><a href="skills/marketing-ground-rules/SKILL.md"><img src="assets/cards/marketing-ground-rules.svg" width="49%" alt="marketing-ground-rules: Shared rules: claim gate, data labels, count only what you saw, nothing goes live without a person, dated facts"></a> <a href="skills/brand-context/SKILL.md"><img src="assets/cards/brand-context.svg" width="49%" alt="brand-context: Start here. Writes ./brand/ (product, buyer words, voice, proof, competitors) that every other skill reads"></a></p>
<p align="center"><a href="skills/seo-keyword-plan/SKILL.md"><img src="assets/cards/seo-keyword-plan.svg" width="49%" alt="seo-keyword-plan: Topic families for Google and AI questions, free demand checks, one family to commit to"></a> <a href="skills/seo-content-brief/SKILL.md"><img src="assets/cards/seo-content-brief.svg" width="49%" alt="seo-content-brief: A brief or draft that matches what ranks, beats it on substance and is easy for AI to quote"></a></p>
<p align="center"><a href="skills/programmatic-seo/SKILL.md"><img src="assets/cards/programmatic-seo.svg" width="49%" alt="programmatic-seo: Pages at scale from data you already own: 7 patterns, a fit check and a rollout with kill rules"></a> <a href="skills/technical-seo-check/SKILL.md"><img src="assets/cards/technical-seo-check.svg" width="49%" alt="technical-seo-check: Money pages first, five gates, an AI access grid and a tiered fix list with proof"></a></p>
<p align="center"><a href="skills/local-seo-grid/SKILL.md"><img src="assets/cards/local-seo-grid.svg" width="49%" alt="local-seo-grid: Where you rank on Google Maps across a grid around the shop, who beats you at each point, and the 5 fixes"></a></p>

<details>
<summary><b>🧮 4 scripts do the maths</b>, plain Python with nothing to install</summary>

<br>

| Script | Does |
|---|---|
| `scripts/suggest.py` | Free Google autocomplete demand check |
| `scripts/crawl_check.py` | robots.txt for AI bots, sitemap, titles, canonicals, raw-HTML words, schema |
| `scripts/geo_grid.py` | Google Maps rank grid around a business, by API key or by hand |
| `scripts/claim_check.py` | Opens every linked source in a draft and checks the quote and numbers are really there |

</details>

<br>

<a id="see-what-you-get"></a>
<img src="assets/h-see-what-you-get.svg" width="100%" alt="See what you get">

```markdown
## Keyword plan · AI slide maker · 21 Nov 2026

The read: commit to "alternatives" (14 terms, low difficulty, buyers ready to switch).

| Family | Terms | Demand | Difficulty | Intent | Decision |
|---|---|---|---|---|---|
| X alternatives | 14 | high | low | switch | ✅ build first |
| AI pitch deck | 22 | high | high | create | later |
| templates by use case | 60+ | medium | low | create | programmatic |

Next move: brief "gamma alternatives" with seo-content-brief.
```

**Say this to your agent:**

| | |
|:-:|---|
| 1 | *Build a keyword plan for an AI slide maker aimed at founders* |
| 2 | *Write a content brief for 'gamma alternatives'* |
| 3 | *Which programmatic SEO play fits a product whose users publish decks and sites?* |
| 4 | *Run a technical SEO check on example.com* |

<br>

<a id="run-it-on-runable"></a>
<img src="assets/h-run-it-on-runable.svg" width="100%" alt="Run it on Runable">

<p align="center"><a href="https://runable.com"><img src="assets/runable.svg" width="100%" alt="Best on Runable: every top model, 3,000+ plugins, a real browser, ad launches, creative and schedules"></a></p>

The skills work in any agent. On [Runable](https://runable.com) they go further: it reads your live ad accounts, checks real AI answers in a browser, launches the campaign it planned, makes the creative straight from the test matrix, and re-runs the monitors every week without you asking.

<br>

<img src="assets/h-how-they-think.svg" width="100%" alt="How they think">

| | Rule | In practice |
|:-:|---|---|
| 🎯 | **Decide, don't list** | Every skill ends with one read and one move, not 40 best practices |
| 🏷️ | **Every number is labelled** | `OBSERVED` from your data · `ESTIMATED` from a tool · `MODEL KNOWLEDGE` unverified |
| 📅 | **Facts expire** | Platform facts carry a `checked` date and a `good-for` window, and stale ones get refreshed first |
| ✋ | **A person ships it** | Campaigns built paused, posts as drafts, fixes proposed. Nothing goes live alone |
| 📁 | **Files, not chat** | Output lands in `./campaigns/` and `./brand/` so the next skill builds on it |

<br>

## 🧩 All packs

<table><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/one-person-marketing-team"><b>🧩 one-person-marketing-team</b></a><br><sub>Everything, 33 skills</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/get-cited-by-chatgpt"><b>🤖 get-cited-by-chatgpt</b></a><br><sub>Get named and cited by ChatGPT, Perplexity, Gemini and AI Overviews</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/outrank-anyone"><b>🗺️ outrank-anyone</b></a><br><sub>Keyword plans, briefs, programmatic pages and technical checks that make a decision</sub><br><sub><b>← you are here</b></sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/google-ads-autopilot"><b>🔎 google-ads-autopilot</b></a><br><sub>Audit, mine search terms, diagnose CPA and build campaigns that can learn</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/meta-ads-autopilot"><b>📱 meta-ads-autopilot</b></a><br><sub>Facebook and Instagram ads where the creative does the targeting</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/fix-my-landing-page"><b>⚖️ fix-my-landing-page</b></a><br><sub>Positioning, landing pages, A/B maths and posts that earn the click</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/pipeline-on-autopilot"><b>🧲 pipeline-on-autopilot</b></a><br><sub>Signal-based outbound, DMs, tracking, attribution and the stack that moves leads</sub></td></tr></table>

## 🔄 Updating

This pack is built from [one-person-marketing-team](https://github.com/chetnaio/one-person-marketing-team), so changes land there first. I use these on real work every week. When one gets something wrong, I fix it, bump its `version`, add a changelog line and commit as `skill-name: what changed`. ⭐ Star or watch to get updates.

<br>

<p align="center"><sub>Made by <a href="https://github.com/chetnaio"><b>Chetna Sharma</b></a> · MIT License</sub></p>
