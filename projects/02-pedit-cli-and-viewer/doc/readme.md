# Phase 02 — `pedit` CLI & Problem PDF Viewer (MVP)

## Table of Contents

- [What This Is (What This Achieves)](#what-this-is-what-this-achieves)
- [Connections to Our Nov 12 Meeting](#connections-to-our-nov-12-meeting)
- [Latest MVP Changes (2026-12-04)](#latest-mvp-changes-2026-12-04)
- [How I Built It](#how-i-built-it)
- [1. `pedit` CLI MVP Commands & Differences from `jtk`](#1-pedit-cli-mvp-commands--differences-from-jtk)
- [2. Problem PDF Viewer MVP & Live Demo](#2-problem-pdf-viewer-mvp--live-demo)
- [Technical Details](#technical-details)
- [Related Docs](#related-docs)

---

## What This Is (What This Achieves)

- **Minimum Viable Product (MVP) ready for tonight's meeting (Dec 4):** One unified `pedit/` tool pairing the AI-assisted Jutge problem-editor CLI with the Problem PDF Viewer on top of unmodified `jtk` (`4.4.50`).
- **Focused working scope (full polish in Phase 03 next week):** Trimmed to 10 rock-solid CLI commands and a clean 3-tab PDF Viewer; remaining features are tracked in [Next Week To-Do (Phase 03)](./next-week-todo.md).
- **Live public demo:** [pedit CLI & PDF Problem Viewer](https://suissanem000.github.io/pedit-demo/) — CLI download/commands at the top and interactive Problem PDF Viewer (with browser-only **Open `.pbm` from PC** + drag-and-drop) below.

---

## Connections to Our Nov 12 Meeting

| What We Discussed (Nov 12) | What I Built in `pedit` MVP |
|---|---|
| Keep `jtk` unmodified as the deterministic backend | `pedit` wraps `jtk` (`build`, `pdf`, `lint`) via `src/jtk.ts` without touching `jtk` |
| Separate author/inspector CLI helpers around `.pbm` folders | Added `list`, `status`, `show`, `build`, `pdf`, and `lint` with read/write safety guards |
| Integrate OpenRouter SDK (cheap models, easy to route via Jutge later) | Built `src/ai.ts` with `@openrouter/sdk` (`openai/gpt-4o-mini` default) + `models`, `create`, `edit` |
| Move long boilerplate out of prompts into skills | `loadSkillsPrompt()` loads Jutge specs and skills automatically on the server/CLI side |
| Build a simple web PDF/problem viewer (no heavy architecture) | Single-page HTML viewer (`public/index.html`) served locally by `pedit viewer` or static GitHub Pages |

---

## Latest MVP Changes (2026-12-04)

- **CLI trimmed to 10 core commands:** Kept `list`, `status`, `show`, `build`, `pdf`, `lint`, `models`, `create`, `edit`, and `viewer`; moved `chat`, `presets`, `meta`, `handler`, `verify`, and `clean` to [Phase 03 To-Do](./next-week-todo.md).
- **PDF Viewer trimmed to 3 core tabs:** Kept **PDF Statement** (with client-side compilation fallback for local unbuilt `.pbm` folders), **LaTeX**, and **Solution**, plus language switcher, search filter, `Open .pbm from PC` / drag-and-drop, `localStorage` persistence, and `Clear`. Removed **Samples**, **Handler & Meta**, **Logs**, exam PDF buttons, and live action buttons (`Rebuild PDF`, `jtk make`, `jtk lint`) for Phase 03.
- **Public repo privacy verified:** Untracked and gitignored `doc/core-topics/problem-editor-en/` and `.cache_ggshield` in `jutge-private`; `pedit-demo` holds only `pedit/` and synthetic `demo-problems/sum-evens.pbm`.

---

## How I Built It

- **Step 1 — Wrapped `jtk` safely:** Built `src/jtk.ts` and `src/pbm.ts` to inspect `.pbm` folders, run `generate.ts` + `jtk`, and block unsafe writes (`*.cor`, `problem.yml`, `../`) and unsafe reads (`show ... problem.yml`).
- **Step 2 — Added OpenRouter closed-loop editing:** Built `src/ai.ts` so `create` and `edit` load Jutge specs/skills, generate JSON file edits, apply safe writes, and auto-retry if `jtk make` or `jtk lint` fails.
- **Step 3 — Built PDF generation + web viewer:** Built `src/pdf.ts` (`jtk make pdf` + headless Chrome fallback), `src/viewer-server.ts` (`pedit viewer`), and `src/export-static.ts` (static GitHub Pages bundle with client-side browser PDF compilation and `localStorage` persistence).

---

## 1. `pedit` CLI MVP Commands & Differences from `jtk`

### Core MVP Commands (10)

| Category | Command | Purpose |
|---|---|---|
| **Inspect** | `pedit list [--dir <path>] [--json]` | Discover `.pbm` folders |
| **Inspect** | `pedit status <problem.pbm> [--json]` | Summarize languages, PDFs, solutions, tests |
| **Inspect** | `pedit show <problem.pbm> [file] [--json]` | Print summary or file (blocks `problem.yml` / `../`) |
| **Deterministic `jtk`** | `pedit build\|pdf\|lint <problem.pbm> [--json]` | Run `generate.ts` + unmodified `jtk` |
| **AI authoring** | `pedit models [--json]` | List cheap OpenRouter models |
| **AI authoring** | `pedit create <dir.pbm> "<idea>" [--model <id>] [--json]` | Create + build + lint new `.pbm` |
| **AI authoring** | `pedit edit <dir.pbm> "<instruction>" [--model <id>] [--json]` | Edit + rebuild + lint existing `.pbm` |
| **Web Viewer** | `pedit viewer [--dir <path>] [--port 3456]` | Start local PDF Problem Viewer server |

### Differences from `jtk`

| Dimension | `jtk` (Unchanged) | `pedit` (MVP Tool) |
|---|---|---|
| **Role** | Deterministic build, test, PDF, lint, upload | AI authoring, editing & PDF viewer |
| **Model** | Fixed Jutge API (`openai/gpt-6-luna`) | OpenRouter SDK (default `openai/gpt-4o-mini`) |
| **Prompts** | Hardcoded | External Jutge `spec/` & `skills/` |
| **Loop** | One-shot | Closed-loop `jtk` retries (blocks `*.cor`/`problem.yml` writes) |

---

## 2. Problem PDF Viewer MVP & Live Demo

| Target | Contents | Link / Status |
|---|---|---|
| **Public Pages Demo** (`SuisSanem000/pedit-demo`) | MVP `pedit/` + `demo-problems/sum-evens.pbm` | [Live Page](https://suissanem000.github.io/pedit-demo/) • [Repo](https://github.com/SuisSanem000/pedit-demo) |
| **Local Source** (`projects/02-pedit-cli-and-viewer/problem-editor/pedit/`) | CLI + Viewer + Tests | Gitignored source of truth |
| **Private Upstream** (`jutge-org/problem-editor`) | Paused at `6779486` (2026-11-11) | Deferred until Phase 03 final sign-off |

- **Local live server (`pedit viewer --dir ..`):** Serves problems locally and auto-builds missing PDFs on demand (`jtk make pdf` + Chrome fallback).
- **Static GitHub Pages:** Serves `sum-evens.pbm` plus browser-only **Open `.pbm` from PC** / drag-and-drop (client-side PDF rendering, saved locally across refreshes via `localStorage`, **Clear** button, nothing uploaded).

---

## Technical Details

- **Modules (`pedit/src/`):** `index.ts` (10-command MVP router + `show` read guard), `jtk.ts` (`jtk` + `generate.ts` runner), `pbm.ts` (scanner & write guard), `pdf.ts` (`jtk make pdf` + Chrome fallback), `ai.ts` (`@openrouter/sdk` + 2-retry loop), `viewer-server.ts` (3 read endpoints + PDF auto-build), `export-static.ts` (static manifest + problem bundle exporter), and `public/index.html` (3-tab MVP viewer).
- **Verification:** `bun test` (3/3 pass), `list`/`status`/`show`/`lint` CLI checks, static export, and live `pedit viewer` HTTP/PDF checks verified on 2026-12-04.

---

## Related Docs

- [Next Week To-Do (Phase 03 Final Phase)](./next-week-todo.md)
- [Phase 02 Issues Log](./issues.md)
- [Supervisor Email Draft](./supervisor-email.md)
