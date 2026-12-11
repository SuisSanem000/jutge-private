# Simin's Self-Review Checklist — `pedit-cli` & `pedit-viewer` (v1 + v2)

> Private self-check runbook before the meeting (kept only in `projects/02-pedit-cli-and-viewer/doc/`, **never** copied to `pedit-demo`).

## Table of Contents

- [1. Repo & Privacy Checks](#1-repo--privacy-checks)
- [2. `pedit-cli` Self-Checks (v1 + v2)](#2-pedit-cli-self-checks-v1--v2)
- [3. `pedit-viewer` Self-Checks (Local Server + Static Export)](#3-pedit-viewer-self-checks-local-server--static-export)
- [4. Live GitHub Pages & Actions Checks](#4-live-github-pages--actions-checks)

---

## 1. Repo & Privacy Checks

- [ ] `projects/02-pedit-cli-and-viewer/` has `README.md`, `pedit-cli/`, `pedit-viewer/`, `demo-problems/`, and `doc/` (no upstream `problem-editor` files).
- [ ] `SuisSanem000/pedit-demo` mirrors `README.md`, `pedit-cli/`, `pedit-viewer/`, and `demo-problems/` identically — **no `doc/` folder**.
- [ ] `jutge-org/problem-editor` has **not** been pushed yet.
- [ ] `resources/` is completely untouched.

---

## 2. `pedit-cli` Self-Checks (v1 + v2)

Run inside `projects/02-pedit-cli-and-viewer/pedit-cli/`:

- [ ] **Unit tests:** `bun test` -> `7 pass, 0 fail`.
- [ ] **Help & commands:** `bun run src/index.ts --help` -> lists all v1 + v2 commands (`list`, `status`, `show`, `build`, `pdf`, `lint`, `verify`, `clean`, `meta`, `handler`, `login`, `models`, `presets`, `create`, `edit`, `chat`).
- [ ] **v1 inspect & lint (no API key):**
  - `bun run src/index.ts list --dir ../demo-problems --json`
  - `bun run src/index.ts status ../demo-problems/sum-evens.pbm --json`
  - `bun run src/index.ts show ../demo-problems/sum-evens.pbm problem.en.tex`
  - `bun run src/index.ts lint ../demo-problems/sum-evens.pbm --json` -> exits `0`.
- [ ] **Security guard:** `bun run src/index.ts show ../demo-problems/sum-evens.pbm problem.yml` -> blocked (`Refusing unsafe or protected file: problem.yml`).
- [ ] **v2 deterministic helpers:**
  - `bun run src/index.ts presets --json` -> lists 6 presets.
  - `bun run src/index.ts verify ../demo-problems/sum-evens.pbm --json` -> passes.
- [ ] **AI commands (with `pedit login "<key>"`):**
  - `bun run src/index.ts edit ../demo-problems/sum-evens.pbm --preset add-edge-tests --dry-run` -> prints colorized diff without writing.
  - `bun run src/index.ts chat ../demo-problems/sum-evens.pbm` -> test `/status`, `/presets`, `/exit`.
  - `bun run src/index.ts create /tmp/test-sum.pbm "Read two integers a and b and print a+b." --json` -> creates, builds, lints; then `rm -rf /tmp/test-sum.pbm`.

---

## 3. `pedit-viewer` Self-Checks (Local Server + Static Export)

Run inside `projects/02-pedit-cli-and-viewer/pedit-viewer/`:

- [ ] **Local server:** `bun run src/viewer-server.ts --dir ../demo-problems --port 3456`
- [ ] Open `http://localhost:3456` and check:
  - `Live Bun Server` + `Live Sync` badges appear.
  - Clean 5-tab UI (**Statement**, **Samples**, **LaTeX**, **Solution**, **Details**) + `Dark`/`Light` toggle (`t`).
  - **Split View** (`s`) shows PDF on the left and active tab on the right.
  - **Rebuild PDF**, **`jtk make`**, **`jtk lint`**, and **`jtk verify`** buttons run and log output under **Details**.
  - **Live Sync:** Editing a file in `demo-problems/sum-evens.pbm` auto-refreshes the browser.
- [ ] **Static export check:** `bun run src/export-static.ts /tmp/pedit-site && rm -rf /tmp/pedit-site` -> exports cleanly with `privateTests` and `missingCor` in `manifest.json`.

---

## 4. Live GitHub Pages & Actions Checks

- [ ] Latest `Deploy GitHub Pages` workflow on `SuisSanem000/pedit-demo` is green.
- [ ] Open [https://suissanem000.github.io/pedit-demo/](https://suissanem000.github.io/pedit-demo/):
  - `Static Pages` badge appears; `sum-evens.pbm` renders.
  - **Download CLI** downloads `pedit-cli.tar.gz`.
  - Drag-and-drop a local `.pbm` folder (including one without `.pdf`) -> compiles PDF locally in-browser, places it on top, persists order on refresh, and resets with **Clear**.

