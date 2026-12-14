# Mundo Triste y Loco — Automated Multi-Platform Media Pipeline Showcase

[![Status](https://img.shields.io/badge/Production-Active-22c55e?style=flat)](https://www.youtube.com/@MundoTristeyLoco)
[![Python](https://img.shields.io/badge/Orchestration-Python_3.11+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Channels](https://img.shields.io/badge/Distribution-4_Platforms-6366f1?style=flat)](#live-public-channels)
[![License](https://img.shields.io/badge/License-MIT_(Docs)-yellow.svg)](LICENSE)

Public architectural showcase and verified output log for **Mundo Triste y Loco** *(a Spanish-language visual essay & micro-documentary media brand)* — powered by an automated, end-to-end multimedia production and multi-platform publishing pipeline built in Python.

> **Intellectual Property & Security Notice:** This repository intentionally presents the **high-level system architecture, operational workflow, and verifiable public results** only. Underlying AI model selection, multi-engine routing logic, proprietary prompts, editorial scoring rules, schedules, and API credentials are kept private to protect intellectual property and operational security.

---

## 📺 Live Public Channels (Verifiable Output)

Every episode and visual dispatch published across these channels is produced and coordinated through this pipeline:

| Platform | Channel Link | Content Format |
| :--- | :--- | :--- |
| **YouTube** | [@MundoTristeyLoco](https://www.youtube.com/@MundoTristeyLoco) | Visual essays, Shorts, and narrated micro-documentaries |
| **TikTok** | [@mundotristeyloco](https://www.tiktok.com/@mundotristeyloco) | Vertical `9:16` narrated stories with synchronized subtitles |
| **Instagram** | [@mundotristeyloco](https://www.instagram.com/mundotristeyloco) | Automated Reels with synchronized captions |
| **Facebook** | [Mundo Triste y Loco](https://www.facebook.com/1148021338400401) | Video dispatches and `4:5` community engagement visuals |

---

## 📊 Verified Production Output (Oct – Dec 2026)

Tracked via local execution logs across all four channels:

* **153 unique video assets** compiled and published (`9:16` and `16:9` formats).
* **325 deduplicated multi-platform dispatches** logged across Instagram (`136`), TikTok (`78`), YouTube (`58`), and Facebook (`53`).
* **Multi-format cadence:** Coordinated thematic weekly arcs pairing vertical video releases with `4:5` community discussion visuals.

---

## 🏗️ System Equation & Stage Architecture

The pipeline follows a decoupled, **model-agnostic 5-stage equation** so individual engines or platform integrations can be swapped or upgraded without rewriting the core workflow:

```text
  [Input: Verified Topic & Editorial Brief]
                      │
                      ▼
  ┌───────────────────────────────────────────────────┐
  │ Stage 1 · Structured Editorial & Visual Planning  │
  │  • Thematic arc alignment & source verification   │
  │  • Public-domain archival asset selection         │
  └─────────────────────────┬─────────────────────────┘
                            ▼
  ┌───────────────────────────────────────────────────┐
  │ Stage 2 · Model-Agnostic Multi-AI Orchestration   │
  │  • Multiple AI engines coordinated via uniform    │
  │    JSON contracts (zero single-vendor lock-in)    │
  └─────────────────────────┬─────────────────────────┘
                            ▼
  ┌───────────────────────────────────────────────────┐
  │ Stage 3 · Voice, Pacing & Temporal Alignment      │
  │  • Automated narration & loudness normalization   │
  │  • Word-level subtitle synchronization            │
  └─────────────────────────┬─────────────────────────┘
                            ▼
  ┌───────────────────────────────────────────────────┐
  │ Stage 4 · Deterministic Media Compilation (V2)    │
  │  • Automated 9:16 video assembly & multi-line     │
  │    cover typography                               │
  │  • Automated 4:5 community visual rendering       │
  └─────────────────────────┬─────────────────────────┘
                            ▼
  ┌───────────────────────────────────────────────────┐
  │ Stage 5 · Resilient Multi-Platform Dispatch       │
  │  • Multi-channel API publishing + failover paths  │
  │  • Stateful handoff persistence & audit logging   │
  │  • OAuth token health monitoring                  │
  └───────────────────────────────────────────────────┘
                            │
                            ▼
  [Output: Live Public Videos & Community Posts across 4 Channels]
```

---

## 🚀 Latest Engineering Milestones (V2 — Dec 2026)

1. **Multi-Format Batch Engine (V2):** Generates synchronized multi-scene vertical videos (`9:16`) alongside standalone community visuals (`4:5`) in reproducible batches.
2. **Dynamic Multi-Line Cover Typography:** Automated title-card layout engine supporting multi-line visual headers without clipping safe zones across TikTok, Reels, and Shorts.
3. **Hybrid Visual Sourcing:** Combines verified public-domain archival imagery with original stylized visual scenes to strengthen editorial depth and compliance.
4. **Stateful Handoff & Recovery:** Cross-session JSON state persistence enables seamless operational continuity and fault isolation when a single platform token expires.
5. **Upload Failover Resilience:** Resilient media staging and automated retry/fallback paths reduce failed platform dispatches.

---

## 🧭 Build Your Own Version (Define Your Tools First)

Rather than publishing a turnkey clone of my private production system, this repository is structured as a **conceptual blueprint** to help builders design their own stack from scratch. Before writing code, define one tool per stage that fits your own hardware and requirements:

1. **Editorial & Planning Layer:** Select your preferred text/planning workflow and enforce a strict JSON schema between stages so you can swap tools later without rewriting downstream code.
2. **Narration & Timing Layer:** Choose a voice-generation approach and a timestamp-alignment method suited to your language and pacing style.
3. **Media Compilation Layer:** Standardize on one deterministic CLI compositor for your target aspect ratios (`9:16`, `4:5`, `16:9`) and invoke it safely via structured argument lists (`shell=False`).
4. **State & Publishing Layer:** Pick a lightweight local state tracker (JSON or SQLite) to prevent duplicate uploads, isolate OAuth tokens in `.env` files, and connect only the official APIs you actively publish to.

---

## 💬 Open Architecture Trade-Offs (Expert Feedback Welcome)

I am building and iterating on this pipeline as a hands-on learning project. If you are a senior engineer, architect, or DevOps practitioner reviewing this blueprint, I welcome Issues or suggestions on real trade-offs I am actively evaluating:

1. **Flat JSON State vs. SQLite / Task Queues:** Currently relying on local JSON logs for fast inspection and cross-session handoffs. At what volume or failure profile would you recommend migrating to SQLite or a lightweight queue on a single Windows workstation without over-engineering?
2. **Multi-Platform OAuth Token Lifecycle:** Managing independent OAuth expiration rules across 4 social APIs currently uses pre-flight health checks and manual re-consent fallbacks. What cleaner patterns do you recommend for resilient, zero-cloud-backend token management?
3. **Sequential Local Compilation on Constrained Hardware:** Running media assembly sequentially keeps CPU/RAM stable on older hardware, but increases batch wall-clock time. What lightweight checkpointing or crash-recovery patterns work best here without heavy container overhead?

*Spotted a flaw in the stage flow or a better engineering practice? Feel free to open an Issue — thoughtful critique helps me improve.*

---

## 🔒 Security & Operational Hygiene

* **No Secrets or Credentials:** OAuth tokens and API keys are isolated in local environment files outside version control.
* **No Proprietary Logic Exposed:** Internal prompts, scoring heuristics, exact posting schedules, and model routing configurations remain strictly private.
* **Safe Process Execution:** Local CLI rendering runs via structured argument lists (`shell=False`) on hardened Windows endpoints monitored with [`pc-sentinel`](https://github.com/untaldomi/pc-sentinel).

---

## 🌟 Follow the Live Results

Want to see what this architecture actually produces in the wild? Watch and follow **Mundo Triste y Loco** directly on any platform:

* ▶️ **YouTube:** [@MundoTristeyLoco](https://www.youtube.com/@MundoTristeyLoco)
* 🎵 **TikTok:** [@mundotristeyloco](https://www.tiktok.com/@mundotristeyloco)
* 📸 **Instagram:** [@mundotristeyloco](https://www.instagram.com/mundotristeyloco)
* 📘 **Facebook:** [Mundo Triste y Loco](https://www.facebook.com/1148021338400401)

---

## 📄 License

Public documentation and diagrams in this showcase repository are licensed under the MIT License — see [LICENSE](LICENSE). All brand assets, scripts, and published audiovisual content of **Mundo Triste y Loco** remain © 2026 Mundo Triste y Loco.
