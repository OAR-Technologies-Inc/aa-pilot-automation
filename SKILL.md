# AA Pilot Automation Skill — Overview

> **⚠️ Read [DISCLAIMER.md](./DISCLAIMER.md) before using this project. Automation of American Airlines pilot portals may violate their terms of service.**

This document is a high-level description of the capabilities implemented by the full skill. Working code, selectors, workflow scripts, and portal-specific glue live in the [Pro version](./README.md#get-pro-access).

---

## What the skill does

The skill lets an OpenClaw agent carry out a set of routine pilot-portal tasks that would otherwise require the pilot to log in and click through each portal manually.

| Capability | What it produces |
|---|---|
| **Schedule management** | Parses HI1/HI2 output from CCI into a structured schedule object (trip pairings, flights, report/release times, deadhead flags). |
| **PBS monitoring** | Watches bid windows and reports bid status / awards. |
| **TTS (trip trade)** | Finds open sequences that match configurable filters. |
| **DOTC (day-of-open-time)** | Surfaces premium sequences and assists with OG ballot submission. |
| **Deadhead check-in** | Handles T-24h check-in on deadhead legs that require it. |
| **Calendar sync** | Writes the parsed schedule to a Google Calendar with consistent event naming. |
| **Weather briefing** | Pulls aviation weather from `aviationweather.gov` for the pilot's upcoming trip. |

## How it's structured (Pro)

The Pro repository contains, in rough layering order:

1. **Session manager** — a Playwright-backed context that handles the AA portal's two-step login, persists session state to disk, and re-authenticates when that state expires.
2. **Portal clients** — thin wrappers around each portal (CCI, PBS, TTS, DOTC) that expose the tasks listed above as async functions.
3. **Parsers** — small, pure modules that turn portal output (mostly HI command text) into structured JSON.
4. **Task scripts** — top-level entry points that compose the above (e.g. a nightly `calendar-sync` run).

## What this repository contains

This public repository is documentation-only:

- [`README.md`](./README.md) — product description and how to get Pro access.
- [`DISCLAIMER.md`](./DISCLAIMER.md) — legal / ToS caveats. Read first.
- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — high-level layering.
- [`docs/CCI_SITEMAP.md`](./docs/CCI_SITEMAP.md) — navigation map of Crew Check-In.
- [`docs/HI_COMMANDS.md`](./docs/HI_COMMANDS.md) — reference for the HI command language.

Scripts, selectors, session handling code, and per-task workflows are intentionally **not** in this repository.
