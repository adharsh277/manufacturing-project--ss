# P05 — Senior Review Correction Audit & Implementation Readiness

- **Project:** FDE Manufacturing — Manufacturing Operations & Fulfilment Platform
- **Phase:** P05 — Cutting, Bundles and Floor Custody (`V1-08`, `V1-11`, `V1-12`, `VA-06`)
- **Senior Review Decision:** **`TARGETED CORRECTIONS REQUIRED — P05 ACCEPTANCE PENDING`**
- **Audit Scope:** Read-only audit and minimal correction plan only (zero code, test, migration, tracker, or Git write changes).

---

## 1. Baseline Git Verification

| Property | Verified Value |
| --- | --- |
| **Branch** | `phase/P05-cutting-bundles-floor-custody` |
| **HEAD Commit SHA** | `a823b420d120375283cd6c70f2f81d0e942a6a63` (`feat(p05): implement cutting bundles and floor custody`) |
| **Upstream** | `origin/phase/P05-cutting-bundles-floor-custody` |
| **Working Tree Before Audit** | Clean (`0` modified, `0` untracked, `0` staged) |

---

## 2. Bundle Splitting & Lineage Audit

| Capability | Status | Exact Repository Evidence | Gap / Required Action |
| --- | :---: | --- | --- |
| **Database Schema & Constraints** | **IMPLEMENTED** | Migration 20 (`20261207182827_AddCuttingBundlesAndFloorCustodyFoundation.cs`): `bundles` (`BundleCustodyStatus.Split = 3`, `OriginalPieceQuantity`, `CurrentPieceQuantity`, `InTransitPieceQuantity`) and `bundle_lineage` (`ParentBundleId`, `ChildBundleId`, `LineageType = Split`, `QuantityTransferred`, `CK_bundle_lineage_Quantity_Positive`, `CK_bundle_lineage_DistinctBundles`, unique `(OrganizationId, ParentBundleId, ChildBundleId)`, RLS + `mfg_app_user` grants). | **Zero schema/migration changes needed.** |
| **Genealogy Readback & Piece-Conservation Exclusion** | **IMPLEMENTED** | `BundleService.GetBundleGenealogyAsync` (`BundleService.cs:567-583`) returns `LineageEdges`; `GetAllocatedPieceQuantitiesAsync` (`BundleService.cs:718-731`) already excludes `ChildBundleId`s from double-counting against `CutActual.PieceQuantity`. | Verified ready for split child bundles. |
| **Split Execution Service & API** | **MISSING** | Neither `IBundleService` nor `BundleEndpoints.cs` exposes `SplitBundleAsync` / `POST /api/v1/cutting/bundles/{id}/split`. | Implement `SplitBundleAsync` + `POST /api/v1/cutting/bundles/{id}/split` (`CookieAntiforgeryFilter`, `IIdempotencyService`, `cutting.manage`/`floor.handover`, `FOR UPDATE` on `bundles`). |
| **Split Invariants & Guards** | **MISSING** | No server-side split handler yet. | Enforce: `Status == AvailableAtWorkCentre` & `InTransitPieceQuantity == 0` (rejects `InTransitOffered`, `Split`, `CompletedWip` with `409`); `ChildQuantities.Count >= 2`; every `qty > 0`; exact conservation `Sum == CurrentPieceQuantity`; parent transitions to `Status = Split`, `CurrentPieceQuantity = 0`; children inherit `SiteId`, `WorkReleaseId`, `CutTicketId`, `CutActualId`, `ProductVariantId`, `SizeId`, `ShadeCode`, `CurrentWorkCentreId`, `CurrentLocationId`; allocate `BND-*` numbers & P01 `BarcodeRule` barcodes; insert `BundleLineage(Split)` + audit `BUNDLE_SPLIT`. |

---

## 3. VA-06 Acceptance Evidence Matrix

