<!--
Profile README for the repo RyosukeMondo/RyosukeMondo (public, README.md at root).
banner.png = the 1280x640 GitHub banner from VISUAL.md, committed next to this file.
All numbers come from drone/README.md (RESULTS block). Re-check before publishing.
-->

![](banner.png)

# Ryosuke Mondo

**Now:** Head of DX & IT at Fab Forward (Sakai, Osaka). 16 years in the field — 6 as a systems engineer, 2 in field service, 8 in IT consulting. I change how work is put together, with visualization and autonomous systems, and I show it with things that run and numbers they produce.

## What I build

- **Fault tests for autonomous systems.** Break the system on purpose, reproducibly, and judge the result from the system's own logs.
- **Visualizations that settle a question.** Raw logs turned into pages and replays where everyone reaches the same verdict.
- **Automation for apps that have no API.** Drive the real UI (Chrome over CDP) when the official route doesn't exist.
- **In Rust, Python, TypeScript and C#.** Engines, CLIs, APIs and desktop apps.

## Three repos

### [drone](https://github.com/RyosukeMondo/drone) — what PX4 does when the companion computer fails

A MAVSDK offboard companion, PX4 v1.17.0 SITL with Gazebo Harmonic in Docker, a harness that breaks the companion in 10 ways mid-flight, and a judge that reads the verdict out of PX4's own ULog. 10 scenarios × 3 runs = 30 runs, fresh SITL each time, CI weekly.

- Companion process killed (`process_kill`) → PX4 leaves offboard in about 1.0 s (0.99–1.08 s).
- Companion frozen while MAVSDK keeps streaming the last setpoint → PX4 never notices; drift is over 50 m (up to 50.5 m) when observation ends, and still growing.
- An external supervisor turns *frozen* into *silent*, and the same harness measures that fix.

Limits: simulation only (SITL), not yet on hardware; one flight plan, one speed, one fault instant per scenario.

[Results page and replay](https://ryosukemondo.github.io/drone/) · `make faults`

### [keyrx](https://github.com/RyosukeMondo/keyrx) — keyboard remapping engine in Rust

Tap-hold, layers, and permissive hold.

### [teams-browser](https://github.com/RyosukeMondo/teams-browser) — Microsoft Teams without the Graph API

Read and write Teams from Windows by driving a real Chrome over CDP. No Graph API, no app registration.

Also: [FluentPDF](https://github.com/RyosukeMondo/FluentPDF) (WinUI 3 PDF app) · [u-pri](https://github.com/RyosukeMondo/u-pri) (shipping-label API, dashboard and MCP for Yu-Pack Print R) · [blddb](https://github.com/RyosukeMondo/blddb) (Rubik's Cube blindfolded database)

## How I run my own machines

Two private repos keep several Linux machines and their projects working as one system. The code is private; the design is not.

- **`fleet`** — one ledger of projects for all machines. A project is entered before its folder exists, so every machine agrees on what lives where. Projects reach each other only by name — a service at `http://NAME.local`, a shared tool from `PATH` — never by `localhost:PORT` or another repo's path, so any project can move to another machine. `fleet services --tight` lists every reference that would break on a move, and a change that adds one isn't finished.
- **`secrets`** — every key and login in one vault, age-encrypted per machine, read with `secret get NAME` or `secret exec NAME -- CMD`. Nothing in plaintext files; `fleet keys` fails while anything still is.

## Writing

- Blog (visualization, tools): [tech-visual.blog](https://tech-visual.blog/)
- X: [@PROGRESS_mondo](https://x.com/PROGRESS_mondo) (Japanese)
- note, Zenn: *(links added at rollout)*

## Contact

LinkedIn message or X DM. Happy to talk about autonomous systems, robotics software and DX work.

<sub>Interests outside work: Web3, generative AI for art, text and music.</sub>
