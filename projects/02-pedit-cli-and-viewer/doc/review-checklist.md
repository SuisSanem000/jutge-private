# Simin's Review Checklist — What Was Implemented (2026-12-04)

> Private checklist for reviewing the MVP before tonight's meeting (kept only in `projects/02-pedit-cli-and-viewer/doc/`, **never** copied to `pedit-demo`).

## Table of Contents

- [1. Repository Structure & Privacy Checks](#1-repository-structure--privacy-checks)
- [2. `pedit` CLI Checks (Local Terminal)](#2-pedit-cli-checks-local-terminal)
- [3. Problem PDF Viewer Checks (Local + GitHub Pages)](#3-problem-pdf-viewer-checks-local--github-pages)
- [4. Documentation & Next-Phase Checks](#4-documentation--next-phase-checks)

---

## 1. Repository Structure & Privacy Checks

- [ ] Confirm `projects/02-pedit-cli-and-viewer/` contains only `README.md`, `pedit/`, `demo-problems/`, and `doc/review-checklist.md` (no `problem-editor/` upstream files).
- [ ] Confirm `SuisSanem000/pedit-demo` mirrors `README.md`, `pedit/`, and `demo-problems/` identically (without `doc/`).
- [ ] Confirm `jutge-org/problem-editor` was **not** pushed yet.

## 2. `pedit` CLI Checks (Local Terminal)

Run inside `projects/02-pedit-cli-and-viewer/pedit/`:

- [ ] `bun test` -> verify all 3 tests pass (`0 fail`).
- [ ] `bun run src/index.ts --help` -> verify only the 10 MVP commands are listed (`list`, `status`, `show`, `build`, `pdf`, `lint`, `models`, `create`, `edit`, `viewer`).
- [ ] `bun run src/index.ts list --dir ../demo-problems --json` -> discovers `sum-evens.pbm`.
- [ ] `bun run src/index.ts status ../demo-problems/sum-evens.pbm --json` -> shows languages, PDFs, solution, and 3 samples.
- [ ] `bun run src/index.ts show ../demo-problems/sum-evens.pbm problem.en.tex` -> prints LaTeX statement.
- [ ] `bun run src/index.ts show ../demo-problems/sum-evens.pbm problem.yml` -> must fail with `Refusing unsafe or protected file: problem.yml`.
- [ ] `bun run src/index.ts lint ../demo-problems/sum-evens.pbm --json` -> exits `0` with no lint issues.

## 3. Problem PDF Viewer Checks (Local + GitHub Pages)

- [ ] **Local server:** Run `bun run src/index.ts viewer --dir ../demo-problems --port 3456` and open `http://localhost:3456`:
  - Confirm `Live Bun Server` badge, `sum-evens.pbm` in sidebar, and PDF rendering in **PDF Statement** tab.
  - Confirm **LaTeX** and **Solution** tabs work cleanly (no extra unpolished tabs).
- [ ] **Live GitHub Pages:** Open [https://suissanem000.github.io/pedit-demo/](https://suissanem000.github.io/pedit-demo/):
  - Confirm `Static Pages` badge and `sum-evens.pbm` loads.
  - Test **Drag & drop** (or **Open `.pbm` from PC**) with a local `.pbm` folder (including an unbuilt `.pbm` without a `.pdf` to verify browser-side PDF compilation).
  - Refresh the page and confirm opened local problems persist via `localStorage`, and **Clear** removes them.
  - Confirm **Download CLI (pedit.tar.gz)** downloads cleanly.

## 4. Documentation & Next-Phase Checks

- [ ] Review [projects/02-pedit-cli-and-viewer/README.md](../README.md) for tonight's meeting:
  - `jtk` vs. `pedit` comparison table.
  - Separate feature lists for CLI and PDF Viewer.
  - Dec 13, 2026 completion roadmap for the next meeting.