| VA-06 Item | Current Test & Source Evidence | Status | Gap / Required Action |
| --- | --- | :---: | --- |
| Wrong-shade material rejection | `P05CuttingAndMaterialLedgerTests.ShadeMismatch_*` & `P05IntegratedVA06AcceptanceTests` (`409 SHADE_MISMATCH` + `CUT_MATERIAL_ISSUE_BLOCKED` audit) | **Verified** | None. |
| `12m = 10.5m + 0.5m + 1.0m` reconciliation | `P05CuttingAndMaterialLedgerTests.VA06_*` & `P05IntegratedVA06AcceptanceTests` | **Verified** | None. |
| Held remnant `409` block & authorized disposition | `P05CuttingAndMaterialLedgerTests.VA06_*` (`409` `"Only Eligible stock can be reserved"`) + `Held → Eligible` & `Held → Scrap` | **Verified** | None. |
| Bundle generation, labels, reprint & genealogy | `P05BundleLabelsAndGenealogyTests` (`3` tests) & `P05IntegratedVA06AcceptanceTests` | **Verified** | None. |
| **Existing-bundle split lineage & conservation** | **Not yet tested (endpoint missing)** | **Missing** | Add PG17 split tests (happy path, exact conservation, double-split `409`, in-transit split `409`, idempotent replay, changed-payload `409`, concurrent `Barrier(2)` split, genealogy readback) + include in `P05IntegratedVA06AcceptanceTests`. |
| **Wrong-station rejection** | Code already enforces `FromWorkCentreId != bundle.CurrentWorkCentreId` (`CustodyHandoverService.cs:111-116`, `409 INVALID_SOURCE_WORK_CENTRE`) and `TargetOperationTask.EffectiveWorkCentreId != ToWorkCentreId` (`L126-135`, `409`), **but no explicit test asserts it**. | **Partially Verified (Code Present, Test Missing)** | Add explicit wrong-station negative tests in `P05CustodyHandoverAndDiscrepancyTests` & `P05IntegratedVA06AcceptanceTests` (wrong `FromWorkCentreId` → `409`, offering to planned WC after task rerouted to alternate WC → `409`). No new business rule invented. |
| Alternate-route approval | `P05FloorExecutionTests.AlternateRoute_*` & `P05IntegratedVA06AcceptanceTests` | **Verified** | None. |
| Offer `10` → confirm `9` + `1` discrepancy | `P05CustodyHandoverAndDiscrepancyTests.VA06_*` & `P05IntegratedVA06AcceptanceTests` | **Verified** | None. |
| Over-receipt prevention & all 3 resolutions | `P05CustodyHandoverAndDiscrepancyTests` (`LateReceiptConfirmed`, `ScopedCorrection`, `ApprovedLossWriteOff`, `409 HANDOVER_ALREADY_FINALIZED`) | **Verified** | None. |
| Confirmed-only eligibility & zero P07 FG stock | `P05CustodyHandoverAndDiscrepancyTests` + `P05IntegratedVA06AcceptanceTests` (`StockMovements` FG count == `0`) | **Verified** | None. |

---

## 4. Set 04 Execution Tracker Audit

- **Exact Workbook Path:** `D:\Set_04_Full_Apparel_Validation_and_Execution\Manufacturing_Full_V1_Execution_Tracker.xlsx`
- **Inspected Structure (Dependency-Free Python `zipfile` + `xml.etree.ElementTree`):**
  - `Phases` (`xl/worksheets/sheet1.xml`) — **Row 10 (`P05`)** currently reads: `Status = Not Started` (stale).
  - `Acceptance` (`xl/worksheets/sheet2.xml`) — **Row 13 (`VA-06`)** currently reads: `Status = Not Run` (stale).
  - `Issues and decisions` (`xl/worksheets/sheet3.xml`) — **Row 8 (`DEC-04`)** currently reads: `Status = Open` (keep `Open` with updated fail-closed technical-default notes; do NOT falsely mark customer policy approved).
- **Update & Validation Method:** Update `xl/sharedStrings.xml` and `sheet1.xml`/`sheet2.xml`/`sheet3.xml` in place via Python stdlib `zipfile` + `xml.etree.ElementTree` (preserving all styles, formulas, and XML relationships), then run a round-trip XML readback verification script. Zero `openpyxl` dependency required.

