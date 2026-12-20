---
chapter_num: 9
act: 2
act_label: "Act II · Toolchain Trials, FSABC & Zero-Token Discipline"
date: "2026-12-20"
title: "Google Sheets & Docs as a Cross-Agent Memory Bus"
slug: "drive-sheets-multi-agent-bus"
milestone_tag: "ACT-II-CONTROL-BUS"
og_description: "Discover how Google Sheets and Docs serve as a zero-cost cross-agent memory bus, orchestrating asynchronous sessions across ten static sites."
kdp_status: "published"
---

# Google Sheets & Docs as a Cross-Agent Memory Bus

## Key Signal
Asynchronous multi-agent development requires a resilient, human-auditable control plane that survives local session drops without expensive enterprise brokers. By utilizing Google Sheets and Docs as a shared synchronization bus, the FSABC infrastructure maintains strict alignment across ten distinct static sites on zero budget.

## Was -> Is -> Will Be
- **Was:** Isolated agent terminal sessions dropping context across reboots, leading to fragmented file edits, conflicting branch states, and manual state reconciliation.
- **Is:** A structured Google Sheets pipeline queue and Agent Handshake protocol backed by 38 keyed architecture rules and local Git mirrors on debian-stellar-vapor.
- **Will Be:** Fully authenticated multi-model handoffs and automated free-tier rate-limit evasion without losing task state or corrupting production subdomains.

## Chronicle Narrative
When you run a ten-site publishing network from a single modest node in Latvia without venture capital or cloud credits, your biggest enemy isn't traffic—it's context drift. During the evolution of the stack, shifting between experimental LLM endpoints, local scripts, and manual curation created dangerous blind spots. If an agent session crashed halfway through updating `be850.sok.lv` or synchronizing the 2,764-video YouTube catalog spanning channels like `@BasicEnglish40` and `@kraser`, recovering the exact execution state became a detective story.

The solution emerged not from an expensive Redis cluster or a proprietary message queue, but from the humble, ubiquitous Google Drive ecosystem. By designating a specific Google Sheet as the central Pipeline Queue and Agent Handshake registry, every asynchronous builder session is forced to check in, declare its target subdomain, read the 38 keyed architecture rules, and log its completion status. 

Think of it as an asynchronous air-traffic control tower designed for code. When a zero-token Python collector finishes parsing a batch of Wikipedia-grounded references or computing tropical ephemeris for `skychapter.sok.lv`, it updates a spreadsheet row instead of relying solely on transient shell history. Combined with local Git mirrors and systemd execution locking, this simple mechanism ensures that whether an update is pushed via automated pipeline or manual intervention, the network remains cohesive, verifiable, and strictly aligned with our foundational educational goals.

## Profi Breakdown
- **Pipeline Queue & Agent Handshake:** The control bus uses flat tabular rows in Google Sheets to track active task locks, preventing concurrent agents from writing colliding updates to shared DuckDB instances.
- **38 Keyed Architecture Rules:** Embedded directly into the workspace initialization protocol, these rules govern zero-token discipline, static asset boundaries, and Trust Zone isolation across all ten `*.sok.lv` subdomains.
- **Zero-Cost Telemetry Integration:** Instead of telemetry SaaS fees, state transitions are logged locally into the 11 DuckDB files and mirrored to secure sheets for offline auditing and crash-recovery reconciliation.
- **Resilient Systemd Orchestration:** Background sync jobs on `debian-stellar-vapor` query the bus parameters before execution, ensuring jobs abort cleanly if a remote spreadsheet lock indicates maintenance or rate-limit saturation.

## Next in the Spine
The next chapter explores how the architecture survives strict API rate limits through intelligent two-tier model routing and fallback strategies.

## Sources & Verified Anchors
- [FSABC Chronicle Home](https://www.sok.lv/)
- [Story Spine & Chapters](https://story.sok.lv/spine/)
- [Basic English 850 Portal](https://be850.sok.lv/)
- [Sky Chapter Ephemeris](https://skychapter.sok.lv/)
- [Basic English YouTube Channel](https://www.youtube.com/@BasicEnglish40)
- [Kraser YouTube Channel](https://www.youtube.com/@kraser)
