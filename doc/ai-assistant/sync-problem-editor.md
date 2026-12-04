# Sync to `pedit-demo` & `jutge-org/problem-editor`

## Table of Contents

- [Reusable Prompt](#reusable-prompt)
- [Execution Checklist](#execution-checklist)

---

## Reusable Prompt

```text
Take `README.md`, `pedit-cli/`, `pedit-viewer/`, and `demo-problems/` from `projects/02-pedit-cli-and-viewer/` and sync both:
1. `https://github.com/SuisSanem000/pedit-demo` (public GitHub Pages mirror: identical `README.md`, `pedit-cli/`, `pedit-viewer/`, `demo-problems/`, plus `.github/workflows/pages.yml` — **never** `doc/` and **never** private professor/exam materials).
2. `https://github.com/jutge-org/problem-editor` (`main` branch, single clean commit only when Simin explicitly asks, updating `README.md` without `.github/workflows/pages.yml`).
```

---

## Execution Checklist

1. Read from `projects/02-pedit-cli-and-viewer/` (`README.md`, `pedit-cli/`, `pedit-viewer/`, `demo-problems/`). Never copy `projects/02-pedit-cli-and-viewer/doc/` into `pedit-demo`.
2. **Public mirror (`SuisSanem000/pedit-demo`):** Sync identical `README.md`, `pedit-cli/`, `pedit-viewer/`, `demo-problems/`, and `.github/workflows/pages.yml` (excluding `doc/`, `node_modules/`, `.env*`, `dist-pages/`, `**/problem.yml`, and any upstream `problem-editor` files), commit with `YYYY-MM-DD: ...`, and push `main`.
3. **Upstream (`jutge-org/problem-editor`):** Only push when Simin explicitly asks — sync `pedit/` + `generated-demo/` in one clean commit, update `README.md` for local execution, and **omit `.github/workflows/pages.yml`**.
4. Verify no secrets, local paths, or upstream `problem-editor` files leaked to public repos (`jutge-private` or `pedit-demo`), log to `doc/ai-log/YYYY-MM-DD/NN.md`, and push `jutge-private`.
