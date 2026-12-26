---
chapter_num: 6
act: 1
act_label: "Act I · The Spark, YouTube & Public References"
date: 2026-12-17
title: "Teaching Machines Not to Cannibalize Themselves"
slug: "wikipedia-canonical-clustering"
milestone_tag: "ACT-I-ELI5-CLUSTERS"
og_description: "How FSABC uses canonical Wikipedia keys to cluster explainers, Shorts, and cinematic videos across channels without destroying sequential narrative flow."
kdp_status: "published"
---

# Teaching Machines Not to Cannibalize Themselves

## Key Signal
Publishing multi-format video runs across separate YouTube channels naturally produces overlapping topics that threaten to fragment web indexing and cannibalize search traffic. By mapping every uploaded video to a canonical Wikipedia topic key inside DuckDB, the FSABC builder unifies explainers, Shorts, and cinematic visuals onto single static pillar pages without disturbing sequential learning tracks.

## Was -> Is -> Will Be
- **Was:** Multiple video releases (long-form explainers, 60-second Shorts, and visual mnemonics) generated duplicate static pages across subdomains, scattering SEO authority and confusing site navigation.
- **Is:** A zero-token Python build pipeline normalizes video titles against canonical keys from standard reference nodes (`simple.wikipedia.org` and `lv.wikipedia.org`) to build unified, single-source topic clusters in DuckDB.
- **Will Be:** High-authority static topic hubs across `eli5.sok.lv`, `be850.sok.lv`, and `lv.sok.lv` that drive clean viewer retention for Model 1 ad networks while establishing structured references for the Amazon KDP book spine.

## Chronicle Narrative

When building a zero-budget media estate, output volume is your strongest leverage—until it turns into self-inflicted chaos. As our publishing pipelines expanded across `@BasicEnglish40` (launched 2026-01-14, with Shorts debuting 2026-08-24) and `@kraser` (launched 2026-03-16, with Shorts debuting 2026-08-16), our local Linux server on `debian-stellar-vapor` in Jūrmala, Latvia began ingesting dozens of new video items per week.

The short-form video wave triggered by NotebookLM in August 2026 meant that a single core concept—such as a fundamental physics principle or a core vocabulary item—might exist simultaneously as a deep-dive explainer, a quick 60-second vertical summary, and a cinematic visual backdrop. If the static generator spawned an isolated page on `eli5.sok.lv` for every single YouTube video link, search engines would penalize the domain for competing against itself.

To solve this without spending a cent on API tokens, we grounded our grouping logic in public domain authority anchors. Instead of letting an AI guess how to bucket pages, the FSA pipeline extracts normalized text keys and maps them directly to public reference topics from `simple.wikipedia.org/wiki/Basic_English` and `lv.wikipedia.org/wiki/Latvie%C5%A1u_valoda`. 

For example, when an explainer video on sentence structure and a fast vertical Short are ingested from `@BasicEnglish40`, the Python script maps both to the canonical key for that exact grammatical concept. Rather than creating two competing web pages, the static engine builds one authoritative page on `be850.sok.lv` that embeds the long explainer alongside the quick Short summary. 

Crucially, for sequential educational tracks on `lv.sok.lv`, the canonical clustering algorithm respects lesson ordering. Module steps remain strictly sequential (A1 through B2), while auxiliary video variants assemble beneath the primary lesson anchor. The result is a clean web experience where video formats reinforce each other instead of fighting for search visibility.

## Profi Breakdown

- **FSA Deterministic Clustering Engine:** Python routines compute normalized title slugs and perform deterministic string distance matching against pre-seeded DuckDB reference tables of Wikipedia canonical entities.
- **FSB Trust Zone Isolation:** Aggregated topic hubs reside strictly in Trust Zone 1 (`eli5.sok.lv`, `be850.sok.lv`, `lv.sok.lv`), guaranteeing that ad placements and affiliate links on static pages stay policy-clean without duplicate content flags (with Google AdSense currently paused / on hold per Privacy).
- **FSC Telemetry Tracking:** The 11-DuckDB architecture logs every YouTube video ID alongside its assigned `canonical_topic_id`, flagging unmatched or orphan videos during static site compilation before deployment.
- **Model 1 Integration:** By bundling long-form explainers and short-form video overviews onto single Wikipedia-anchored web pages, viewer retention increases, maximizing programmatic ad opportunities across static endpoints.

## Next in the Spine

Chapter 7 moves from linguistic and conceptual clustering into strict numerical verification. We dive into how FSABC executes zero-token ephemeris calculations and manages a simulated $1,000 paper trading capital desk without third-party financial API costs.

## Sources & Verified Anchors

- https://www.sok.lv/
- https://story.sok.lv/
- https://eli5.sok.lv/
- https://be850.sok.lv/
- https://lv.sok.lv/
- https://www.youtube.com/@BasicEnglish40
- https://www.youtube.com/@kraser
- https://simple.wikipedia.org/wiki/Basic_English
- https://simple.wiktionary.org/wiki/Wiktionary:Basic_English_ordered_wordlist
- https://lv.wikipedia.org/wiki/Latvie%C5%A1u_valoda
- https://story.sok.lv/chapters/chapter-05/
