# P10 Corrective Prompt 04 — Final Evidence Reconciliation Report

- **Branch:** `phase/P10-operational-reporting-and-costing`
- **Last Committed Baseline (`HEAD`):** `f0976360da5cdb8410e702079afeefdf66fb415c` (`docs(p10): add committed source evidence snapshot`, directly on top of `cafa36e20d0e154d0b8d6c20f7fb30eb90fdd280`)
- **Working Tree:** Preserved uncommitted with all accepted Prompt 01, 02, 03, and 04 deliverables (`0` staging, commits, resets, pushes, or merges).
- **Final Disposition:** **`PASS`** (final integrated technical evidence reconciled; no additional correction required).

---

## 1. Final Integrated Verification Evidence

| Verification | Exact Command | Result | Artifact / Evidence |
|---|---|---|---|
| **Final Integrated P01–P10 Backend Regression (PG17 `postgres:17-alpine`)** | `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --logger "trx;LogFileName=p10_corrective_prompt04_integrated_regression_pg17.trx"` | **591 / 591 PASSED** (`0 failed, 0 skipped`, `26m 1s`) | `tests/Manufacturing.Tests/TestResults/p10_corrective_prompt04_integrated_regression_pg17.trx` |
| **Frontend P03–P10 Regression** | `node --test tests/frontend/p03-ui.test.mjs ... tests/frontend/p10-ui.test.mjs` | **82 / 82 PASSED** (`0 failed, 0 skipped`, `3.84s`) | Node test runner stdout |
| **Release Build** | `dotnet build -c Release --no-restore --disable-build-servers -m:1` | **0 Warning(s), 0 Error(s)** | Post-Prompt 03 build (`1m 36.83s`) |
| **EF Core Migrations & Model Currency** | `dotnet ef migrations has-pending-model-changes --project src/Manufacturing.Data --startup-project src/Manufacturing.Web --no-build --configuration Release` | **PASS** — `30` applied, `0` new, `0` pending model changes | Exit `0` |
| **`git diff --check`** | `git diff --check` | **PASS** (`0` issues) | Clean working-tree diff |

### Preserved Historical P05 Regression Evidence (Untouched)
- `p10_prompt09_full_regression_pg17.trx` (`1,269,998` bytes) — Historical `581 / 582` result (1 P05 HTTP 500 with no captured server/PG stack trace → **Original P05 failure remains classified `INCONCLUSIVE`**).
- `p10_prompt09_p05_repro_pg17.trx` (`5,537` bytes) — Isolated P05 reproduction: `1 / 1` passed (`21s`).
- `p10_wp05_integrated_regression_pg17.trx` (`1,230,065` bytes) — WP05 integrated regression: `587 / 587` passed (`25m 40s`).

---

## 2. Prompt 01–03 Accepted Corrective Evidence Reconciled

- **Prompt 01 (Ownership & Authorization — `PASS WITH BOUNDED CORRECTION`):** Site-scoping (`allowedSites`) added to `CustodyDiscrepancies` & `GarmentReworks` in `OperationalReportingService.cs`, and to `PickListLines` & `FinishedGoodsReceipt.WorkReleaseId` in `OperationalGenealogyService.cs`; verified across all 6 ownership scenarios (including Scenario 3b unauthorized Site-2 `GarmentRework`) and intermediate genealogy serialized-JSON assertions (`p10_corrective_prompt01_verified_pg17.trx`, `14/14`).
- **Prompt 02 (Operational Costing Endpoint — `PASS WITH BOUNDED CORRECTION`):** Verified real HTTP pipeline (`POST /api/v1/auth/login` → `GET /api/v1/reporting/costing/work-releases/{id}` & `GET /api/v1/reporting/exports/costing`) for default fail-closed DI, controlled synthetic DI, JSON/CSV export consistency, internal-only work without vendor costs, unauthenticated denial, cross-tenant `404`, and bounded `MaterialRateUnitCodeByMaterialId` incompatible-unit fail-closed (`IncompatibleUnit`, `ActualTotal = null`, `TotalVariance = null`) (`p10_corrective_prompt02_costing_endpoint_pg17.trx`, `15/15`).
- **Prompt 03 (Physical Genealogy Qualification — `PASS WITH BOUNDED CORRECTION`):** Added explicit ambiguity disclosure when multiple `FinishedGoodsReceipt`s match the same lot, dispatched-quantity overflow (`Partial`) disclosure, and exact `FinishedGoodsReceipt.BundleId -> Bundle.CutTicketId` scoping excluding unrelated cutting batches on the same `WorkRelease` (`p10_corrective_prompt03_genealogy_pg17.trx`, `16/16`).

