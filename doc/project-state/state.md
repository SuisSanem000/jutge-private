# Project State & Living Log

> **Current Mandate (post-2026-11-12 pivot):** Keep `jtk` unchanged (`jtk` serves as the deterministic tool/MCP layer) and build a separate CLI/agent tool named **`pedit`** (problem editor) using the OpenRouter SDK (starting with DeepSeek v4, routing through Jutge's API later) plus a simple web interface to display problems kept in a folder.

## Table of Contents

- [1. People & Roles](#1-people--roles)
- [2. Directory Model](#2-directory-model)
- [3. Phase Registry (`projects/`)](#3-phase-registry-projects)
- [4. Meeting Decisions & Next Focus](#4-meeting-decisions--next-focus)
- [5. Timeline Log](#5-timeline-log)

---

## 1. People & Roles

| Person | Role |
|---|---|
| Jordi Petit | UPC Professor, Jutge.org creator & lead |
| Pau Fernandez | UPC collaborator & maintainer of `problem-editor` |
| Simin Shoeibi | UPC master's intern leading `pedit` architecture & delivery |

---

## 2. Directory Model

| Folder | Owner | Purpose |
|---|---|---|
| `resources/` | Simin | Read-only upstream clones (`resources/problem-editor/`, `resources/private-local/jutge_repos/`) and professor notes. Never modified by AI. |
| `doc/` | AI & Simin | AI assistant entry/rules, daily AI logs, project state, core topic translations/guides, and architecture references. |
| `projects/` | Simin & AI | Time-boxed 10–15 day deliverable phases for supervisor check-ins. |

---

## 3. Phase Registry (`projects/`)

| Phase | Deliverable | Dates | Status |
|---|---|---|---|
| [01-demo-20261112](../../projects/01-demo-20261112/README.md) | `.pbm` demo (`dominant-peaks.pbm`), Claude task, explanations, and Nov 12 presentation | 2026-11-11 – 2026-11-12 | Completed |
| [02-pedit-cli-and-viewer](../../projects/02-pedit-cli-and-viewer/README.md) | `pedit` CLI & PDF Problem Viewer (Minimum Viable Product) | 2026-11-26 – 2026-12-04 | MVP Ready for Dec 4 Meeting |
| `03-final-pedit-release` | Full-featured `pedit` CLI & PDF Viewer from [`projects/02-pedit-cli-and-viewer/README.md`](../../projects/02-pedit-cli-and-viewer/README.md#next-910-days-roadmap-finishing-dec-13-2026--final-phase) | 2026-12-05 – 2026-12-13 | Planned (Final Phase, due Dec 13) |

---

## 4. Meeting Decisions & Next Focus

- **2026-10-22 (Kickoff):** Support I/O and function (`no_main`) problems across C++, Python, Haskell, and Clojure; keep `.pbm` + `jtk` as ground truth; use AI + skills so teachers can author problems easily.
- **2026-11-12 (Pivot to `pedit`):**
  1. Keep `jtk` unmodified as the tool/MCP backend; build `pedit` around it to create and edit problems in a local folder.
  2. Catalog all problem-editing operations and design dedicated helper commands for common edits.
  3. Integrate the **OpenRouter SDK** (e.g., DeepSeek v4) with a clean path to route calls through Jutge's API later.
  4. Move long boilerplate from master prompts into skills so prompts focus strictly on the problem idea.
  5. Study DeepSeek agent/harness patterns (Jordi) and OpenCode with OpenRouter (Pau), and build a simple web PDF/problem viewer (no heavy architecture).

---

## 5. Timeline Log

- **2026-10-22:** Kickoff meeting with Jordi Petit and Pau Fernandez; goals and `.pbm` problem format defined.
- **2026-10-25:** Pau shared `problem-editor` specs, pedagogical constitution, 7 reference models, and Claude skills.
- **2026-10-27:** Jordi added private exam problems (`private-problems/`) to `problem-editor`.
- **2026-11-12:** Phase 1 demo (`dominant-peaks.pbm`) presented; direction pivoted from rewriting `jtk` to building `pedit` on top of unmodified `jtk`, OpenRouter SDK, and a minimal problem-viewer web UI.
- **2026-11-26 – 2026-11-27:** Implemented `pedit` CLI + Problem PDF Viewer in `projects/02-pedit-cli-and-viewer/problem-editor/pedit/`, verified OpenRouter (`openai/gpt-4o-mini`) + `jtk` closed loop, deployed public demo on `SuisSanem000/pedit-demo` GitHub Pages, and kept `jutge-org/problem-editor` at `6779486` pending demo sign-off.
- **2026-12-04 (Meeting MVP Prep):** Trimmed `pedit` CLI (10 commands) and PDF Viewer (3 tabs) to a rock-solid MVP for tonight's supervisor meeting; removed upstream `problem-editor` copy from `projects/02-pedit-cli-and-viewer/` so `projects/02-pedit-cli-and-viewer/` (`README.md`, `pedit/`, `demo-problems/`) mirrors `SuisSanem000/pedit-demo` identically; merged Phase 02 docs into `projects/02-pedit-cli-and-viewer/README.md` with the **Dec 13, 2026** final-phase roadmap and kept `projects/02-pedit-cli-and-viewer/doc/review-checklist.md` solely for Simin's local review.
- **2026-12-11 (v2 Presentation & Feature Release):** Upgraded `pedit-cli` (`pedit chat` with unified diff preview, `--dry-run`, `pedit presets` / `--preset`, deterministic `verify`/`clean`/`meta`/`handler`, ANSI color output) and `pedit-viewer` (6-tab inspector, side-by-side Split View, Dark/Light mode, live server `jtk` action bar, `fs.watch` + SSE auto-refresh, upgraded client-side LaTeX, keyboard shortcuts); fixed Split View local PDF compile, Dark Mode drag highlight, and static `manifest.json` metadata; pushed to `jutge-private` (`86f9d6d`) and `SuisSanem000/pedit-demo` (`c302010`, Pages deploy `48770407113` green).
- **2026-12-11 (UI Polish, Docs & `jutge-org/problem-editor` `v2.0.0` Release):** Redesigned `pedit-viewer` into a minimal 5-tab editorial UI (Light alabaster/emerald & Dark charcoal/sage) with split AI/non-AI copyable CLI quickstart cards; added `dominant-peaks.pbm` alongside `sum-evens.pbm` in `demo-problems/`; restructured `projects/02-pedit-cli-and-viewer/README.md` (plain-English overview, technical deep dive, and embedded v1+v2 demo checklist); updated private `doc/` (`professor-qa.md`, `review-checklist.md`, `demo-checklist.md`); added Rule 15 for `pedit-demo` -> `problem-editor` syncs; pushed to `SuisSanem000/pedit-demo` (`899a0d3`) and `jutge-org/problem-editor` (`a08facb`, `pedit-demo/` subfolder + prepended README without personal GitHub links + `v2.0.0` release with `pedit-cli.tar.gz`).
