# P08 Final Committed-Source Repomix Snapshot Manifest

## Authoritative Committed-Source Snapshot
- **Snapshot Path:** `docs/P08/P08_FINAL_COMMITTED_46d8f31_SNAPSHOT.json`
- **Revision Type:** `COMMITTED_SOURCE_VIA_GIT_ARCHIVE` (clean committed source only; zero untracked or working-tree files included)
- **Branch:** `phase/P08-physical-dispatch-shopify-tracking`
- **Exact Source Commit SHA:** `46d8f312eed641d62182675f95089d19aa2a16d5`
- **Repomix Version:** `1.19.0`
- **Generated At (UTC):** `2026-12-12T10:43:59.9973565Z`
- **File Count:** `705`
- **Token Count:** `4,409,540`
- **Byte Size:** `18390012`
- **JSON Validation:** `VALID`
- **Security Check:** `No suspicious files detected`
- **SHA-256:** `50E9280E227DE5EE3E893BD49231685A2DBBEB236673EB2BE5BA9186F2E849E9`
- **Exclusions:** `.git, bin/**, obj/**, node_modules/**, TestResults/**, **/*.trx, docs/**/*SNAPSHOT*.json*, *.env, .env*`

---

## Historical Pre-Commit Working-Tree Snapshot (Preserved, Superseded)
- **Snapshot Path:** `docs/P08/P08_FINAL_WORKING_TREE_63e229e_SNAPSHOT.json`
- **Parent HEAD:** `63e229e9f657e4258db1fa4d2ab87316fca959cb` (uncommitted working tree, NOT a committed revision)
- **SHA-256:** `ECA1F154B8B3C0E639936481C75289CDA3465481E6E0C0E207DF840FDCCC52C7`

---

## Authoritative Final Corrective Baseline (C02–C07 Handover)

- **Branch:** `phase/P08-physical-dispatch-shopify-tracking`
- **Final Implementation Commit SHA:** `e71f8df33a6195357f8f589145f2d3a3710dd6c7` (`feat(p08): complete fulfilment corrections and integrated acceptance`)
- **Parent Commit SHA:** `991f6033951a51142fc3703d9ae8e014cb6ffbff` (`docs(p08): add committed-source baseline evidence`)
- **Remote Push Verification:** `origin/phase/P08-physical-dispatch-shopify-tracking` = `e71f8df33a6195357f8f589145f2d3a3710dd6c7`
- **Authoritative Repomix Snapshot:** `docs/P08/P08_FINAL_COMMITTED_e71f8df_SNAPSHOT.json`
- **Repomix Source Commit SHA:** `e71f8df33a6195357f8f589145f2d3a3710dd6c7` (exported via `git archive --format=zip`)
- **Repomix Version:** `v1.19.0`
- **Files Packed:** `718`
- **Snapshot Size:** `18,608,365` bytes
- **SHA-256 Checksum:** `9C5F2896D85FA1F86032590083B80EBD2CFEEBC288A59E6D19F77537325DD4DC`
- **JSON Validation:** `TRUE` (`ConvertFrom-Json` succeeded; security check: 0 suspicious files)
- **Generated Timestamp (UTC):** `2026-12-12T17:33:37Z`
- **Test Evidence References:**
  - P08/P07 Integrated PostgreSQL 17 Suite: **22 / 22 passed** (`tests/Manufacturing.Tests/TestResults/p08_c07_final_integrated_pg17.trx`)
  - P03–P08 Frontend Regression Suite: **65 / 65 passed** (`tests/frontend/p03-ui.test.mjs` – `p08-ui.test.mjs`)
  - VA-09 Persisted Readback JSON: `tests/Manufacturing.Tests/TestResults/p08_c04a_va09_persisted_readback.json`
  - Reports: `docs/P08/P08_CORRECTIVE_PROMPT_01` through `07`
- **Remaining Limitations & Business Acceptance:**
  - Business-owner acceptance (DEC-06, Jobin-specific decisions) and branch merge remain **pending**.
  - Live Shopify Admin API and live carrier provider qualification remain **deployment prerequisites** (no live provider qualification claimed).
  - Historical snapshots (`P08_FINAL_COMMITTED_46d8f31_SNAPSHOT.json`, `P08_FINAL_WORKING_TREE_63e229e_SNAPSHOT.json`) are preserved untouched.
