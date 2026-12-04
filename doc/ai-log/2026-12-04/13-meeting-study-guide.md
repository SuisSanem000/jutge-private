# 2026-12-04 — Meeting Study Guide (Merged Summary of Today's Work)

> Complete, easy-to-study summary of everything done today (**2026-12-04**) across `01.md`–`12.md`, up to date with the final split into `pedit-cli/` and `pedit-viewer/`.

## Table of Contents

- [1. Big Picture: What We Are Presenting Tonight](#1-big-picture-what-we-are-presenting-tonight)
- [2. Tool 1: `pedit-cli/` (AI Problem Editor CLI)](#2-tool-1-pedit-cli-ai-problem-editor-cli)
- [3. Why `skills/` Are `.md` Files & How the AI Loop Works](#3-why-skills-are-md-files--how-the-ai-loop-works)
- [4. Tool 2: `pedit-viewer/` (Problem PDF Viewer)](#4-tool-2-pedit-viewer-problem-pdf-viewer)
- [5. Live Demo Commands (Copy & Run)](#5-live-demo-commands-copy--run)
- [6. Privacy & Repo Setup (What Is Where)](#6-privacy--repo-setup-what-is-where)
- [7. Next Steps (Final Phase — Finishing Dec 13, 2026)](#7-next-steps-final-phase--finishing-dec-13-2026)

---

## 1. Big Picture: What We Are Presenting Tonight

- **Goal from Nov 12 meeting:** Keep `jtk` untouched (`@jutge.org/toolkit 4.4.50`) as the deterministic backend, and build our own AI problem-authoring CLI + lightweight web PDF viewer around it.
- **Today's MVP:** Two **completely separate, self-contained tools** inside `projects/02-pedit-cli-and-viewer/` (mirrored identically to [SuisSanem000/pedit-demo](https://github.com/SuisSanem000/pedit-demo)):
  1. **`pedit-cli/`** — Terminal AI problem editor & `.pbm` inspector.
  2. **`pedit-viewer/`** — Minimal single-page Problem PDF Viewer (local Bun server + live GitHub Pages).
- **Timeline message for supervisors:** Tonight is a rock-solid **MVP**. The full feature set will be finished by **December 13, 2026** for our next meeting.

---

## 2. Tool 1: `pedit-cli/` (AI Problem Editor CLI)

### `jtk` vs. `pedit-cli`

| Dimension | `jtk` (Unchanged) | `pedit-cli` (MVP) |
|---|---|---|
| **Role** | Build, test, compile PDF, lint, upload | AI authoring/editing + `.pbm` inspection |
| **LLM & Provider** | Fixed Jutge API (`openai/gpt-6-luna`) | OpenRouter SDK (`openai/gpt-4o-mini` default, Gemini Flash Lite, DeepSeek v3) |
| **Prompts** | Hardcoded inside `jtk` | Self-contained `pedit-cli/skills/*.md` |
| **Loop** | One-shot | Closed-loop retries: AI edits -> `jtk make` + `jtk lint` (up to 2 retries) |
| **Safety** | Generates `.cor`, reads `problem.yml` | Never writes `*.cor` or `problem.yml`; `show` blocks reading `problem.yml` or `../` |
| **PDF Fallback** | `jtk make pdf` only | `jtk make pdf` + headless Chrome HTML-to-PDF fallback |

### Does it actually use AI to generate, edit, and solve?

- **Yes:** `pedit create` and `pedit edit` call real OpenRouter models (`@openrouter/sdk`), not mocks.
- During `pedit create`, the AI writes the statement (`problem.en.tex`), metadata (`problem.en.yml`), `handler.yml`, sample inputs (`sample-*.inp`), and the golden **`solution.cc`**; then `jtk make` compiles and runs `solution.cc` to generate `.cor` outputs.
- `pedit edit` reads existing `.pbm` files, applies safe AI edits, and rebuilds/lints via `jtk`.

### 10 MVP Commands

- **Inspect (no API key):** `list`, `status`, `show`
- **Deterministic `jtk` wrappers (no API key):** `build`, `pdf`, `lint`
- **AI commands:** `login` (saves token to `~/.pedit.env`), `models`, `create`, `edit`

---

## 3. Why `skills/` Are `.md` Files & How the AI Loop Works

- **Why Markdown (`.md`)?**
  1. LLMs understand Markdown headings, bullet lists, and code blocks natively.
  2. Professors/teachers can read and adjust rules in plain English without touching TypeScript code (directly matching the Nov 12 goal of moving boilerplate out of prompts).
  3. Cleanly separated into 3 self-contained files in `pedit-cli/skills/` (zero dependency on the private `problem-editor` repo):
     - `system-prompt.md` — JSON output contract + `.pbm` rules.
     - `authoring-skill.md` — `.pbm` folder layout, LaTeX macros, and `jtk` verification.
     - `pedagogy-and-cpp.md` — Clear statement guidelines + clean C++17 standards.
- **How `pedit-cli/src/ai.ts` uses them:**
  1. `loadSystemPrompt()` reads all three `.md` files and sends them as the **`system` message**.
  2. Your short problem idea (plus existing files on `edit`) goes in the **`user` message**.
  3. The model returns JSON file edits -> `applyFileWrites()` writes safe files (blocking `*.cor` and `problem.yml`) -> `generate.ts` + `jtk make` + `jtk lint` run.
  4. If `jtk` reports an error, `runClosedLoopAi()` feeds the error back to the model for up to **2 automatic retries**.

---

## 4. Tool 2: `pedit-viewer/` (Problem PDF Viewer)

- **Two modes from one HTML file (`pedit-viewer/public/index.html`):**
  1. **Local Live Server (`src/viewer-server.ts`):** Serves local `.pbm` folders and builds missing PDFs on demand (`jtk make pdf` + Chrome fallback).
  2. **Static GitHub Pages (`src/export-static.ts`):** Live at [https://suissanem000.github.io/pedit-demo/](https://suissanem000.github.io/pedit-demo/) with `demo-problems/sum-evens.pbm`.
- **Key MVP features:**
  - **3 clean tabs:** `PDF Statement`, `LaTeX`, `Solution`.
  - **Open `.pbm` from PC / Drag-and-drop:** Opens local `.pbm` folders (including `en/`, `ca/`, `es/` subfolders) in the browser with nothing uploaded.
  - **Browser-side PDF compilation:** If a dropped `.pbm` folder has `.tex` without a `.pdf`, the browser compiles a readable PDF locally using KaTeX + `html2pdf.js`.
  - **Persistent ordering:** Newly opened problems appear **on top**, stay in the exact same order after page refresh via `localStorage`, and can be cleared with **Clear**.

---

## 5. Live Demo Commands (Copy & Run)

### CLI (`pedit-cli/`)

```bash
cd projects/02-pedit-cli-and-viewer/pedit-cli
bun test
bun run src/index.ts --help
bun run src/index.ts list --dir ../demo-problems
bun run src/index.ts status ../demo-problems/sum-evens.pbm
bun run src/index.ts show ../demo-problems/sum-evens.pbm problem.en.tex
bun run src/index.ts lint ../demo-problems/sum-evens.pbm --json
```

Save your OpenRouter key once and test live AI authoring:

```bash
bun run src/index.ts login "<your-openrouter-key>"
bun run src/index.ts create /tmp/test-sum.pbm "Read two integers a and b and print a+b." --json
bun run src/index.ts edit /tmp/test-sum.pbm "Add edge case samples for zero and negative numbers." --json
rm -rf /tmp/test-sum.pbm
```

### Viewer (`pedit-viewer/`)

```bash
cd projects/02-pedit-cli-and-viewer/pedit-viewer
bun run src/viewer-server.ts --dir ../demo-problems --port 3456
```

---

## 6. Privacy & Repo Setup (What Is Where)

- **`jutge-private` (public):** Untracked & gitignored `doc/core-topics/problem-editor-en/` and `.cache_ggshield`. Contains `projects/02-pedit-cli-and-viewer/` (`README.md`, `pedit-cli/`, `pedit-viewer/`, `demo-problems/`, plus private `doc/`).
- **`SuisSanem000/pedit-demo` (public):** Mirrors `README.md`, `pedit-cli/`, `pedit-viewer/`, `demo-problems/`, and `.github/workflows/pages.yml` (**no `doc/`**, **no upstream `problem-editor` files**).
- **`resources/private-local/problem-editor/`:** Strictly local & gitignored.
- **`jutge-org/problem-editor`:** Paused at `6779486` until final Phase 03 sign-off.

---

## 7. Next Steps (Final Phase — Finishing Dec 13, 2026)

- **`pedit-cli/`:** Multi-turn `pedit chat` with diff preview, teacher `--preset` flags, deterministic helpers (`meta`, `handler`, `verify`, `clean`), Jutge API proxy routing, and `no_main` + Python/Haskell/Clojure templates.
- **`pedit-viewer/`:** **Samples**, **Handler & Meta**, and **Logs** tabs; live `Rebuild PDF` / `jtk make` / `jtk lint` toolbar actions; higher-fidelity offline LaTeX-to-PDF; and live file watching.
- **Final delivery:** One clean commit to `jutge-org/problem-editor` (without `.github/workflows/pages.yml`) after supervisor sign-off.