---

## 5. Public Documentation Location Audit

- **Verified `docs/` Structure:** `docs/P01`, `docs/P02`, `docs/P03`, `docs/P04`, `docs/P05`, `docs/uiux`. There is no separate `docs/public/` folder; **`docs/P05/`** is the authoritative public Git-tracked folder for GitHub/Codex review.
- **Publication Plan:** Keep all authoritative P05 records in `docs/P05/` without duplicating files. Reference `docs/P05/P05_07_INTEGRATED_VA06_VALIDATION_AND_FINAL_HANDOVER.md`, `docs/P05/P05_08_SENIOR_REVIEW_CORRECTION_AUDIT.md`, and the final closure summary via direct GitHub blob links pinned to the final committed SHA in the next GitHub Discussion comment.

---

## 6. Final Source-to-Validation Reconciliation

- **Finding:** `p05_prompt07_full_regression.trx` (`487/487`) and `node --test` (`33/33`) were executed against the **uncommitted working tree immediately prior to commit `a823b420d120375283cd6c70f2f81d0e942a6a63`**.
- **Required Closure Action:** After implementing the targeted corrections (bundle split + wrong-station tests + tracker update), re-run the **Release build**, **full PG17 backend regression suite** (`488+` tests), and **frontend regression suite** (`33` tests), record the exact final commit SHA, commands, TRX artifact, and fresh committed-archive Repomix SHA-256 in the closure report.

---

## 7. Minimal Ordered Implementation Plan for Subsequent Prompts

1. **Correction Step 1 (Backend Bundle Split + Wrong-Station Tests):**
   - Add `SplitBundleRequest`, `IBundleService.SplitBundleAsync`, and `POST /api/v1/cutting/bundles/{id}/split` in `BundleDtos.cs`, `BundleService.cs`, `BundleEndpoints.cs` (zero new migrations).
   - Add PG17 tests for bundle splitting (conservation, double-split/in-transit `409`, replay/conflict, concurrency, genealogy) and explicit wrong-station rejection in `P05BundleLabelsAndGenealogyTests.cs`, `P05CustodyHandoverAndDiscrepancyTests.cs`, and `P05IntegratedVA06AcceptanceTests.cs`.
2. **Correction Step 2 (Set 04 Tracker Update):**
   - Update `D:\Set_04_Full_Apparel_Validation_and_Execution\Manufacturing_Full_V1_Execution_Tracker.xlsx` (`Phases` Row 10, `Acceptance` Row 13, `Issues and decisions` Row 8 note) using stdlib Python XML tooling and verify round-trip readback.
3. **Correction Step 3 (Full Regression, Committed Repomix & Final Closure Handover):**
   - Run Release build (`0` warnings/errors), full PG17 regression (`488+` tests), and frontend regression (`33` tests).
   - After maintainer commits, regenerate clean committed-archive Repomix XML + manifest + SHA-256 and publish GitHub Discussion links to `docs/P05/`.

---

## 8. Objective Closure Criteria

- `POST /api/v1/cutting/bundles/{id}/split` implemented with `FOR UPDATE`, `IIdempotencyService`, exact piece conservation, `BundleLineage(Split)`, and PG17 tests passing.
- Wrong-station rejection (`409`) explicitly proven in PG17 tests.
- `Manufacturing_Full_V1_Execution_Tracker.xlsx` updated and round-trip verified.
- Full PG17 (`0` failed/skipped) + frontend (`33/33`) + Release build (`0` warnings/errors) reconciled to the exact final commit SHA and fresh committed Repomix SHA-256.


---

## Correction Progress Log

