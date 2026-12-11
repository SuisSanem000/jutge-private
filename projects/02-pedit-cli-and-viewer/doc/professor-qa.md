# Professor Q&A — Study Guide (`pedit-cli` & `pedit-viewer`)

> Private study sheet for Simin (stays in `jutge-private`, never copied to `pedit-demo` or `problem-editor`).

## 30-Second Cheat Sheet (Quick Skim)

- **`pedit-cli` vs `jtk`:** `jtk` stays 100% untouched (build, test, PDF, lint, upload). `pedit-cli` is a separate AI wrapper around it.
- **Skills (`skills/*.md`):** Rules live in Markdown files (`system-prompt`, `authoring-skill`, `pedagogy-and-cpp`) so prompts stay short and editable without touching code.
- **What goes to AI:** Every call sends all 3 skills + safe current files + instruction (`+ --preset`). `pedit chat` caps conversation history to the **last 6 turns**.
- **OpenRouter -> Jutge API:** All LLM calls go through one function (`callOpenRouter()` in `src/ai.ts`) — swap that 1 function later to route through Jutge's API.
- **Safety Guards:** Code blocks `*.cor` writes, `problem.yml` reads/writes, and `../` path traversal in `pedit-cli` (`assertSafeRelativePath`, `pedit show`) and `pedit-viewer`.
- **No Unwanted Edits:** AI proposes changes in memory -> prints unified `+`/`-` diff -> `--dry-run` exits without writing; `pedit chat` asks `[y/N]` first.
- **Closed-Loop Self-Repair:** After writing, `pedit` runs `generate.ts` + `jtk make all` + `jtk make pdf` + `jtk lint`, and feeds errors back to AI up to **2 retries**.
- **Simple Viewer Stack:** Single HTML/CSS/JS file (`public/index.html`) + Bun server — zero React/Next.js build step.
- **Dual Mode (Local vs GitHub Pages):** Probes `GET /api/problems` on load: if found -> **Live Bun Server** (shows `jtk` buttons + Live Sync); if not -> **Static Pages** (hides server buttons).
- **In-Browser PDF (No Upload):** Dropped `.pbm` folders without a `.pdf` are compiled client-side using **KaTeX** + **`html2pdf.js`** into a `Blob` URL.
- **`localStorage`:** Saves theme (`light`/`dark`) and small safe text files (`.tex`, `.yml`, solutions, `sample-*`, skipping `private-*` and `>100 KB`). PDFs are never stored as binaries; they recompile on refresh.
- **Live Sync:** Local server watches the `.pbm` folder (`fs.watch`, 300 ms debounce) and pushes `problem-changed` via **SSE (`GET /api/events`)** to auto-refresh the browser.

---

## Detailed Q&A

### Quick Index

