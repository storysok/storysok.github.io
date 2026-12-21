---
chapter_num: 10
act: 2
act_label: "Act II · Toolchain Trials, FSABC & Zero-Token Discipline"
date: 2026-12-21
title: "Surviving Free-Tier RPD Caps With Two-Tier Model Routing"
slug: "two-tier-quota-routing"
milestone_tag: "ACT-II-QUOTA-ROUTING"
og_description: "How isolating interactive IDE sessions from 20 RPD batch pipelines with Flash-Lite fallback and zero-token rebuilds stopped daily quota starvation."
kdp_status: "draft"
---

# Surviving Free-Tier RPD Caps With Two-Tier Model Routing

## Key Signal
By separating interactive coding sessions from background content pipelines, the node stopped blowing its daily free-tier model requests before breakfast. A dedicated two-tier router paired with automated Flash-Lite fallback and a deterministic `--rebuild-only` flag guaranteed that zero-budget publishing never stalled during maintenance.

## Was -> Is -> Will Be
- **Was:** Content cron jobs and interactive agent sessions shared the same API key and tier limits, triggering HTTP 429 quota exhaustion and locking out both development and scheduled builds.
- **Is:** Interactive developer engineering is strictly isolated from automated batch generation, with heavy tasks routing to Gemini 2.5 Flash, falling back to Flash-Lite, and bypassing LLMs entirely via `--rebuild-only`.
- **Will Be:** Production pipelines can run indefinitely on $0.00 infrastructure without fear of mid-run rate limits, preparing the server for sixteen scheduled systemd timers across ten public domains.

## Chronicle Narrative
On a workstation in Latvia, nothing ends a productive morning faster than an unhandled HTTP 429 error. In mid-December 2026, right after cementing Google Sheets as an external state bus, the entire automation mesh ran face-first into the realities of free-tier infrastructure. The Google AI Studio free tier offered extraordinary speed and intelligence, but it came with hard constraints: strict requests-per-minute (RPM) ceilings and a tight requests-per-day (RPD) allowance on the most capable preview models.

Because both local shell agent sessions and the background content generators drew from the same pool, a sudden batch run parsing vocabulary lemmas for [Basic English 850](https://be850.sok.lv/) or formatting transcripts for [@BasicEnglish40](https://www.youtube.com/@BasicEnglish40) would drain the day's tokens in minutes. An engineer sitting at the terminal would suddenly find their interactive coding agent frozen, unable to inspect code or diff an Astro template until midnight UTC.

The solution was not to pull out a credit card, but to implement strict two-tier quota routing. Tier 1 was reserved exclusively for interactive development, code scaffolding, and manual debugging. Tier 2 was handed to the autonomous FSA pipeline workers on `debian-stellar-vapor`. Inside Tier 2, jobs were capped at a disciplined daily budget. If a worker hit a transient rate limit, it did not hammer the endpoint or crash the process; it gracefully degraded down to Gemini 2.5 Flash-Lite, which provided ample analytical capability for summarizing grounded texts like Simple English Wikipedia articles or Wiktionary definitions.

More importantly, every single static site generator across the network was retrofitted with an explicit `--rebuild-only` flag. If layout CSS changed, DuckDB views updated, or video counts shifted across the 2,777-item catalog, the site rebuilt deterministically using pure local Python and static files—consuming exactly zero LLM tokens. By respecting model hierarchies, the ten-site cluster retained complete publishing independence without spending a cent.

## Profi Breakdown
- **Interactive vs. Autonomous Key Isolation:** Separate API keys and configuration profiles segregate interactive developer shell environments from automated systemd batch jobs, preventing automated cron spikes from starving active engineering sessions.
- **Tier-Based Fallback Escalation:** Pipeline generators attempt synthesis against the target model (Gemini 2.5 Flash) and automatically fall back to high-throughput, lower-cost endpoints (Gemini 2.5 Flash-Lite) upon catching `ResourceExhausted` or HTTP 429 status codes.
- **Deterministic Rebuild Flag (`--rebuild-only`):** All site generation scripts expose a zero-token operational mode. When template markup, navigation chrome, or schema metadata require updating, the engine reads directly from local DuckDB snapshots and emits static HTML without invoking remote model inference.
- **FSA/FSC Quota Telemetry:** The Full Self Control (FSC) layer logs daily endpoint consumption into DuckDB before dispatching network requests, aborting downstream generation early if the daily safety threshold is approached, leaving the machine always operational.

## Next in the Spine
With quota exhaustion tamed by deterministic routing, the focus shifted to scheduling the fleet without race conditions. Chapter 11 details how sixteen independent systemd timers coordinate across ten subdomains using atomic flock serialization and zero secrets in Git config.

## Sources & Verified Anchors
- [sok.lv Main Portal](https://www.sok.lv/)
- [sok.lv Live Dashboard](https://www.sok.lv/live/)
- [story.sok.lv Serial Archive](https://story.sok.lv/archive/)
- [story.sok.lv Spine Index](https://story.sok.lv/spine/)
- [Basic English 850 Reference](https://be850.sok.lv/)
- [Basic English Word Index](https://be850.sok.lv/words/)
- [YouTube Channel @BasicEnglish40](https://www.youtube.com/@BasicEnglish40)
- [YouTube Channel @kraser](https://www.youtube.com/@kraser)
- [Simple English Wikipedia: Basic English](https://simple.wikipedia.org/wiki/Basic_English)
- [Simple Wiktionary: Basic English Ordered Wordlist](https://simple.wiktionary.org/wiki/Wiktionary:Basic_English_ordered_wordlist)
- [Story Chapter 9: Cross-Agent Memory Bus](https://story.sok.lv/chapters/chapter-09/)