### Prompt 02 — Bundle Splitting & Lineage (COMPLETED — Uncommitted)
- **Implemented:** `IBundleService.SplitBundleAsync`, `SplitBundleRequest` / `SplitBundleResultDto`, and `POST /api/v1/cutting/bundles/{id}/split` reusing Migration 20 schema (`bundles`, `bundle_lineage`, `BundleCustodyStatus.Split`, `BundleLineageType.Split`, `GetAllocatedPieceQuantitiesAsync` double-count exclusion, `GetBundleGenealogyAsync` readback). Zero migrations added.
- **Verified:** Release build (`0 Warning(s), 0 Error(s)`); focused PG17 regression suite (`P05BundleLabelsAndGenealogyTests | P05FloorExecutionTests | P05CustodyHandoverAndDiscrepancyTests`, `p05_bundle_split_verified.trx`) = `10 Passed, 0 Failed, 0 Skipped` (36 s), including `SplitBundle_ConservesQuantities_CreatesLineage_ExcludesDoubleCount_BlocksInvalidAndRepeatedSplits_AndSupportsReplay` and `ConcurrentBundleSplit_Barrier2_YieldsSingleWinnerWithZeroDuplicateChildren`.
- **Remaining Closure Activities:** Activity 2 (wrong-station handover/execution negative tests), Activity 3 (Set 04 tracker update), Activity 4 (final full-suite verification + source/Repomix reconciliation).


### Prompt 03 — VA-06 Acceptance Corrections (COMPLETED — Uncommitted)
- **Implemented:**
  - `P05CustodyHandoverAndDiscrepancyTests.OfferHandover_RejectsWrongSourceAndWrongDestinationStation_WithZeroPartialWrites_AndAllowsValidAndAlternateRoutes` (`tests/Manufacturing.Tests/Floor/P05CustodyHandoverAndDiscrepancyTests.cs`).
  - Extended `P05IntegratedVA06AcceptanceTests.VA06_FullIntegratedWorkflow_MaterialReconciliation_HeldRemnant_BundleLabels_AlternateRoute_Custody9Of10_AndDiscrepancyResolution` (`tests/Manufacturing.Tests/Cutting/P05IntegratedVa06AcceptanceTests.cs`) with existing-bundle split (`10 -> [6, 4]`), lineage/genealogy, conservation, zero double-counting, zero P03 stock movements, split-parent offer rejection, and wrong-source/wrong-destination station rejection.
- **Verified:** Release build (`0 Warning(s), 0 Error(s)`); focused PG17 regression suite (`p05_va06_corrections_verified.trx`) = **`12 Passed, 0 Failed, 0 Skipped`** (`44 s`).
- **Remaining Closure Activities:** Activity 3 (Set 04 requirement tracker update), Activity 4 (final full-suite verification + source/Repomix SHA reconciliation).


### Prompt 04 — Set 04 Execution Tracker Update (COMPLETED — Uncommitted)
- **Updated:** `D:\Set_04_Full_Apparel_Validation_and_Execution\Manufacturing_Full_V1_Execution_Tracker.xlsx` (`Phases` Row 10 `P05`, `Acceptance` Row 13 `VA-06`, `Issues and decisions` Row 8 `DEC-04` kept `Open`).
- **Evidence:** `docs/P05/P05_09_SET04_EXECUTION_TRACKER_UPDATE.md` (`ZIP_ENTRIES_PRESERVED: 10`, `ZIP_CRC_OK: True`, exact 3 target rows reopened and verified).
- **Remaining Closure Activity:** Activity 4 (final full-suite PG17 + frontend regression, commit, and committed source/Repomix SHA reconciliation).


### Prompt 05 — Final Regression, Source Reconciliation & Closure Evidence (COMPLETED — Uncommitted)
- **Verified:** Release build (`0` warnings, `0` errors), full PG17 backend regression (`490/490` passed, `0` failed, `0` skipped, `12 m 1 s`, `p05_final_full_regression_verified.trx`), full frontend regression (`33/33` passed, `0` failed), EF Core pending-model check (`No changes`), live PG17 RLS (`80` forced tables, `0` unforced).
- **Closure Report:** `docs/P05/P05_10_FINAL_CORRECTION_CLOSURE_AND_VALIDATION.md`.
- **Verdict:** Ready for authorized correction commit (`STAGED=0`); committed-source Repomix snapshot + SHA-256 and formal P05 acceptance remain pending post-commit.
