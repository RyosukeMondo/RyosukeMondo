<!--
Profile README for the repo RyosukeMondo/RyosukeMondo (public, README.md at root).
banner.png = the 1280x640 GitHub banner from VISUAL.md, committed next to this file.
All numbers come from drone/README.md (RESULTS block). Re-check before publishing.
-->

![](banner.png)

# Ryosuke Mondo

I build things that run and report the numbers they produce: automation for apps that have no API, fault tests for autonomous systems, and pages that turn logs into a verdict. 16 years in the field — 6 as a systems engineer, 2 in field service, 8 in IT consulting; now Head of DX & IT at Fab Forward (Sakai, Osaka).

## Work with me

I take contract work, scoped and priced up front, with something running at the end of the first week:

- **Adapt a business system to your company** — nine in-house bases (orders, inventory, CRM, AI-OCR, attendance, booking, production, knowledge, quotes), designed from 3,013 public requests by Japanese SMEs, reshaped to your forms and steps. 4–8 weeks.
- **Wire a web app that has no API into your tools** — a CLI and HTTP API (MCP if you need it) that drive a real Chrome over CDP. 2–3 weeks.
- **Break your autonomous system on purpose** — fault scenarios in SITL, repeated runs on a fresh simulator, a judge that reads pass/fail from the flight log, one command to reproduce. 3–4 weeks.
- **Turn your logs into one page that settles the question** — rebuilt from the raw data by one command, every figure linked to its source. 1–2 weeks.

Scope, deliverables and a fixed price on one page within 3 business days of a free 30-minute call.
**[Ask about a project](https://ryosukemondo.github.io/?from=gh-readme#contact)** (page in Japanese; English is fine)

## What I build

- **Fault tests for autonomous systems.** Break the system on purpose, reproducibly, and judge the result from the system's own logs.
- **Visualizations that settle a question.** Raw logs turned into pages and replays where everyone reaches the same verdict.
- **Automation for apps that have no API.** Drive the real UI (Chrome over CDP) when the official route doesn't exist.
- **In Rust, Python, TypeScript and C#.** Engines, CLIs, APIs and desktop apps.

## Three repos

### [drone](https://github.com/RyosukeMondo/drone) — what PX4 does when the companion computer fails

A MAVSDK offboard companion, PX4 v1.17.0 SITL with Gazebo Harmonic in Docker, a harness that breaks the companion in 10 ways mid-flight, and a judge that reads the verdict out of PX4's own ULog. 10 scenarios × 3 runs = 30 runs, fresh SITL each time, CI weekly.

- Companion process killed (`process_kill`) → PX4 leaves offboard in about 1.0 s (0.99–1.08 s).
- Companion frozen while MAVSDK keeps streaming the last setpoint → PX4 stays in offboard and keeps flying it; drift is over 50 m (up to 50.5 m) when observation ends, and still growing.
- An external supervisor turns *frozen* into *silent*, and the same harness measures that fix.

Limits: simulation only (SITL), not yet on hardware; one flight plan, one speed, one fault instant per scenario.

[Results page and replay](https://ryosukemondo.github.io/drone/) · `make faults`

### [keyrx](https://github.com/RyosukeMondo/keyrx) — keyboard remapping engine in Rust

Tap-hold, layers, and permissive hold.

### [teams-browser](https://github.com/RyosukeMondo/teams-browser) — Microsoft Teams without the Graph API

Read and write Teams from Windows by driving a real Chrome over CDP. No Graph API, no app registration.

Also: [FluentPDF](https://github.com/RyosukeMondo/FluentPDF) (WinUI 3 PDF app) · [u-pri](https://github.com/RyosukeMondo/u-pri) (shipping-label API, dashboard and MCP for Yu-Pack Print R) · [blddb](https://github.com/RyosukeMondo/blddb) (Rubik's Cube blindfolded database)

## How I run my own machines

Several Linux machines run as one system: every project can move to another machine and keep working, and no key lives in a plaintext file. The code is private.

## Writing

- Blog (visualization, tools): [tech-visual.blog](https://tech-visual.blog/)
- X: [@PROGRESS_mondo](https://x.com/PROGRESS_mondo) (Japanese)
- note, Zenn: *(links added at rollout)*

## Contact

For work: [the form on ryosukemondo.github.io](https://ryosukemondo.github.io/?from=gh-readme#contact). Otherwise LinkedIn message or X DM.

