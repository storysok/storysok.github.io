---
chapter_num: 17
act: 3
act_label: "Act III · Ten Domains, Live Telemetry & Resilience"
date: "2026-12-28"
title: "Neural Papers and Arcana Mirrors: Reusing Zero-Token Pipelines"
slug: "neural-papers-and-arcana-mirrors"
milestone_tag: "ACT-III-NEURAL-ARCANA"
og_description: "Contrast pipeline reuse by grounding Hugging Face papers via Python RSS while seeding daily 78-card Tarot spreads with SHA-256."
kdp_status: "published"
---

# Neural Papers and Arcana Mirrors: Reusing Zero-Token Pipelines

## Key Signal
By contrasting automated academic feeds on neural research with deterministic pseudo-random esoteric spreads, the FSABC stack proves that a single Python collector pattern can power vastly different thematic domains without bloating infrastructure costs. Operating on zero-budget hardware in Jūrmala, Latvia, the system demonstrates how structural pipeline reuse scales content delivery across ten distinct subdomains without increasing manual overhead.

## Was -> Is -> Will Be
- **Was:** Specialized domains like `neural.sok.lv` and `arcana.sok.lv` required separate, bespoke scraping scripts and manual maintenance routines that broke frequently under changing markup.
- **Is:** A unified zero-token Python polling mechanism feeds both academic paper ingestion (grounded in arXiv and Hugging Face metadata) and cryptographic daily Tarot draws, storing results cleanly across isolated DuckDB instances.
- **Will Be:** This dual-purpose pipeline maturity sets the stage for closing the telemetry loop, enabling centralized dashboard analytics synchronization across all active systemd timers.

## Chronicle Narrative
When building a ten-site publishing network on a zero-dollar budget, efficiency is everything. You cannot afford to write custom web scrapers, parsers, and database connectors for every single subdomain. In Act III, the core architectural challenge on `debian-stellar-vapor` was proving that the same fundamental ingestion pattern could serve two completely different masters: rigorous academic transparency on `neural.sok.lv` and `papersky.sok.lv`, contrasted with structured symbolic computation on `arcana.sok.lv`.

The academic side pulls daily updates from pre-print servers and daily paper registries, transforming raw RSS and JSON feeds into structured static pages that complement video explainers on `@BasicEnglish40` and `@kraser`. Meanwhile, the arcana mirror applies deterministic hashing—specifically SHA-256 digests of daily timestamps—to seed a 78-card Tarot spread matrix without relying on expensive Large Language Model inference tokens. 

Both pipelines share the same DNA: a lightweight Python script triggered by systemd, reading from or writing to local DuckDB files, and compiling static HTML via Astro. There is no cloud bloat, no runaway API subscription fees, and no fragile headless browser automation. By reusing proven code modules across disparate topics, the system maintains strict separation of concerns while keeping infrastructure costs exactly at zero. It is an exercise in engineering discipline, proving that structured data and simple math can create rich, engaging web experiences without burning financial capital or relying on closed-source black boxes.

## Profi Breakdown
- **Pipeline Abstraction (FSA):** The collector layer abstracts HTTP requests and error handling into a single shared utility module, allowing `neural.sok.lv` and `arcana.sok.lv` to ingest disparate data streams using identical configuration schemas.
- **Deterministic Seeding (FSC):** The arcana module uses SHA-256 hashing of UTC calendar dates to guarantee reproducible, tamper-evident daily card draws across DuckDB snapshots without external random number generators.
- **Isolation Boundaries (FSB):** Despite sharing code patterns, each subdomain maintains its own dedicated DuckDB file and systemd timer, ensuring that an ingestion failure in one domain cannot compromise the resilience of another.
- **Monetization Alignment (Model 1 & 4):** Reference portals provide clean, fast-loading documentation funded by privacy-conscious mechanisms (noting that Google AdSense is currently paused / on hold pending review), while demonstrating the battle-tested FSABC pipeline blueprint for solo builders.

## Next in the Spine
The next chapter closes the telemetry loop, synchronizing step-level DuckDB snapshots and systemd logs into a unified zero-token analytics dashboard. This ensures total visibility across all ten subdomains as the 24-chapter book arc nears its conclusion.

## Sources & Verified Anchors
- [FSABC Root Portal](https://www.sok.lv/)
- [Live Telemetry & Status](https://www.sok.lv/live/)
- [About the Chronicle](https://www.sok.lv/about/)
- [Chronicle Spine & Overview](https://story.sok.lv/)
- [Chapter Spine Index](https://story.sok.lv/spine/)
- [Chronicle Archive](https://story.sok.lv/archive/)
- [Basic English 850 Word Portal](https://be850.sok.lv/)
- [Basic English Ordered Wordlist Reference](https://be850.sok.lv/words/)
- [ELI5 Explainer Portal](https://eli5.sok.lv/)
- [Neural Papers Portal](https://neural.sok.lv/)
- [Arcana Mirrors Portal](https://arcana.sok.lv/)
- [Latvian Language Portal](https://lv.sok.lv/)
- [Skychapter Ephemeris Portal](https://skychapter.sok.lv/)
- [Vita Life & Health Portal](https://vita.sok.lv/)
- [Papersky Research Portal](https://papersky.sok.lv/)
- [YouTube Channel @kraser](https://www.youtube.com/@kraser)
- [YouTube Channel @BasicEnglish40](https://www.youtube.com/@BasicEnglish40)
- [Simple Wikipedia Basic English](https://simple.wikipedia.org/wiki/Basic_English)
- [Simple Wiktionary Basic English List](https://simple.wiktionary.org/wiki/Wiktionary:Basic_English_ordered_wordlist)
- [Latvian Language Wikipedia](https://lv.wikipedia.org/wiki/Latvie%C5%A1u_valoda)
- [Chapter 1: The Zero-Budget Genesis](https://story.sok.lv/chapters/chapter-01/)
- [Chapter 2: DuckDB and Static HTML](https://story.sok.lv/chapters/chapter-02/)
- [Chapter 3: Systemd Timers and Cron Replacement](https://story.sok.lv/chapters/chapter-03/)
- [Chapter 4: Basic English 850 Integration](https://story.sok.lv/chapters/chapter-04/)
- [Chapter 5: YouTube Automation with @BasicEnglish40](https://story.sok.lv/chapters/chapter-05/)
- [Chapter 6: Channel Expansion with @kraser](https://story.sok.lv/chapters/chapter-06/)
- [Chapter 7: Multi-Domain DNS and Subdomain Isolation](https://story.sok.lv/chapters/chapter-07/)
- [Chapter 8: Ephemeris and Tropical Calculations](https://story.sok.lv/chapters/chapter-08/)
- [Chapter 9: Google Sheets Control Bus](https://story.sok.lv/chapters/chapter-09/)
- [Chapter 10: Zero-Token Boot Recovery](https://story.sok.lv/chapters/chapter-10/)
- [Chapter 11: Privacy-First Ad Integration](https://story.sok.lv/chapters/chapter-11/)
- [Chapter 12: Non-Exclusive KDP Book Production](https://story.sok.lv/chapters/chapter-12/)
- [Chapter 13: Scaling to Ten Subdomains](https://story.sok.lv/chapters/chapter-13/)
- [Chapter 14: Step-Level Telemetry Snapshots](https://story.sok.lv/chapters/chapter-14/)
- [Chapter 15: Automated Git Registry Mirrors](https://story.sok.lv/chapters/chapter-15/)
- [Chapter 16: Anchoring Latvian A1 to B2](https://story.sok.lv/chapters/chapter-16/)
