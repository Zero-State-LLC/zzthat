# Architecture survey, 2026-12-08

A structure and duplication survey of `main` at `6d3b4c9`, done alongside the zzThis entropy-reduction stream (zzThis PR #195). Product rules stay in `specs/` and in zzThis. This file is a snapshot, not a spec.

## Map

| Unit | iOS | Android | Source of truth it consumes |
|---|---|---|---|
| Code format: grammar, scanner, check word, classifier, match key, read pipeline, recognition result | `Packages/ZZCore` | `core-grammar` | zzThis spec 003 and spec 004 at the pin; `contracts/vectors.json` |
| API client | `Packages/ZZAPI` (Swift OpenAPI Generator) | `core-api` (generated Retrofit client) | `contracts/zzthis-v1.openapi.yaml` |
| Design tokens and fonts | `Packages/ZZDesign` | `core-design` | zzThis `design/` at the pin |
| Auth | `zzThat/Core/Auth` (app target) | `core-auth` | zzThis spec 005 |
| Local storage | `zzThat/Core/Storage` (app target) | `core-storage` | runtime.md, Storage |
| Screens and flows | `zzThat/Features/*`, `zzThat/App` | `app` | spec.md, runtime.md, zzThis `design/UX.md` |
| Strings | generated `Localizable.xcstrings` | generated `strings.xml` | zzThis `design/copy.json` |

The pinned copy model holds: one sha in `contracts/ZZTHIS-API-PIN`, `scripts/sync-zzthis.sh` copies every file, and the `apps-ci` pin check re-runs the sync and fails on any difference. That check also covers the second OpenAPI copy in `Packages/ZZAPI/Sources/ZZAPI/`, which the Swift generator needs inside its target.

## Findings

| ID | Finding | Evidence | Status |
|---|---|---|---|
| Z-01 | `apps/DESIGN-PIN` held the same sha as `contracts/ZZTHIS-API-PIN`. Only the sync script wrote it, and nothing read it. | `grep -rn DESIGN-PIN` at `6d3b4c9`: design.md step 4 and `sync-zzthis.sh` step 4 only. zzThis `design/README.md` already names `contracts/ZZTHIS-API-PIN` as the one pin file. | Retired on this branch; needs Danny's accept (design.md is spec) |
| Z-02 | The current pin sha is restated in seven docs, and design.md step 5 rewrites all of them on every pin move | design.md Sync step 5; `lint-specs.py` checks three of them | Pending confirmation (Danny). Option: docs point at `contracts/ZZTHIS-API-PIN` instead of restating the sha, and SC-10 checks only the pin file. |
| Z-03 | Third-party notices are built two ways: a Python script for iOS and about 300 lines of task classes inline in the Android app's `build.gradle.kts` | `apps/ios/scripts/third_party_notices.py`; `apps/android/app/build.gradle.kts` (`GenerateThirdPartyNotices`, `ListRuntimeLibraries`, `BundleWordlists`) | Open. Moving the Gradle tasks into a `buildSrc` or included build would make them testable and shrink the app build script. The two platforms read different dependency graphs, so one shared script is not a clear win. |
| Z-04 | Auth and storage are separate modules on Android but folders inside the app target on iOS | `apps/android/core-auth`, `core-storage` vs `apps/ios/zzThat/Core/` | Kept for now. Each platform's layout is internally consistent; aligning them is a large move with no behavior gain. |
| Z-05 | `app/Navigation.kt` is the largest Android source file (771 lines) | One composable route per destination | Kept. It is one cohesive navigation graph; split it by tab only if a tab grows. |
| Z-06 | Code-format logic exists in Swift and Kotlin | `Packages/ZZCore`, `core-grammar` | Kept on purpose. Each platform needs its own; both run every row of `contracts/vectors.json`. |

## Verification for Z-01

- `python3 scripts/lint-specs.py`: ok.
- `python3 scripts/check-manifests.py`: ok.
- `sh -n scripts/sync-zzthis.sh`: ok.
- After the change, `grep -rn DESIGN-PIN` finds only the retirement note in design.md.
- The `apps-ci` pin check re-runs the sync and diffs the tree; with step 4 no longer writing `apps/DESIGN-PIN`, the tree stays clean.
