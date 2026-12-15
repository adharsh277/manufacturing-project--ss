# P10 Corrective Prompt 01 — Ownership and Authorization Verification Report

- **Branch:** `phase/P10-operational-reporting-and-costing`
- **Verified Starting Baseline (`HEAD`):** `f0976360da5cdb8410e702079afeefdf66fb415c` (`docs(p10): add committed source evidence snapshot`, 1 docs-only commit on top of `cafa36e20d0e154d0b8d6c20f7fb30eb90fdd280`, confirmed by owner)
- **Entry Working Tree:** Clean (`0` modified or untracked files)
- **Final Disposition:** **`PASS WITH BOUNDED CORRECTION`**

---

## 1. Existing Implementation Inspected

- `src/Manufacturing.Web/Services/Reporting/OperationalReportingService.cs` (`GetOrderDeliveryReportAsync`, `ResolveScopeAsync`)
- `src/Manufacturing.Web/Services/Reporting/OperationalReportingDtos.cs` (`OrderDeliveryItemDto`)
- `src/Manufacturing.Web/Services/Reporting/OperationalGenealogyService.cs` (`TraceReverseFromShipmentAsync`, `AppendOrderLinesUpstreamAsync`)
- `tests/Manufacturing.Tests/Reporting/P10OperationalReportingFoundationTests.cs`
- `tests/Manufacturing.Tests/Reporting/P10OperationalGenealogyTests.cs`

---

## 2. Defects Independently Reproduced Before Production Code Changes

1. **Defect #1 — Late-Order Ownership Site-Scoping Leak (`OperationalReportingService.cs`):**
   - **Cause:** `CustodyDiscrepancies` and `GarmentReworks` queries filtered by `OrganizationId == orgId` and `linkedWorkReleaseIds`, but omitted `allowedSites == null || allowedSites.Contains(cd.SiteId)` / `allowedSites.Contains(rw.SiteId)`.
   - **Pre-Fix Reproduction Evidence:** `p10_corrective_prompt01_repro_pg17.trx` (`0/1 passed, 1 failed` on untouched production code): Site-1-restricted operator querying a Site-1 order linked to a Site-2 `CustodyDiscrepancy` received unauthorized Site-2 `AccountableOwnerUserId = 4c44e6f3-9420-46dd-83bd-d02dec27a9a8`.
   - **Bounded Correction:** Added `&& (allowedSites == null || allowedSites.Contains(cd.SiteId))` and `&& (allowedSites == null || allowedSites.Contains(rw.SiteId))` in `OperationalReportingService.cs`.
2. **Defect #2 — Intermediate Shipment Relationship Site-Scoping Leak (`OperationalGenealogyService.cs`):**
   - **Cause:** `PickListLines` were loaded without `allowedSites` filtering before emitting `PickListLine` and `DemandSupplyLink` nodes, and `FinishedGoodsReceipt.WorkReleaseId` was emitted as a `WorkRelease` node without checking `WorkRelease.SiteId` against `allowedSites`.
   - **Pre-Fix Reproduction Evidence:** `p10_corrective_prompt01_repro_genealogy_pg17.trx` (`0/1 passed, 1 failed` on untouched production code): Site-1-restricted operator tracing a Site-1 `Shipment` linked to a Site-2 `PickListLine` received unauthorized Site-2 `PickListLine` (`3ba5f0e1-...`) and `DemandSupplyLink` (`e5085353-...`) nodes.
   - **Bounded Correction:** Added `&& (allowedSites == null || allowedSites.Contains(p.SiteId))` to the `PickListLines` query and validated `WorkRelease.SiteId` against `allowedSites` before emitting `WorkRelease` nodes/edges from `FinishedGoodsReceipt` in `OperationalGenealogyService.cs`.

---

## 3. Persisted PostgreSQL 17 Test Scenarios & Actual Results

