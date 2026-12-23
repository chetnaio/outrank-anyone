# Changelog

## 0.6.4 (2026-12-23)

- Ground rules: disclose AI-made people in ads under New York's law and California's, which starts 1 January 2027.

## 0.6.3 (2026-12-22)

- Ground rules: check Pennsylvania’s AI-ad disclosure rule before shipping synthetic creative.

## 0.6.2 (2026-12-19)

- `technical-seo-check` compares Search Console data before and after a core update, not during the rollout.

## 0.6.1 (2026-12-18)

- `technical-seo-check` flags robots.txt rules that block ad review bots (OAI-AdsBot for ChatGPT ads, AdsBot-Google).

## 0.6.0 (2026-12-15)

- New skill `local-seo-grid`: Google Maps rank grid, competitor gaps per point and the 5 fixes, with `scripts/geo_grid.py`.

## 0.5.3 (2026-12-14)

- Renamed from seo-skills to outrank-anyone. Old links and install commands redirect.

## 0.5.2 (2026-12-14)

- GitHub account renamed to chetnaio: install commands and links point to github.com/chetnaio.

## 0.5.1 (2026-12-14)

- Search facts now cover Google's AI clicks and CTR in Search Console (1 Dec) and the new `generativeAi` API scope (9 Dec), the planned shared AI-training opt-out, and December's spam and core updates.

## 0.5.0 (2026-12-14)

- Every skill now ends with a worked **Example** (what you ask, what comes back) and a **What it won't do** list, so you know the output and the edges before you install.
- **Quick mode** for `technical-seo-check`: a 2 to 15 minute snapshot when you just need to know if something is broken.
- New `scripts/claim_check.py`: opens every linked source in a draft and labels each claim VERIFIED, PARTIAL, UNVERIFIED or NOT CHECKED, and lists numbers with no source. Wired into `marketing-ground-rules`.

## 0.3.0 (2026-12-12)

- `technical-seo-check` 0.2.0: now a full SEO + AI-readiness audit. Checks in the order engines work, evidence for every finding, bot-wall guard, per-bot edge probes, raw vs rendered, two separate scores with caps, fixes ranked by impact × reach ÷ effort, J-numbered jobs with owners and "done when", a fix prompt for coding agents, and a never-report list.
- `marketing-ground-rules` 0.1.1: no-evidence-no-finding rule; `search-facts.md` refreshed (Search generative AI control, Google's AI guide, Cloudflare defaults, Anthropic's three bots).
- `scripts/crawl_check.py`: host variants, 14 bots with roles, `--probe` edge test vs a browser control, snippet controls, JS-shell and bot-wall detection, TTFB and HTML size.

## 0.2.0 (2026-11-21)

First release of Outrank Anyone: 6 skills, 2 scripts.