---

## 3. Repomix Snapshot Reconciliation

- **Historical Committed-Source Snapshot (`cafa36e20d0e154d0b8d6c20f7fb30eb90fdd280`, predates Prompts 01–03):**
  - Path: `docs/P10/P10_FINAL_COMMITTED_SOURCE_SNAPSHOT.json`
  - Repomix `1.19.0` | `807` files | `4,854,901` tokens | `20,201,786` chars | SHA-256: `569166A36825CADDF3FC98002CA22CB26E360DB0D77523FA3CFE1558E0C8370F` (preserved untouched as historical evidence).
- **New Final Corrective Working-Tree Snapshot (Uncommitted Prompts 01–03 State):**
  - Path: `docs/P10/P10_FINAL_CORRECTIVE_WORKING_TREE_SNAPSHOT.json`
  - Command: `npx -y repomix --style json --output docs/P10/P10_FINAL_CORRECTIVE_WORKING_TREE_SNAPSHOT.json --ignore "**/*_SNAPSHOT.json,**/*.manifest.json,**/*.trx,**/bin/**,**/obj/**"`
  - Repomix `1.19.0` | **Files:** `810` | **Tokens:** `4,877,963` | **Chars:** `20,288,990` | **Bytes:** `20,301,315` (`19.36 MB`) | **SHA-256:** `39C1984E8305F122EFC3C6A8ABA282A62C7D7B149C72F31B13826F7068D5F81D` | **Excluded Pattern Hits:** `0`.

---

## 4. Additional P10 Documented Limitations

| Gap ID | Requirement | Impact | Containment | Owner | Future Action | Restriction |
|---|---|---|---|---|---|---|
| `GAP-P10-001` | `V1-19.3` | No piece-to-roll sub-attribution within a single `CutTicket` when multiple rolls are issued to one cut ticket | Scoped to exact `Bundle.CutTicketId`; never fabricates sub-cut-ticket attribution | Production Engineering | Optional P05 ply/lay-to-bundle mapping if required | Disclosed in genealogy docs |
| `GAP-P10-002` | `V1-19.3` | Multiple `FinishedGoodsReceipt`s sharing one `LotReference` cannot be uniquely disambiguated without a `FinishedGoodsReceiptId` FK on `ShipmentLine` | Fails closed with explicit `"Ambiguous physical provenance"` disclosure | Fulfilment / Architecture | Optional schema FK decision in future phase | Disclosed; never marked `Complete` |

---

## 5. Preserved Governance & Clear Decision Boundaries

- **All `5` P10 Business Decisions (`P10-DEC-01`–`P10-DEC-05`):** Remain **`OPEN`**.
- **All `19` Inherited Gaps (`docs/GAP_REGISTER.csv`):** Remain **`OPEN`**.
- **Decision Boundaries:**
  1. **Technical Verification:** **COMPLETE** (`591/591` PG17 backend, `82/82` frontend, `0` build warnings/errors, `0` pending migrations).
  2. **Engineering Acceptance Recommendation:** **READY FOR SENIOR ENGINEERING REVIEW & CORRECTIVE COMMIT AUTHORIZATION**.
  3. **Business Acceptance / UAT:** **PENDING** (open `P10-DEC-01`–`P10-DEC-05`; live browser walkthrough `NOT VERIFIED`).
  4. **P10 Merge / P11 Progression:** **NOT AUTHORIZED** (requires separate engineering authorization).
  5. **Production Deployment Authorization:** **NOT GRANTED**.
