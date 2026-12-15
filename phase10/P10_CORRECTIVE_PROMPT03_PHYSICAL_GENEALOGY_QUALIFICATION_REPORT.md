# P10 Corrective Prompt 03 — Physical Genealogy Qualification Report

- **Branch:** `phase/P10-operational-reporting-and-costing`
- **Last Committed Baseline (`HEAD`):** `f0976360da5cdb8410e702079afeefdf66fb415c`
- **Working Tree:** Preserved all accepted uncommitted Prompt 01 & Prompt 02 changes intact (`0` migrations added).
- **Final Disposition:** **`PASS WITH BOUNDED CORRECTION`**

---

## 1. Bounded Physical Attribution Corrections (`OperationalGenealogyService.cs`)

1. **Multiple `FinishedGoodsReceipt`s Matching the Same Lot Reference:**
   - **Before:** Looped over all matching `FinishedGoodsReceipt`s and emitted all of them as confirmed physical provenance with `LineageCompleteness = "Complete"`.
   - **After:** When `matchingReceipts.Count > 1`, fails closed with explicit ambiguity disclosure in `MissingLinkNotes` (`"Ambiguous physical provenance: {count} FinishedGoodsReceipt records match lot '{effectiveLot}' for ShipmentLine '{sl.Id}'; exact receipt attribution cannot be uniquely established."`), emits neither ambiguous receipt as exact provenance, and never marks `Complete`.
2. **Shipment Quantity Exceeding Uniquely Attributable Receipt Quantity:**
   - **After:** When `matchingReceipts.Count == 1` and `sl.DispatchedQuantity > fgr.ReceivedQuantity`, explicitly discloses the overflow in `MissingLinkNotes` (`"ShipmentLine '{sl.Id}' dispatched quantity ({dispatched}) exceeds uniquely attributable FinishedGoodsReceipt '{receiptNumber}' quantity ({received})."`) so `LineageCompleteness` degrades to `"Partial"`.
3. **Multiple Cutting Batches (`CutTicket`s) Within One `WorkRelease`:**
   - **Before:** `AppendWorkReleasesUpstreamAsync` pulled all `CutTicket`s belonging to the `WorkRelease`.
   - **After:** Resolves `fgr.BundleId -> Bundle.CutTicketId` (site-scoped) and restricts `AppendWorkReleasesUpstreamAsync` to `exactCutTicketIds`, so reverse shipment genealogy traces **only** the cutting batch and `MaterialLotRoll`(s) that produced the shipped `FinishedGoodsReceipt` bundle, excluding unrelated cutting batches on the same `WorkRelease`.

---

## 2. Persisted PostgreSQL 17 Verification Scenarios

| Scenario | Test Method | Persisted PG17 Result |
|---|---|---|
| Multiple `FinishedGoodsReceipt`s matching same lot | `Prompt03_PhysicalGenealogyQualification_AmbiguousReceipts_MultiCutTicket_AndQuantityOverflow` | **PASS** — `LineageCompleteness != "Complete"`, `MissingLinkNotes` contains `"Ambiguous physical provenance"`, neither ambiguous receipt claimed as exact provenance |
| Multiple `CutTicket`s / `MaterialLotRoll`s within one `WorkRelease` | `Prompt03_PhysicalGenealogyQualification_AmbiguousReceipts_MultiCutTicket_AndQuantityOverflow` | **PASS** — `Complete`, includes `cb1.CutTicket` & `cb1.Roll`, strictly excludes `cb2.CutTicket` & `cb2.Roll` |
| Dispatched qty (`12`) > receipt qty (`10`) | `Prompt03_PhysicalGenealogyQualification_AmbiguousReceipts_MultiCutTicket_AndQuantityOverflow` | **PASS** — `Partial`, `MissingLinkNotes` discloses quantity overflow |
| Missing `PickListLineId` / missing `LotNumber` | `WP03_ExactPhysicalReverseShipmentGenealogy_ExcludesNonShippedBatch_AndDisclosesIncompletePhysicalLinks` | **PASS** — `Unavailable`, zero fabricated `WorkRelease` nodes |
| Two production batches on one `OrderLine` (partial shipment) | `WP03_ExactPhysicalReverseShipmentGenealogy_ExcludesNonShippedBatch_AndDisclosesIncompletePhysicalLinks` | **PASS** — Batch 1 traced, Batch 2 strictly excluded; forward genealogy regression passes |
| Site/tenant authorization on intermediate nodes | `Prompt01_ReverseShipmentGenealogy_EnforcesSiteScopeOnPickListAndFinishedGoodsWorkRelease` & `WP04_IntermediateNodeAuthorization_...` | **PASS** — zero restricted Site-2 nodes/edges/IDs leaked |

---

## 3. Explicitly Tested vs. Domain-Constrained vs. Remaining Limitations

- **Explicitly PG17-Tested:** Ambiguous multi-receipt lot matching, multi-`CutTicket` isolation within one `WorkRelease` via `Bundle.CutTicketId`, dispatched-quantity overflow disclosure, missing allocation/lot disclosure, two-batch `OrderLine` partial shipment exclusion, forward genealogy regression, and Prompt 01/WP04 site/tenant isolation.
- **Enforced by Existing Domain Constraints:** `FinishedGoodsReceipt.BundleId` FK to `Bundle` and `Bundle.CutTicketId` FK to `CutTicket` guarantee referential integrity when tracing receipt → bundle → cutting batch.
- **Remaining Unsupported Scenarios / Limitations:**
  - When a single `CutTicket` consumes multiple `MaterialLotRoll`s (e.g. multi-lay fabric spreading), all `CutMaterialIssue`s on that `CutTicket` remain associated with the cutting batch because P05 does not track piece-to-roll sub-attribution within a single cut ticket.
  - When `matchingReceipts.Count > 1` on the same lot without a distinct `FinishedGoodsReceiptId` FK on `ShipmentLine`, exact physical disambiguation cannot be established without a future schema decision (out of scope for Prompt 03).

---

## 4. Test, Build, Diff & Migration Evidence

- **Focused P10 PG17 Suite:**
  - Command: `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --filter "FullyQualifiedName~Manufacturing.Tests.Reporting" --logger "trx;LogFileName=p10_corrective_prompt03_genealogy_pg17.trx"`
  - Result: **16 / 16 passed** (`0 failed, 0 skipped`, Duration: `1 m 5 s`)
  - TRX: `tests/Manufacturing.Tests/TestResults/p10_corrective_prompt03_genealogy_pg17.trx`
- **Release Build:** `0 Warning(s), 0 Error(s)` (`1m 36.83s`).
- **`git diff --check`:** Clean (`0` issues).
- **EF Core Migrations:** `30` applied (`0` new migrations, `0` pending model changes).
- **Changed Files in Prompt 03:** `src/Manufacturing.Web/Services/Reporting/OperationalGenealogyService.cs`, `tests/Manufacturing.Tests/Reporting/P10OperationalGenealogyTests.cs`.
- **Preserved Governance:** All `5` P10 business decisions (`P10-DEC-01`–`P10-DEC-05`) and all `19` inherited gaps (`docs/GAP_REGISTER.csv`) remain `OPEN`. Live browser walkthrough remains `NOT VERIFIED`. P10 merge, P11 progression, and production authorization remain `NOT AUTHORIZED`.
