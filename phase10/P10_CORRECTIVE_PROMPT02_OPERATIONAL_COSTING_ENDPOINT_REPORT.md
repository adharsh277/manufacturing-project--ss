# P10 Corrective Prompt 02 — Operational Costing Endpoint Verification Report

- **Branch:** `phase/P10-operational-reporting-and-costing`
- **Last Committed Baseline (`HEAD`):** `f0976360da5cdb8410e702079afeefdf66fb415c`
- **Working Tree:** Preserved all accepted uncommitted Prompt 01 changes intact (`0` Prompt 01 files reverted or altered; bounded unit-compatibility check added in `OperationalCostingDtos.cs` / `OperationalCostingService.cs`; `0` migrations added).
- **Final Disposition:** **`PASS WITH BOUNDED CORRECTION`**

---

## 1. Normal Authorized HTTP Endpoints & Auth Path

- **Costing Endpoint:** `GET /api/v1/reporting/costing/work-releases/{workReleaseId:guid}` (`ReportingEndpoints.cs:108`)
  - Authenticates via `POST /api/v1/auth/login` (JWT Bearer token), resolves `IOrganizationContext` (tenant + user + roles + permissions), enforces `inventory.view` and site scope, and delegates to `IOperationalCostingService.ReconcileWorkReleaseCostAsync(orgContext, workReleaseId, null, ct)` using DI-registered `ICostingPolicyProvider` (`DefaultUnapprovedCostingPolicyProvider` in `Program.cs`).
- **Accounting Export Endpoint:** `GET /api/v1/reporting/exports/costing?siteId=...&workReleaseId=...&format=json|csv` (`ReportingEndpoints.cs:122`)
  - Enforces both `payments.authorize` and `inventory.view` plus tenant/site scope, and delegates every row to `IOperationalCostingService.ReconcileWorkReleaseCostAsync`.

---

## 2. Real HTTP Pipeline Verification Results (PostgreSQL 17)

Verified via `P10OperationalCostingTests.Prompt02_RealHttpEndpoints_CompleteSyntheticCosting_DefaultFailClosed_ExportConsistency_AndAuth` (plus `WP02_MultiMaterialBom_PartialOutsideProcessing_MultipleVendorJobs_AndNormalPolicyProviderJourney` and `VA12_CompleteFixture_MissingRateFixture_CurrencyMismatch_AndScopeIsolation`):

1. **Unauthenticated HTTP Access:** Both `GET /api/v1/reporting/costing/work-releases/{id}` and `GET /api/v1/reporting/exports/costing` return `401 Unauthorized` / `403 Forbidden`.
2. **Default Unapproved DI Provider (Real HTTP):**
   - Costing endpoint returns HTTP `200 OK` with serialized JSON: `completenessStatus = "Incomplete"`, `actualTotal = null`, `totalVariance = null`, `policySourceLabel` containing `"P10-DEC-01/02/03/04 OPEN"`.
   - Export endpoint (JSON & CSV) returns `incompleteRowCount = 1`, `actualTotal = null`, CSV `,Incomplete,` and `,,` for null totals (never `0`).
3. **Controlled Synthetic `ICostingPolicyProvider` via `WithWebHostBuilder` (Real HTTP):**
   - Explicitly labelled `"Prompt02 Synthetic HTTP Test Policy (NOT live Jobin policy)"` (`IsSyntheticPolicy = true`, `CurrencyCode = "INR"`).
   - Multi-material BOM (`Fabric`: `2.0 m/pc + 5% wastage = 21 m * 10 = 210 INR` vs `22 m * 10 = 220 INR`; `Trim`: `4 pcs/pc = 40 pcs * 1.5 = 60 INR` vs `38 pcs * 1.5 = 57 INR` → Material `270` vs `277`, `+7 INR`) + Internal Op 10 (`50` vs `45`, `-5 INR`) + Outsourced P06 `VendorJob` Op 20 (`40` vs `36`, `-4 INR`) → Total `360` est vs `358` act (`-2 INR`), `CompletenessStatus = "Complete"`.
4. **Costing vs. Accounting Export Consistency (Real HTTP JSON & CSV):**
   - Export JSON row matches costing endpoint readback identically (`270/277`, `50/45`, `40/36`, `360/358`, `-2`).
   - Export CSV contains exact reconciled row `,270,50,40,360,277,45,36,358,7,-5,-4,-2,`.
5. **Genuine Internal Work Without Vendor Costs (Real HTTP):**
   - Second work release (`wrInternalOnly`) with zero `VendorJob` records returns `CompletenessStatus = "Complete"`, `EstimatedVendor = null`, `ActualVendor = null`, `EstimatedLabour = 50`, `ActualLabour = 45`, `EstimatedTotal = 320`, `ActualTotal = 322`.
6. **Cross-Tenant HTTP Isolation:**
   - Authenticated `SYNTHETIC` admin (`admin@synthetic-athletic.com`) requesting `JOBIN` `workReleaseId` receives HTTP `404 NotFound` (zero leakage).
7. **Incompatible Material Valuation Unit (Real HTTP — Bounded Correction):**
   - Added optional `MaterialRateUnitCodeByMaterialId` to `CostingEvaluationPolicy` and unit-compatibility validation in `OperationalCostingService.cs` (both `BomItem` and `MaterialConsumption` paths).
   - Verified in `Prompt02_RealHttpEndpoints_CompleteSyntheticCosting_DefaultFailClosed_ExportConsistency_AndAuth` (Step 7): Fabric consumption in metres (`m`) paired with a synthetic valuation rate unit `"KG"` (no approved conversion) returns HTTP `200 OK` with `CompletenessStatus = "Incomplete"`, `EstimatedMaterial = null`, `ActualMaterial = null`, `ActualTotal = null`, `TotalVariance = null`, and `MissingInputs` containing `ReasonCode = "IncompatibleUnit"`.

---

## 3. Test, Build & Migration Evidence

- **Focused P10 PostgreSQL 17 Suite:**
  - Command: `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --filter "FullyQualifiedName~Manufacturing.Tests.Reporting" --logger "trx;LogFileName=p10_corrective_prompt02_costing_endpoint_pg17.trx"`
  - Result: **15 / 15 passed** (`0 failed, 0 skipped`, Duration: `1 m 5 s`)
  - TRX: `tests/Manufacturing.Tests/TestResults/p10_corrective_prompt02_costing_endpoint_pg17.trx`
- **Release Build:** `0 Warning(s), 0 Error(s)` (`2m 10.52s`).
- **EF Core Migrations:** `30` applied (`0` new migrations, `0` pending model changes).
- **Changed Files in Prompt 02:** `src/Manufacturing.Web/Services/Reporting/OperationalCostingDtos.cs`, `src/Manufacturing.Web/Services/Reporting/OperationalCostingService.cs`, `tests/Manufacturing.Tests/Reporting/P10OperationalCostingTests.cs`.

---

## 4. Unsupported Live Scenarios & Preserved Release Restrictions

- Live production costing through the default endpoint remains intentionally fail-closed (`Incomplete`) until the business owner approves `P10-DEC-01` (material valuation) and `P10-DEC-02` (internal labour rate source).
- All `5` P10 business decisions (`P10-DEC-01`–`P10-DEC-05`) and all `19` inherited gaps (`docs/GAP_REGISTER.csv`) remain `OPEN`.
- Live browser walkthrough remains `NOT VERIFIED`. P10 merge, P11 progression, and production authorization remain `NOT AUTHORIZED`.
