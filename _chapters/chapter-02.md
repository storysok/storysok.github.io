---
chapter_num: 2
act: 2
act_label: "Act II · Toolchain Trials, FSABC & Zero-Token Discipline"
date: 2026-12-13
title: "From z.ai Limits and Latvia Geo-Blocks to Hermes, agy & FSABC"
slug: "fsabc-z-ai-hermes-agy-chronology"
milestone_tag: "ACT-II-CHRONOLOGY"
og_description: "The unvarnished tool relay from NotebookLM and z.ai limits through Gemini Spark geo-blocks and Hermes to agy on debian-stellar-vapor and FSABC."
kdp_status: "published"
---

# From z.ai Limits and Latvia Geo-Blocks to Hermes, agy & FSABC

## Key Signal
Hitting rate limits and regional blocks forced the project to replace fragile chat-driven publishing with the three-layer FSABC architecture (`FSA` Agent, `FSB` Business, `FSC` Control). Moving 90% of work into deterministic Python scripts turned a constrained free-tier setup into an autonomous, self-healing multi-domain engine.

## Was -> Is -> Will Be
- **Was:** Early automation relied sequentially on `NotebookLM + Gemini + YouTube`, then `sok.lv + z.ai` (which hit rate limits alongside Gemini Spark being geo-blocked in Latvia), then `Hermes + slow openrouter/free`.
- **Is:** Running Antigravity (`agy`) directly on the `debian-stellar-vapor` hardware alongside Google AI Studio free-tier quotas powers `sok-engine` and `sok-trade` under clear `FSA / FSB / FSC` separation.
- **Will Be:** Keeping code orchestration inside deterministic Python and reserving LLM tokens strictly for constrained creative synthesis lets the entire 10-domain publishing factory scale on `$0.00` monthly server infrastructure.

## Chronicle Narrative
If Act I was inspiration, Act II was friction. Picture trying to build a daily autonomous newspaper when every door locks right as you reach the handle. The chain started cleanly enough with `NotebookLM + Gemini + YouTube` feeding initial outlines and scripts into early `sok.lv` sites powered via `z.ai`. Almost overnight, success created its own ceiling: `z.ai` rate limits throttled multi-site runs, while Gemini Spark proved unavailable from Latvia — a crisp reminder in Jūrmala that regional availability can halt an entire workflow without warning.

Phase three shifted onto the local `debian-stellar-vapor` machine with `Hermes` and `openrouter/free` models. That kept pipelines breathing while proving why cloud black boxes fail solo builders, yet `openrouter/free` queued slowly and drifted on strict formatting rules like C. K. Ogden's 850-word spiral vocabulary or raw Swiss Ephemeris coordinates. Every retry burned wall-clock minutes waiting for JSON or YAML tags that simple local Python could guarantee in two milliseconds.

The breakthrough came when Antigravity (`agy`) was discovered running on that exact same `debian-stellar-vapor` hardware paired with the Google AI Studio free tier. Instead of asking an LLM to act like a database, a git client, and an HTML templating engine all at once, the codebase split cleanly into FSABC: **FSA (Full Self Agent)** handles deterministic math, DuckDB writes, and static HTML/JSON-LD generation in Python; **FSB (Full Self Business)** isolates each subdomain cleanly inside its own Trust Zone; and **FSC (Full Self Control)** logs step-by-step telemetry, Google Sheets state mirrors, and crash-recovery checks with zero hallucinated status reports.

## Profi Breakdown
- **Exact Origin Relay:** `NotebookLM + Gemini + YouTube` -> `sok.lv + z.ai` -> `z.ai` rate limits & Gemini Spark Latvia regional block -> `Hermes + openrouter/free` latency bottlenecks -> Antigravity (`agy`) on `debian-stellar-vapor` + Google AI Studio free tier (`Gemini 3.5/3.1 Flash-Lite`, `Gemini 4 Hydrogen / 3.8 / 3.6 Flash`).
- **Script-First Zero-Token Rule:** HTML rendering, Swiss Ephemeris (`swisseph`) snapshots, YouTube/Pinterest/arXiv syncing, SVG spreads, SEO/JSON-LD verification, `sitemap.xml`/`rss.xml`/`llms.txt` generation, and `--rebuild-only` redeploys spend literally `0` LLM tokens.
- **Systemd & Locking Hygiene:** User timers serialize heavy writes through `/usr/bin/flock -w 300 .../state/locks/heavy-jobs.lock`, sanitize unreachable local proxies automatically (`NOOP_OFFLINE`), and inject GitHub tokens exclusively in subprocess headers (`GIT_CONFIG_COUNT`) so `.git/config` stays secret-free.

## Next in the Spine
Chapter 3 arrives at the **2026-12-13 Act II to Act III Midpoint**, surveying all ten live `*.sok.lv` subdomains, live telemetry, the simulated `$1,000` paper desk, and the four Google-only business models carried into the KDP book roadmap.

## Sources & Verified Anchors
- [Live Network Telemetry & Pipeline Metrics](https://www.sok.lv/live/)
- [Architecture & KraSer Lab Editorial Standard](https://www.sok.lv/about/)
- [Simulated Paper Trading Journal (Paper Sky)](https://papersky.sok.lv/)
- [Real Ephemeris Fiction (Sky Chapter)](https://skychapter.sok.lv/)
- [Neural Profi-ELI5 AI Briefings](https://neural.sok.lv/)
