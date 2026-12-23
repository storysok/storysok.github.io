---
chapter_num: 12
act: 2
act_label: "Act II · Toolchain Trials, FSABC & Zero-Token Discipline"
date: "2026-12-23"
title: "Graceful Degradation When Wi-Fi Drops or Power Cuts Mid-Build"
slug: "offline-and-power-outage-recovery"
milestone_tag: "ACT-II-SELF-HEALING"
og_description: "Implementing NOOP_OFFLINE preflight guards, dead proxy cleanup, DuckDB WAL checkpointing, and boot reconcilers for zero-budget resilience."
kdp_status: "published"
---

# Graceful Degradation When Wi-Fi Drops or Power Cuts Mid-Build

## Key Signal
A zero-budget infrastructure running on an old mini-PC in Jūrmala must withstand unpredictable broadband drops, rolling blackouts, and unannounced reboots without operator intervention. This chapter establishes the robust self-healing mechanisms that keep the ten-site network running autonomously when the external internet cuts out.

## Was -> Is -> Will Be
- **Was:** Transient network hiccups, dropped API connections, or sudden power cuts left DuckDB journal files locked and systemd timers hanging mid-pipeline.
- **Is:** Integration of `NOOP_OFFLINE` preflight guards, dead proxy cleanup sweeps, aggressive WAL checkpointing, and a 90-second systemd boot reconciler.
- **Will Be:** Complete architectural stability across all ten domains, ensuring consistent visual and functional execution toward the upcoming Act III design consolidation.

## Chronicle Narrative
Operating on a minimalist budget in Latvia means embracing reality: broadband flickers, fiber lines undergo maintenance, and power supplies occasionally stumble. When building a ten-site publishing apparatus on a single local node, an abrupt network drop or unexpected power loss can easily corrupt database journals or leave orphaned python processes locking sqlite or DuckDB storage blocks. 

To solve this, I designed the `NOOP_OFFLINE` preflight guard system. Before any scheduled ingestion cron job or generation script executes across the ten `*.sok.lv` subdomains, a lightweight socket check tests local gateway reachability and DNS resolution. If the external network is unreachable, the pipeline does not throw a catastrophic traceback or hang indefinitely. Instead, it gracefully shifts into offline mode: skipping live API calls, falling back to local DuckDB snapshots, and logging the event to our Google Sheets control bus for later reconciliation when connectivity returns.

Simultaneously, unexpected power cuts demand rigorous database hygiene. DuckDB WAL (Write-Ahead Log) checkpointing was tuned to flush dirty pages aggressively during idle timer windows, paired with an atomic file-locking protocol that prevents half-written JSON payloads from polluting static export directories. When power is restored to the workstation, a dedicated 90-second systemd boot reconciler script sweeps the file system, clears stale lockfiles, validates the integrity of all eleven DuckDB instances, and verifies that local static assets are ready for immediate GitHub Pages deployment.

This resilience directly mirrors the editorial philosophy behind channels like @BasicEnglish40 and @kraser, where consistency matters more than raw bandwidth. Whether indexing basic vocabulary from simple.wikipedia.org or compiling celestial ephemerides for arcana.sok.lv, the system treats offline states not as catastrophic failures, but as expected operational conditions that require graceful, deterministic recovery.

## Profi Breakdown
- **NOOP_OFFLINE Preflight:** Python wrapper checking DNS and TCP gateways before pipeline execution, short-circuiting live API fetches when offline to prevent hang states.
- **DuckDB WAL Checkpointing:** Explicit execution of `CHECKPOINT` commands during routine maintenance intervals to merge journal logs and prevent file corruption during sudden power losses.
- **Systemd Boot Reconciler:** A custom startup unit configured with `ExecStartPre` guards that purge stale lockfiles, verify DuckDB headers, and reconcile Google Sheets spool logs within 90 seconds of reboot.
- **State Spooling:** When outbound network calls fail, generated telemetry payloads are spooled locally in append-only CSV buffers, awaiting batch synchronization with the centralized Google Sheets control register once connection is restored.

## Next in the Spine
The next chapter examines how a unified visual grammar and typography system are deployed across all ten specialized subdomains without bloating CSS bundles or breaking zero-token static generation.

## Sources & Verified Anchors
- [FSABC Chronicle Home](https://story.sok.lv/)
- [System Spine](https://story.sok.lv/spine/)
- [Live Network Status](https://www.sok.lv/live/)
- [Basic English Vocabulary](https://be850.sok.lv/words/)
- [Basic English YouTube Channel](https://www.youtube.com/@BasicEnglish40)
- [Visual Archive Channel](https://www.youtube.com/@kraser)
- [Simple English Wikipedia](https://simple.wikipedia.org/wiki/Basic_English)
