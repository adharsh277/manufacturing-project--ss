# P03 — NON-BLOCKING LIMITATIONS REGISTER

**Project:** FDE Manufacturing Operations & Fulfilment Platform
**Phase:** P03 — Purchasing, Stock & Fabric Rolls
**Branch:** `phase/P03-purchasing-stock-fabric-rolls`
**Senior Closure Decision:** **`P03 — APPROVED FOR CLOSURE WITH RECORDED NON-BLOCKING LIMITATIONS`**
**Date (UTC):** `2026-12-04`
**Documentation Structure Note:** No separate `gap-analysis` subfolder exists under `docs/P03/`; this register is maintained directly in `docs/P03/` alongside the P03 audit and handover records.

> **Senior Governance Ruling:** The senior maintainer explicitly approved P03 for closure with these recorded non-blocking limitations and confirmed that **none of the items below require further implementation or architecture changes prior to closing P03 and proceeding to P04**.

---

## 1. Evidence Classification Boundary

To preserve strict audit honesty, every limitation below respects the following distinction:

| Classification | Meaning |
|---|---|
| **Available & Verified (Direct Screenshot)** | Operational view visibly rendered and demonstrated in supplied browser screenshots (`9/14` P03 views under Jobin Apparel Ltd Administrator). |
| **Developer-Reported Verified (No Screenshot)** | Developer confirms operational view/workflow works in browser; no screenshot is present in the supplied evidence set. |
| **Not Transaction-Tested / Not Functionally Tested** | View/API is available and functioning, but a separate business transaction or approval action was not initiated during manual walkthrough. **Not a failure or defect.** |
| **API / RBAC Verified (`AUD-FIN-01` / `AUD-FIN-02R`)** | Live `http://localhost:5080` HTTP `200`/`401`/`403`/`404` and site-scope verification passed against `mfg-postgres`. |
| **Automated PG17 Verified (`440/440`)** | End-to-end PostgreSQL 17 integration tests passed on commit `3a35bfb`. |

---

## 2. Recorded Non-Blocking Limitations

