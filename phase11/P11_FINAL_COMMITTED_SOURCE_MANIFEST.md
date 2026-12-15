# P11 — Final Committed-Source Repomix Manifest

| Field | Verified Value |
|---|---|
| Phase | P11 — T1 Complete Commercial V1 |
| Repository | `FDE-Projects-Infocreon/Manufacturing-Platform` |
| Branch | `phase/P11-t1-complete-commercial-v1` |
| Exact Commit SHA | `703fdb811533c4b9451fef7c4dd168a45c20e73a` |
| Commit Message | `feat(p11): qualify T1 complete commercial v1` |
| Commit Scope | `27 files changed, 3167 insertions(+)` |
| Snapshot Filename | `docs/P11/P11_FINAL_COMMITTED_SOURCE_REPOMIX.json` |
| SHA-256 Checksum | `180D2A9FDC3A73E5F1E48B2D2CE62407973F2D0FD72C21B80FBE1DA2B17D015C` |
| Repomix Version | `v1.19.0` |
| Included File Count | `836` |
| Snapshot Byte Size | `20,462,531` bytes |
| Token Count | `4,926,949` tokens (`20,449,728` chars) |
| Generation Timestamp | `2026-12-15T16:33:12+05:30` |
| Security Check | `✔ No suspicious files detected` (Repomix built-in security check) |

## Exclusion Summary

Excluded via `--ignore`:
- `**/*_SNAPSHOT.json` (historical phase snapshots)
- `**/*_REPOMIX.json` (entry baseline, working-tree, and self Repomix snapshots)
- `**/*.manifest.json` (snapshot manifest JSON files)
- `**/*.trx` (test result files)
- `**/bin/**`, `**/obj/**`, `**/node_modules/**` (build outputs and dependencies)

## Verification Method

1. Exported the exact committed tree at `703fdb811533c4b9451fef7c4dd168a45c20e73a` using `git archive --format=zip` into a clean isolated temporary directory (`940` committed files), ensuring zero uncommitted working-tree files (including the unrelated LF/CRLF-only `docs/P10/P10_FINAL_PRE_MERGE_READINESS_REPORT.md` working-tree modification) could enter the snapshot.
2. Ran `npx --yes repomix <clean_export_dir> --style json --output docs/P11/P11_FINAL_COMMITTED_SOURCE_REPOMIX.json --ignore "**/*_SNAPSHOT.json,**/*_REPOMIX.json,**/*.manifest.json,**/*.trx,**/bin/**,**/obj/**,**/node_modules/**"`.
3. Independently verified valid JSON structure, SHA-256 checksum (`Get-FileHash -Algorithm SHA256`), exact byte size, `836` included files (`20` `docs/P11/*.md` reports + `3` `tests/Manufacturing.Tests/Qualification/*.cs` suites + all committed P01–P10 source/tests/docs), and `0` excluded-pattern hits.
4. Removed the temporary scratch export directory after verification.