| Scenario | Test Method | Persisted PG17 Result |
|---|---|---|
| 1. Authorized site with eligible `CustodyDiscrepancy` owner | `LateOrderOwnership_ResolvesAuthoritativeCustodyDiscrepancyOwner_AndNeverInfersDelayCauseOrFallbackUser` | **PASS** — `Resolved`, exact `ResponsibleOwnerUserId`, `DiscrepancyNumber`, `RecordedDelayCause = null` |
| 2. Authorized site with eligible active `GarmentRework` owner | `Prompt01_LateOrderOwnership_EnforcesSiteAndTenantIsolation_ReworkAndDiscrepancy_AndNeverLeaksRestrictedOwners` | **PASS** — `Resolved`, exact `AssignedOperatorId`, `ReworkNumber`, `RecordedDelayCause = null` |
| 3. Order at Site 1 linked to unauthorized Site-2 `CustodyDiscrepancy` | `Prompt01_LateOrderOwnership_EnforcesSiteAndTenantIsolation_ReworkAndDiscrepancy_AndNeverLeaksRestrictedOwners` | **PASS** — `Unavailable`, `null` owner/refs; serialized JSON contains zero Site-2 owner ID, discrepancy ID, or discrepancy number |
| 3b. Order at Site 1 linked to unauthorized Site-2 `GarmentRework` | `Prompt01_LateOrderOwnership_EnforcesSiteAndTenantIsolation_ReworkAndDiscrepancy_AndNeverLeaksRestrictedOwners` | **PASS** — `Unavailable`, `null` owner/refs (`AccountableOwnerUserId`, `AccountableActionSourceId`, `AccountableActionReference`); serialized JSON contains zero Site-2 `AssignedOperatorId`, `ReworkNumber`, or `GarmentRework.Id` |
| 4. Ambiguous ownership across two distinct owners | `Prompt01_LateOrderOwnership_EnforcesSiteAndTenantIsolation_ReworkAndDiscrepancy_AndNeverLeaksRestrictedOwners` | **PASS** — `Ambiguous`, `null` owner/refs; zero leaked owner IDs |
| 5. Order with no eligible ownership source | `LateOrderOwnership_ResolvesAuthoritativeCustodyDiscrepancyOwner_AndNeverInfersDelayCauseOrFallbackUser` | **PASS** — `Unavailable`, `null` owner/refs (no fallback to admin/creator/caller) |
| 6. Cross-tenant (`SYNTHETIC`) isolation | `Prompt01_LateOrderOwnership_EnforcesSiteAndTenantIsolation_ReworkAndDiscrepancy_AndNeverLeaksRestrictedOwners` | **PASS** — zero `JOBIN` orders returned |
| 7. Intermediate `Shipment -> PickListLine -> DemandSupplyLink -> WorkRelease` site scoping | `Prompt01_ReverseShipmentGenealogy_EnforcesSiteScopeOnPickListAndFinishedGoodsWorkRelease` | **PASS** — zero unauthorized Site-2 `PickListLine`, `DemandSupplyLink`, `WorkRelease`, or edges; serialized JSON contains zero restricted `PickListLine.Id`, `DemandSupplyLink.Id`, `WorkRelease.Id`, or `WorkOrderNumber` |

### Intermediate Genealogy Relationship Classification (Tested vs. Domain-Constrained)

- **Explicitly PG17-Tested for Site/Tenant Authorization:**
  - `Order -> OrderLine -> DemandSupplyLink -> WorkRelease` (`WP04_IntermediateNodeAuthorization_PreventsSite2WorkReleaseLeakage_AcrossAllSixScenarios` — verifies zero leaked `WorkRelease` nodes, edges, `WorkOrderNumber`, `WorkRelease.Id`, or quantities in nodes/edges/omission notes across filtered, unfiltered, unauthorized-site, and cross-tenant calls).
  - `Shipment -> ShipmentLine -> PickListLine -> DemandSupplyLink -> WorkRelease` (`Prompt01_ReverseShipmentGenealogy_EnforcesSiteScopeOnPickListAndFinishedGoodsWorkRelease` — verifies zero leaked Site-2 `PickListLine`, `DemandSupplyLink`, `WorkRelease`, edges, or identifiers in serialized JSON).
- **Enforced by `allowedSites` Query Filters & Domain Constraints (Not Independently Cross-Site-Seeded in a Separate Test):**
  - `FinishedGoodsReceipt -> WorkRelease` (both `r.SiteId` and `w.SiteId` are filtered by `allowedSites` in `OperationalGenealogyService.cs`; in P07/P08 domain posting, `FinishedGoodsReceipt.SiteId` normally matches `WorkRelease.SiteId`, and the added `authorizedReceiptWrs` check provides defense-in-depth).
  - Downstream `Bundle`, `CutTicket`, `CutMaterialIssue`, and `VendorJob` nodes (each checks `allowedSites == null || allowedSites.Contains(entity.SiteId)` inside `AppendWorkReleasesUpstreamAsync` / `AppendWorkReleaseDownstreamAsync`, and `WorkRelease` is already site-gated prior to traversal).

---

## 4. Test, Build, Diff & Migration Evidence

- **Focused P10 PostgreSQL 17 Verification Suite:**
  - Command: `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --filter "FullyQualifiedName~Manufacturing.Tests.Reporting" --logger "trx;LogFileName=p10_corrective_prompt01_verified_pg17.trx"`
  - Result: **14 / 14 passed** (`0 failed, 0 skipped`, Duration: `24 s`)
  - TRX: `tests/Manufacturing.Tests/TestResults/p10_corrective_prompt01_verified_pg17.trx`
- **Release Build:** `dotnet build -c Release --no-restore --disable-build-servers -m:1` — **0 Warning(s), 0 Error(s)** (`59.36s`).
- **`git diff --check`:** Clean (`0` issues).
- **EF Core Migrations:** `30` applied (`0` new migrations); `dotnet ef migrations has-pending-model-changes` exited `0` (`No changes have been made to the model since the last migration.`).

---

## 5. Changed Files & Preserved Release Restrictions

- **Changed Production Files (2):**
  - `src/Manufacturing.Web/Services/Reporting/OperationalReportingService.cs`
  - `src/Manufacturing.Web/Services/Reporting/OperationalGenealogyService.cs`
- **Changed Test Files (2):**
  - `tests/Manufacturing.Tests/Reporting/P10OperationalReportingFoundationTests.cs`
  - `tests/Manufacturing.Tests/Reporting/P10OperationalGenealogyTests.cs`
- **Preserved Governance:** All `5` P10 business decisions (`P10-DEC-01`–`P10-DEC-05`) and all `19` inherited gaps (`docs/GAP_REGISTER.csv`) remain `OPEN`. Live browser walkthrough remains `NOT VERIFIED`. P10 merge, P11 progression, and production authorization remain `NOT AUTHORIZED`.
