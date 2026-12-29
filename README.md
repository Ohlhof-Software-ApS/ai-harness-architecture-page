# AI Agent Harnesses & Hardened Sandbox Architecture — Engineering Case Study

> **From Custom Loops (`Mega Shaper`, Sept 2025) → Experimental Full-System PoCs (`Micro Shaper`, Gen 1.5) → Contract-Driven Engine (`Gantry`, Gen 2) → Hardened Linux Sandbox & Pull-Only Agentic Software Factory (Gen 3)**

Static engineering write-up deployed via GitHub Pages (`.github/workflows/pages.yml` → `site/index.html`, triggered on `master`).

## Repositories & Blueprints Covered

| Stage | Artifact / Repository | Stack | Role |
| --- | --- | --- | --- |
| **Gen 1** (`2025-09-27`) | `ai_project_shaper` (Mega Shaper) | Flutter / Dart (666 commits total) | Daily Plan → Code → Vision-QA workhorse; still used for simple non-agentic sparring calls |
| **Gen 1.5** (`2026-09-12`) | `ai_project_shaper/lib/v2/` (Micro Shaper) | Flutter / Dart (~19k LOC, 16 test files) | Unattended multi-project Flash-model PoC experiment (Flutter + Web + API for a few EUR/DKK); direct Dart blueprint for `ai_core` & `Gantry` |
| **Gen 2** (`2026-10-08`) | `ohlhof_software_ai_core` | Pure Dart (123 passing tests) | 4 structured providers (incl. EU Lyceum), 4-dialect schema compiler, KMP `StreamWatchdog`, `ScopedPathGuard`, `ShellRunner` |
| **Gen 2** (`2026-10-08`) | `ohlhof_software_gantry` | Dart (887 tests + GitHub Pages) | Contract-driven loops (`*.run.yaml`), baseline-aware gates, `CitationValidator`, `StopRules`, `RoomRedactor` |
| **Gen 2** (`2026-10-21`) | `ohlhof_software_gantry_web` | TypeScript / React 19 (285 tests) | Multi-Voice Command Room, Escalation Inbox, ManualTaskList & Spend Telemetry |
| **Gen 3** (`2026-Q4`) | `visual-ux-qa-tool` | TypeScript / Playwright (MIT) | `<30 ms` `$0` deterministic Layer-1 DOM/WCAG audit + Layer-1.5 click-through smoke CLI |
| **Gen 3** (`2026-Q4`) | _Hardened Linux Sandbox & Pull-Only Software Factory_ | Linux / Root Proxy Vaults / Outbound Long-Poll | Operational repos intentionally private for OpSec; full zero-inbound pull architecture documented on `site/index.html` |

## Deployment

Push to `master` and ensure **Settings → Pages → Source: GitHub Actions** is enabled once on GitHub.

MIT License · Frank Ole Ohlhof / Ohlhof Software ApS