| ID | Category | Severity | Description & Exact Boundary | Existing Compensating Evidence | Implementation Action Required Now? |
|---|---|:-:|---|---|:-:|
| **P03-NBL-01** | Remaining Browser Transaction & Operational-View Evidence Limitations | **Non-Blocking (Evidence)** | Nine of 14 P03 views (`Suppliers & Terms`, `Purchase Requests`, `Purchase Orders`, `Goods Receipts`, `Incoming QC`, `Stock Overview`, `Stock Ledger`, `Fabric Rolls`, `Adjustments`) and the connected procurement-to-stock workflow (`PR-20261203-0002` → `PO-20261203-0002` → `GR-20261203-0001` → `100 M` received & accepted → Incoming QC empty queue → `3` immutable movements = `100 M` Eligible) have direct browser screenshot evidence. Five P03 views lack direct browser transaction screenshots: **`Supplier Returns`** (`NOT TRANSACTION-TESTED` — available, no return transaction initiated), **`Transfers`** & **`Reservations`** (`DEVELOPER-REPORTED VERIFIED` — no screenshot supplied), **`Cycle Counts`** (API/PG17 verified only — no browser transaction proof), and **`Approval Queue`** (`NOT FUNCTIONALLY TESTED` — UI/API availability supported, approval action not executed). None of these represent broken screens or failed features. | Live `200 OK` API probes across all 18 endpoints (`AUD-FIN-01`/`02R`) + `440/440` PG17 integration tests (`ReplacementReceivingTests`, `StockLedgerAndTransferTests`, `StockReservationTests`, `StockCountAndAdjustmentTests`, `VA-04a`, `VA-04b`). | **No** *(Accepted for P03 closure)* |
| **P03-NBL-02** | Non-Admin Persona Browser Walkthrough Coverage | **Non-Blocking (Evidence)** | Supplied browser screenshots reflect only the **Jobin Apparel Ltd Administrator** account (`admin@jobin-apparel.com`). Direct browser login/sidebar/UI screenshots were not captured for the 5 non-admin operational personas (`buyer`, `approver`, `receiver`, `inspector`, `stores`). | All 6 `JOBIN` personas + `SYNTHETIC` `buyer` passed live authentication, RBAC, `JOBIN-FAC-01` vs `JOBIN-WH-01` site-scope (`200`/`403`), and cross-tenant (`404`) verification in `AUD-FIN-02R` (`P03_AUD_FIN_02R_PERSONA_SEEDING_REMEDIATION_REPORT.md`) + `P03IntegratedAcceptanceAndSecurityTests` (6-persona cookie-CSRF E2E on PG17). | **No** *(Accepted for P03 closure)* |
| **P03-NBL-03** | Receiving Quantity Input Precision Hint (`P03-P03R-03`) | **Low / UX (Non-Blocking)** | In `src/Manufacturing.Web/wwwroot/js/p03-receiving-qc.js`, HTML input spinner attributes (`step="0.01"` and `.toFixed(4)` on `receivableBase / factor` for repeating-decimal UoM ratios) can be slightly coarser than 4-decimal backend `numeric(18,4)` precision. Form `novalidate` allows typing exact 4-decimal quantities, and both `P03Core.validateReceiptQuantity` (integer-scaled `* 10000`) and backend `PostGoodsReceiptAsync` strictly enforce the 0% over-receipt cap (`409 Conflict` on `+0.0001`). | Verified non-bypassable in `tests/frontend/p03-ui.test.mjs` (`18/18`) and `ReplacementReceivingTests` (`6/6`). | **No** *(Optional future UX polish)* |
| **P03-NBL-04** | Migration-Role Privilege Dependency (`P03-P03R-04`) | **Informational / Deployment** | Migration 18 (`20261203050228_AddReplacementAuthorizedQuantityToPurchaseOrderLines`) executes a cross-tenant historical backfill on `purchase_order_lines` / `supplier_returns`, which requires the dedicated migration role (`mfg_migrator`) to hold `BYPASSRLS` (matching existing platform deployment architecture from Migrations 1–17). Runtime `mfg_app_user` strictly retains `NOBYPASSRLS`. | Verified in `PostgreSqlTestDatabaseFixture.cs`, `Migration18_UpgradesFromMigration17_BackfillsHistoricalReturns_EnforcesConstraints_AndRollsBackCleanly`, and live `mfg-postgres` (`/health/ready` `database_role_posture: Healthy`). | **No** *(Documented deployment precondition)* |
| **P03-NBL-05** | Additional Non-Blocking UI/UX, Testing & Operational Notes | **Low / Informational** | 1. **No Headless Browser Runner:** No Playwright/Cypress framework is installed in the repository; UI contracts are covered by `node --check` (`6/6`), `node --test` (`18/18`), and PG17 `CustomWebApplicationFactory` tests.<br>2. **Optional Hardening (`P03-P03R-05`):** Multi-line single-GR replacement against the same PO line and `ReopenPoForReplacement` on a previously short-closed PO line are guarded in source code (`ReceivingAndInspectionService.cs`, `SupplierReturns.cs`) and remain optional candidates for future extra test cases.<br>3. **Downstream Lifecycle Boundary:** `StockReservationStatus.Consumed` transition is intentionally deferred to production/dispatch phases (`P05`/`P08`), not P03.<br>4. **Local Artifact Hygiene:** `tests/Manufacturing.Tests/TestResults/*.trx` and `artifacts/repomix/*` remain local-only (excluded from Git commits). | Documented in `P03_PROMPT_05_INTEGRATED_VERIFICATION_REPORT.md`, `P03_PROMPT_06_IMPLEMENTATION_REPORT.md`, and `P03_EXECUTION_TRACKER.md`. | **No** *(Deferred / optional)* |
