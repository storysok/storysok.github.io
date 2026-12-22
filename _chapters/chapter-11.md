---
chapter_num: 11
act: 2
act_label: "Act II · Toolchain Trials, FSABC & Zero-Token Discipline"
date: "2026-12-22"
title: "Sixteen Timers Without Collisions or Secrets in .git/config"
slug: "zero-conflict-systemd-timers"
milestone_tag: "ACT-II-SYSTEMD"
og_description: "Eliminating cron drift and Git credential leaks by pairing systemd timer concurrency locks with runtime environment injection."
kdp_status: "published"
---
# Sixteen Timers Without Collisions or Secrets in .git/config

## Key Signal
Moving sixteen asynchronous site ingestion workers from brittle cron schedules to native systemd timers eliminated silent cron drops and overlapping database writelocks. Injecting credentials via runtime environment variables rather than embedding tokens into `.git/config` secured our local git registry mirrors against accidental commits.

## Was -> Is -> Will Be
- **Was:** Chronological crontab jobs drifting unpredictably, causing concurrent Python scripts to collide inside shared DuckDB file handles and occasionally leaking API credentials into static git repository settings.
- **Is:** Sixteen specialized systemd timer units coordinating execution through file-level flock serialization, backed by runtime `GIT_CONFIG_COUNT` header injections that keep repository config files pristine.
- **Will Be:** A rock-solid infrastructure foundation for our ten active *.sok.lv subdomains capable of weathering unexpected power outages and network drops without manual intervention.

## Chronicle Narrative
When you manage ten distinct sites—ranging from C. K. Ogden's 850 Basic English word lists at `be850.sok.lv` to astronomical ephemeris calculators at `skychapter.sok.lv`—background automation becomes the beating heart of your daily routine. Early in the build, standard Unix cron jobs handled the heavy lifting of fetching Wikipedia revisions, compiling static Astro assets, and updating DuckDB snapshots. But cron is a blunt instrument. When a heavy ingestion job for `neural.sok.lv` ran long, a second overlapping cron trigger would fire, attempting to write to the same SQLite or DuckDB instance simultaneously. The result was corrupted state files and silent failures that only showed up when visiting a blank homepage.

To solve this on our zero-budget debian-stellar-vapor node in Latvia, we migrated away from cron entirely in favor of native systemd timers and service units. Systemd gives us precise control over execution ordering, resource limits, and most importantly, concurrency. By wrapping our deterministic Python data collectors with `flock` file locks, we ensure that even if a timer triggers while a previous run is still crunching numbers, the new process cleanly yields or queues rather than trampling open database handles. 

Simultaneously, we audited our Git workflow. Early scripts occasionally injected authentication tokens directly into local `.git/config` files to push static site updates back to GitHub or internal mirrors, creating a dangerous exposure vector if a repository was ever public-facing. We replaced static file token storage with clean runtime environment variable injection using `GIT_CONFIG_COUNT` and associated overrides. Git receives its credentials in memory solely for the duration of the push operation, leaving the disk config spotless. This separation of persistence and execution keeps our codebase strictly aligned with zero-token discipline. Whether updating language modules on `lv.sok.lv` or synchronizing YouTube metadata for `@BasicEnglish40` and `@kraser`, the machinery hums along autonomously.

## Profi Breakdown
- **Systemd Timer Architecture:** Replaced legacy crontabs with individual `.timer` and `.service` pairs residing in user space, allowing granular logging via `journalctl` and reliable dependency chaining without root privileges.
- **Flock Serialization:** Wrapped resource-intensive Python ingestion routines in POSIX `flock` statements to guarantee atomic execution across our eleven DuckDB databases (ten site domains plus the master orchestrator).
- **Runtime Git Config Injection:** Avoided credential leaks by leveraging environment variables (`GIT_CONFIG_KEY_*` and `GIT_CONFIG_VALUE_*`) during git push routines, keeping repository configuration files entirely free of secrets.
- **FSABC Integration:** Strengthened the FSA (Full Self Agent) layer's reliability, ensuring zero-token autonomous collectors never corrupt shared database locks during scheduled synchronizations.

## Next in the Spine
Having stabilized our background execution timers and secret-free git workflows, we turn our attention next to network resilience and graceful degradation when Wi-Fi drops or power cuts strike mid-build.

## Sources & Verified Anchors
- [Sok.lv Main Portal](https://www.sok.lv/)
- [Sok.lv Live Operations](https://www.sok.lv/live/)
- [The FSABC Chronicle Story Hub](https://story.sok.lv/)
- [Story Spine Index](https://story.sok.lv/spine/)
- [Basic English 850 Portal](https://be850.sok.lv/)
- [Latvian Language Portal](https://lv.sok.lv/)
- [Basic English Wordlist](https://simple.wiktionary.org/wiki/Wiktionary:Basic_English_ordered_wordlist)
- [@BasicEnglish40 YouTube Channel](https://www.youtube.com/@BasicEnglish40)
- [@kraser YouTube Channel](https://www.youtube.com/@kraser)
