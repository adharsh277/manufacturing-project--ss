# P10 Final Regression Evidence

- **Branch:** `phase/P10-operational-reporting-and-costing`
- **Baseline `HEAD`:** `44427d6ec4e5a4ff5b9e2379fb3f6bdad9161323`
- **Database:** PostgreSQL 17 (`postgres:17-alpine` via Testcontainers)
- **EF Core Migrations:** `30` applied (`0` new P10 migrations, `0` pending model changes)

---

## 1. Final Backend PostgreSQL 17 Regression Runs

| Run | Exact Command | Passed | Failed | Skipped | Total | Duration | TRX Artifact |
|---|---|---:|---:|---:|---:|---|---|
| **WP05 Clean Integrated P01–P10 Regression (PG17)** | `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --logger "trx;LogFileName=p10_wp05_integrated_regression_pg17.trx"` | `587` | `0` | `0` | `587` | `25 m 40 s` | `tests/Manufacturing.Tests/TestResults/p10_wp05_integrated_regression_pg17.trx` |
| **Full Unfiltered P01–P10 Regression (Historical Prompt 09, PG17)** | `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --logger "trx;LogFileName=p10_prompt09_full_regression_pg17.trx"` | `581` | `1` | `0` | `582` | `30 m 57 s` | `tests/Manufacturing.Tests/TestResults/p10_prompt09_full_regression_pg17.trx` |
| **Isolated Repro of Single Failed P05 Test (PG17)** | `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --filter "FullyQualifiedName~SplitBundle_ConservesQuantities_CreatesLineage_ExcludesDoubleCount_BlocksInvalidAndRepeatedSplits_AndSupportsReplay" --logger "trx;LogFileName=p10_prompt09_p05_repro_pg17.trx"` | `1` | `0` | `0` | `1` | `21 s` | `tests/Manufacturing.Tests/TestResults/p10_prompt09_p05_repro_pg17.trx` |
| **Prompt 08 Focused P10 Reporting (PG17)** | `dotnet test tests/Manufacturing.Tests/Manufacturing.Tests.csproj -c Release --no-build --filter "FullyQualifiedName~Manufacturing.Tests.Reporting" --logger "trx;LogFileName=p10_prompt08_reporting_pg17.trx"` | `7` | `0` | `0` | `7` | `15 s` | `tests/Manufacturing.Tests/TestResults/p10_prompt08_reporting_pg17.trx` |

- **Single Unfiltered Run Failure Analysis (INCONCLUSIVE):** The full P01–P10 run recorded one P05 HTTP 500 (`Manufacturing.Tests.Cutting.P05BundleLabelsAndGenealogyTests.SplitBundle_ConservesQuantities_CreatesLineage_ExcludesDoubleCount_BlocksInvalidAndRepeatedSplits_AndSupportsReplay`: `Expected: Created, Actual: InternalServerError` after `1m 27s` at minute 30). The isolated rerun passed `1/1` (`21s`), but the original TRX contained no server exception or PostgreSQL stack trace. Therefore, a transient infrastructure failure is possible but not proven.

---

## 2. Final Frontend P03–P10 Regression

- **Command:** `node --test tests/frontend/p03-ui.test.mjs tests/frontend/p04-ui.test.mjs tests/frontend/p05-ui.test.mjs tests/frontend/p06-ui.test.mjs tests/frontend/p07-ui.test.mjs tests/frontend/p08-ui.test.mjs tests/frontend/p09-ui.test.mjs tests/frontend/p10-ui.test.mjs`
- **Result:** **82 / 82 passed** (`0 failed, 0 skipped`, Duration: `1531.76ms`).

---

## 3. Build & Model-Currency Evidence

- **Release Build:** `dotnet build -c Release --no-restore --disable-build-servers -m:1` — **0 Warning(s), 0 Error(s)**.
- **EF Core Model Currency:** `dotnet ef migrations has-pending-model-changes --project src/Manufacturing.Data --startup-project src/Manufacturing.Web --no-build --configuration Release` — **Exit 0** (`No changes have been made to the model since the last migration.`).
