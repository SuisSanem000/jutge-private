# Professor Demo Checklist (v1 + v2)

> Private runbook in `projects/02-pedit-cli-and-viewer/doc/` (excluded from `pedit-demo`). The same checklist is also embedded under the v2 section in `README.md`.

## Table of Contents

- [1. Terminal Demo — `pedit-cli` (v1 + v2)](#1-terminal-demo--pedit-cli-v1--v2)
- [2. Local Viewer Demo — `pedit-viewer` + Live Sync](#2-local-viewer-demo--pedit-viewer--live-sync)
- [3. Online Demo — GitHub Pages & Actions](#3-online-demo--github-pages--actions)

---

## 1. Terminal Demo — `pedit-cli` (v1 + v2)

```bash
cd projects/02-pedit-cli-and-viewer/pedit-cli
bun test                                                              # 7 pass, 0 fail
bun run src/index.ts --help                                           # all v1 + v2 commands
bun run src/index.ts status ../demo-problems/sum-evens.pbm            # problem summary
bun run src/index.ts show ../demo-problems/sum-evens.pbm problem.yml  # proves problem.yml is blocked
bun run src/index.ts presets                                          # 6 teacher presets
bun run src/index.ts verify ../demo-problems/sum-evens.pbm --json     # jtk verify wrapper
```

Live AI + diff preview (with key saved via `pedit login`):

```bash
bun run src/index.ts edit ../demo-problems/sum-evens.pbm --preset add-edge-tests --dry-run
bun run src/index.ts chat ../demo-problems/sum-evens.pbm
```

---

## 2. Local Viewer Demo — `pedit-viewer` + Live Sync

```bash
cd ../pedit-viewer
bun run src/viewer-server.ts --dir ../demo-problems --port 3456
```

1. Open `http://localhost:3456` (`Live Bun Server` + `Live Sync` badges).
2. Click through the **5 tabs**: **Statement**, **Samples**, **LaTeX**, **Solution**, **Details**.
3. Toggle **Split View** (`s`) and **Dark/Light** (`t`).
4. Click **`jtk verify`** or **`jtk lint`** in the toolbar and show the output under **Details**.

---

## 3. Online Demo — GitHub Pages & Actions

1. Open [GitHub Actions](https://github.com/SuisSanem000/pedit-demo/actions) -> latest `Deploy GitHub Pages` run is green.
2. Open [Live Demo](https://suissanem000.github.io/pedit-demo/) -> `Static Pages` badge, `sum-evens.pbm` loads.
3. Click **Download CLI** -> downloads `pedit-cli.tar.gz`.
4. Drag and drop a local `.pbm` folder -> compiles PDF in-browser (no upload), appears at top, persists on refresh, resets with **Clear**.

