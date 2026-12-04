# Phase 03 (Final Phase) — Next Week To-Do List

> Deferred and final-polish features intentionally trimmed from the **2026-12-04 MVP demo** so both `pedit` CLI and Problem PDF Viewer launch cleanly as a complete, production-ready toolset in **Phase 03 (Next Week — Final Phase)**.

## Table of Contents

- [CLI (Phase 03)](#cli-phase-03)
- [PDF Viewer (Phase 03)](#pdf-viewer-phase-03)
- [Final Delivery (Phase 03)](#final-delivery-phase-03)

---

## CLI (Phase 03)

- [ ] **Interactive `pedit chat`:** Multi-turn conversation history with diff preview and confirmation before writing files.
- [ ] **Teacher Edit Presets (`pedit presets` & `--preset`):** One-command presets for `translate-ca`, `translate-es`, `translate-en`, `add-edge-tests`, `add-python`, `add-haskell`, `add-clojure`, `fix-lint`, and `convert-no-main`.
- [ ] **Deterministic Helper Commands:** Re-enable and expand `pedit meta`, `pedit handler`, `pedit verify`, `pedit clean`, and `--include-private` filtering.
- [ ] **Jutge API Proxy Routing:** Add configuration/provider switch so AI calls can route cleanly through Jutge's API in addition to OpenRouter SDK.
- [ ] **Multi-Language & `no_main` Support:** Add function-problem (`no_main`) and multi-language templates plus automated E2E tests covering C++, Python, Haskell, and Clojure.

---

## PDF Viewer (Phase 03)

- [ ] **Full Problem Inspector Tabs:** Re-add and polish **Samples** (side-by-side `.inp`/`.cor`), **Handler & Meta**, and **Logs** tabs.
- [ ] **Live Server Actions Toolbar:** Re-add **Rebuild PDF**, **`jtk make`**, **`jtk lint`**, and **`jtk verify`** action buttons with streaming command output.
- [ ] **Higher-Fidelity Offline LaTeX-to-PDF:** Improve client-side PDF compilation (tables, figures, and custom Jutge LaTeX macros).
- [ ] **Live File Watcher:** Auto-reload open problems in `pedit viewer` whenever CLI edits files on disk.
- [ ] **Exam PDF Preview/Export:** Support multi-problem exam PDF bundles cleanly when present.

---

## Final Delivery (Phase 03)

- [ ] **Final Upstream Push (`jutge-org/problem-editor`):** After supervisor sign-off on Phase 03, push the complete self-authored `pedit/` + demo problems in one clean commit without `.github/workflows/pages.yml` and without publishing any upstream/private `problem-editor` materials to public repos.