**Part A — Architecture & AI Choices**
1. [Why build `pedit-cli` separately instead of modifying `jtk`?](#1-why-build-pedit-cli-separately-instead-of-modifying-jtk)
2. [Why put rules in `skills/*.md` instead of hardcoding prompts?](#2-why-put-rules-in-skillsmd-instead-of-hardcoding-prompts)
3. [How do you decide what gets sent to the AI API on each request?](#3-how-do-you-decide-what-gets-sent-to-the-ai-api-on-each-request)
4. [Why use OpenRouter, and how do we switch to Jutge's own API later?](#4-why-use-openrouter-and-how-do-we-switch-to-jutges-own-api-later)

**Part B — Safety & Editing Workflow**
5. [How do you stop the AI from corrupting `.cor` outputs or leaking `problem.yml`?](#5-how-do-you-stop-the-ai-from-corrupting-cor-outputs-or-leaking-problemyml)
6. [How do `pedit chat` and `--dry-run` prevent unwanted edits?](#6-how-do-pedit-chat-and---dry-run-prevent-unwanted-edits)
7. [What happens if `jtk make` or `jtk lint` fails after an AI edit?](#7-what-happens-if-jtk-make-or-jtk-lint-fails-after-an-ai-edit)

**Part C — Web Viewer & Browser Choices**
8. [Why build `pedit-viewer` as a single HTML file + Bun instead of React/Next.js?](#8-why-build-pedit-viewer-as-a-single-html-file--bun-instead-of-reactnextjs)
9. [How does one viewer work on both GitHub Pages and a local computer?](#9-how-does-one-viewer-work-on-both-github-pages-and-a-local-computer)
10. [How does the viewer render a PDF on GitHub Pages when a folder has no `.pdf` file?](#10-how-does-the-viewer-render-a-pdf-on-github-pages-when-a-folder-has-no-pdf-file)
11. [What do you save in browser `localStorage` — the PDF or the problem files?](#11-what-do-you-save-in-browser-localstorage--the-pdf-or-the-problem-files)
12. [How does Live Sync (auto-refresh) work between `pedit-cli` and `pedit-viewer`?](#12-how-does-live-sync-auto-refresh-work-between-pedit-cli-and-pedit-viewer)

---

## Part A — Architecture & AI Choices

### 1. Why build `pedit-cli` separately instead of modifying `jtk`?

**TL;DR:** `jtk` is the trusted ground-truth engine (build, test, PDF, lint, upload), while `pedit-cli` is a separate AI wrapper around it.

- **Matches the Nov 12 decision:** Keep `jtk` (`@jutge.org/toolkit`) 100% untouched so we never break existing Jutge workflows.
- **Clear separation of jobs:**
  - `jtk` = deterministic tools (compile C++, generate `.cor` outputs, build PDFs, lint).
  - `pedit-cli` = AI authoring, chat, diff preview, teacher presets, and problem inspection.
- **Easier to maintain:** `jtk` updates independently; `pedit-cli` just calls `jtk` commands as subprocesses.

---

### 2. Why put rules in `skills/*.md` instead of hardcoding prompts?

**TL;DR:** Teachers and maintainers can edit `.md` files to improve AI behavior without touching TypeScript code.

- **Keeps user prompts short:** Long `.pbm` format rules and C++ pedagogy live in `pedit-cli/skills/`, so the teacher only types the problem idea.
- **Three focused skill files:**
  - `system-prompt.md` — strict JSON output format and safety rules.
  - `authoring-skill.md` — `.pbm` folder structure, `handler.yml`, and test conventions.
  - `pedagogy-and-cpp.md` — Jutge teaching style and clean C++ solution rules.
- **Easy to extend:** Adding Python/Haskell/Clojure rules later only means updating or adding Markdown files.

---

### 3. How do you decide what gets sent to the AI API on each request?

**TL;DR:** Every AI call sends the 3 skill files as the system prompt, plus only safe, relevant problem files as the user prompt.

- **System prompt (always the same):** Loads all 3 files in `pedit-cli/skills/`.
- **User prompt (changes per request):**
  - Mode (`create` or `edit`) and target `.pbm` folder name.
  - Teacher's instruction + optional `--preset` instruction (e.g., `add-edge-tests`).
  - Last **6 chat turns** (in `pedit chat` so it remembers context without blowing up tokens).
  - Safe text files from the problem folder (`.tex`, `solution.*`, `handler.yml`, `problem.<lang>.yml`, `sample-*.inp`).
- **What is NEVER sent:** `problem.yml` (author/private metadata) and `*.cor` / huge private test files.

---

### 4. Why use OpenRouter, and how do we switch to Jutge's own API later?

**TL;DR:** OpenRouter lets us test multiple models (GPT, DeepSeek, Gemini) right now, and swapping to Jutge's API later only changes one function.

- **Why OpenRouter now:** One SDK (`@openrouter/sdk`) gives access to DeepSeek, GPT-4o-mini, Gemini, etc., using a local key in `~/.pedit.env`.
- **Easy to swap later:**
  - Every AI call in `pedit-cli` goes through **one single function** (`callOpenRouter()` in `src/ai.ts`).
  - To route through Jutge's API later, we only replace that one function (or add a provider flag).
  - Everything else—skills, diff preview, safety guards, `jtk` retries—stays identical.

---

## Part B — Safety & Editing Workflow

### 5. How do you stop the AI from corrupting `.cor` outputs or leaking `problem.yml`?

**TL;DR:** Both read and write guards block `*.cor`, `problem.yml`, and folder escapes (`../`) in code—not just in the prompt.

- **AI cannot write `*.cor`:** Only `jtk make` is allowed to generate `.cor` expected outputs from the official solution.
- **AI cannot read or write `problem.yml`:** Keeps private problem/author metadata out of AI prompts and out of the web viewer.
- **No path traversal:** Blocks `../` or absolute paths so the AI can never touch files outside the target `.pbm` folder.
- **Enforced in 3 places:**
  - `pedit-cli` write guard (`assertSafeRelativePath()` in `src/pbm.ts`).
  - `pedit show` read guard (blocks `pedit show ... problem.yml`).
  - `pedit-viewer` server & static exporter (skips `problem.yml`).

### 6. How do `pedit chat` and `--dry-run` prevent unwanted edits?

**TL;DR:** AI edits are generated in memory first, shown as a colorized diff, and only written to disk if you approve.

- **Step 1 (In-memory proposal):** The AI returns proposed file changes in memory—nothing touches your disk yet.
- **Step 2 (Diff preview):** `pedit` compares the proposal against your current files and prints `+` / `-` line diffs.
- **Step 3 (User choice):**
  - With `--dry-run`: prints the diff and **exits** without writing anything.
  - With `pedit chat`: asks **`[y/N]`**. Only if you type `y` does it write files and run `jtk`.

---

### 7. What happens if `jtk make` or `jtk lint` fails after an AI edit?

**TL;DR:** `pedit` automatically feeds the exact `jtk` error back to the AI and retries up to 2 times.

- **Closed-loop verification:** After writing approved files, `pedit` runs:
  1. `generate.ts` (if present)
  2. `jtk make all` (compiles solutions + builds `.cor` tests)
  3. `jtk make pdf` (compiles LaTeX PDF)
  4. `jtk lint` (checks Jutge problem rules)
- **Automatic self-repair:** If any step fails, `pedit` sends the exact error output back to OpenRouter, asks for a fix, and re-runs the checks (up to **2 retries**).

---

## Part C — Web Viewer & Browser Choices

### 8. Why build `pedit-viewer` as a single HTML file + Bun instead of React/Next.js?

**TL;DR:** Matches the Nov 12 goal ("simple web interface, no heavy architecture") and needs zero build step or `npm install` for the UI.

- **Zero-build UI:** `pedit-viewer/public/index.html` is plain HTML/CSS/JS—no Webpack, Vite, or `node_modules` bloat.
- **Fast & portable:** Runs locally with `bun run src/viewer-server.ts` AND deploys as static files directly to GitHub Pages.
- **Clean 5-tab workspace:** **Statement**, **Samples**, **LaTeX**, **Solution**, and **Details** (plus Split View and Light/Dark themes).

---

### 9. How does one viewer work on both GitHub Pages and a local computer?

**TL;DR:** At startup, the page checks if a local Bun server is running; if not, it switches to static GitHub Pages mode.

- **On startup:** `index.html` tries `GET /api/problems`.
- **If it succeeds -> `Live Bun Server` mode:**
  - Reads live `.pbm` folders from your disk.
  - Shows the **`jtk` action buttons** (`Rebuild PDF`, `jtk make`, `jtk lint`, `jtk verify`) and **Live Sync**.
- **If it fails -> `Static Pages` mode (GitHub Pages):**
  - Loads pre-exported `./manifest.json` and PDFs.
  - Hides all server-only `jtk` buttons so nothing broken appears on GitHub Pages.
  - Still lets users drag-and-drop local `.pbm` folders in the browser (nothing is uploaded).

---

### 10. How does the viewer render a PDF on GitHub Pages when a folder has no `.pdf` file?

**TL;DR:** When a user drops a local `.pbm` folder without a PDF, the browser builds a PDF locally using KaTeX and `html2pdf.js`.

- **100% client-side (no server upload):** Your local folder never leaves your computer.
- **How it works:**
  - Reads `problem.<lang>.tex` and `sample-*.inp`/`.cor` from the dropped folder.
  - Uses **KaTeX** to render math (`$...$`) and **`html2pdf.js`** to generate an in-memory PDF `Blob` URL.
- **Why this matters:** Teachers can preview any `.pbm` folder on GitHub Pages even if they haven't run `jtk make pdf` yet.

---

### 11. What do you save in browser `localStorage` — the PDF or the problem files?

**TL;DR:** It saves compact problem text files (not the PDF binary and not large private tests), plus your Light/Dark theme.

- **Why NOT the PDF binary:** `localStorage` only holds ~5 MB of text, and PDF `blob:` URLs cannot survive a page refresh.
- **What IS saved (`pedit_saved_local_problems_v1`):**
  - Problem metadata (`id`, `title`, `languages`).
  - Safe small files (`.tex`, `.yml`, solutions, `sample-*.inp`/`.cor`).
  - **Skips** `private-*.inp`/`.cor` and any file over **100 KB**.
- **After a page refresh:** If a saved problem has `.tex` but no PDF, the browser quickly recompiles the PDF on demand.
- **Theme (`pedit_viewer_theme_v2`):** Separately saves `"light"` or `"dark"`.

---

### 12. How does Live Sync (auto-refresh) work between `pedit-cli` and `pedit-viewer`?

**TL;DR:** The local Bun server watches the problem folder for file changes and pushes an instant refresh signal to the browser.

- **File watcher:** `viewer-server.ts` watches the `.pbm` directory with `fs.watch` (300 ms debounce, ignoring `.git` and temp `jtk-*` folders).
- **Server-Sent Events (`GET /api/events`):** When you edit a problem with `pedit chat` or `pedit edit`, the server sends a `problem-changed` event to the open browser tab.
- **Auto-refresh:** The browser automatically re-fetches the problem and updates the PDF/tabs without you pressing reload.
