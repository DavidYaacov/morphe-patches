# YouTube 21.47.483 compatibility investigation

## Baseline (2026-11-29)

- Fork and upstream `dev` both resolved to `59a70d240c5cf3dc830be03e3b89e991e520db31` at kickoff. README and changelog identify v2.5.0-dev.5.
- Stable comparison bundle: v2.4.0; Morphe Desktop 2.4.0 runs with Java 21 in the analysis environment.
- Local `list-versions --include-experimental --count-unused-patches` reports 129 compatible YouTube patches each for 21.47.483, 21.46.522, 21.45.82, 21.30.216, 21.28.208, 21.23.492, 20.51.39, and 20.26.46. These are declarations, not successful patch execution or runtime certification.
- Target input: YouTube 21.47.483 split APK archive (ARM64, English/Hebrew, xxhdpi), SHA-256 `876885f7a682c580be0b2d8028bd93e3d69b12084234d74b4e0da8b3cc0eff9d`.
- Older supplied original is 21.30.210, not 21.30.216. Exact original comparison reference: [APKMirror 21.30.216 universal nodpi](https://www.apkmirror.com/apk/google-inc/youtube/youtube-21-30-216-release/youtube-21-30-216-2-android-apk-download/), version code 1561187872. Exact binary now supplied; manifest and archive CRC verified (see validation below).
- Stable patch bundle SHA-256: `880d559a3a09846d729b6801638c84a7de446918198d590fa557b68c27a17cd2`.
- Desktop JAR SHA-256: `d5f75c05e6c84731dc18faa658810a3ed49ab32d60b756da8503432e78cf1477`.
- Blocker: desktop's remote pre-release retrieval failed due to DNS resolution for GitHub hosts in the local execution environment. GitHub connector source access works. No device runtime test or source build has been completed.

## Scope

Focus on UI, accessibility, localization, ordinary player controls, settings and legitimate playback stability. Do not weaken security, entitlement or access checks. Keep compatibility changes isolated and preserve older versions. Do not commit proprietary APKs, decompiled APK contents, keys, account details or unredacted logs to this public repository.

## Work plan

- [x] Verify fork permissions and upstream dev baseline.
- [x] Verify stable bundle can be read and inventory declared supported versions.
- [x] Locate exact original 21.30.216 reference.
- [x] Obtain pinned v2.5.0-dev.5 bundle, record digest, and confirm desktop loads and applies selected patches.
- [x] Acquire exact older original APK; verify manifest and archive CRC and record SHA-256 (signer not independently verified).
- [ ] Build source with repository-supported tooling and run existing checks.
- [ ] Run isolated eligible patch groups on target and old APK, capturing per-patch results and exact options. Keep default/experimental declarations separate from outcomes.
- [ ] Reproduce outstanding issues on Android device; compare against unmodified app and pre-release. Check English/Hebrew and RTL, light/dark, rotation and process recreation.
- [ ] Fix reproducible source defects in small commits; add regression coverage where feasible.
- [ ] Re-run on both target and older reference versions; publish only source-derived patch bundle after validation.

## Triage queue

| Area | Upstream report | Status |
| --- | --- | --- |
| Pause/resume | [#5375](https://github.com/MorpheApp/morphe-patches/issues/5375) | Not reproduced |
| Floating microphone | [#5377](https://github.com/MorpheApp/morphe-patches/issues/5377) | Not reproduced |
| Glass menu | [#5408](https://github.com/MorpheApp/morphe-patches/issues/5408) | Not reproduced |
| Feed card layout | [#5422](https://github.com/MorpheApp/morphe-patches/issues/5422) | Not reproduced |
| Element colors | [#5338](https://github.com/MorpheApp/morphe-patches/issues/5338) | Not reproduced |
| Unexpected player bar | [#5520](https://github.com/MorpheApp/morphe-patches/issues/5520) | Not reproduced |

Check current upstream status and changes before implementing any fix; these links are investigation leads, not verified defects in the current pre-release.

## Acceptance gates

For every tested patch/group record source revision, bundle hash, target APK version/hash, patch options, build result, application result, fingerprint verification result, and runtime result (pass/fail/not tested). Avoid widening version declarations or removing experimental flags based solely on successful patching. Keep main and dev untouched; do not merge the investigation PR or mark stable until relevant device checks pass. 

## Validation round 1 (2026-11-29)

New inputs supplied locally; previous acquisition blocker resolved for these files.

- Original 21.30.216 SHA-256: `3775a15129dcc4e5b80fc17b7e0841b7fdd1ca89a6e72baa798806f666c74d02`; manifest version 21.30.216, code 1561187872, package com.google.android.youtube, 8 DEX files; ZIP CRC test passed. No independent certificate verification.
- v2.5.0-dev.5 MPP SHA-256: `44a9d2107d66f4c0a6b49bdfbceac3f2924163d3f1d47aafdc034cd99c653ab3`; bundle manifest Patcher-Version 2.6.0. Morphe Desktop 2.4.0 loaded it locally and applied selected patches successfully.
- Catalog: 131 YouTube-specific patches on both reference and target (includes experimental and non-default declarations), up from 129. Added names: Casting and Open shared links; none removed. Five universal entries excluded from this count.
- Desktop CLI treats .zip as standalone APK and crashes at initialization because no top-level AndroidManifest.xml exists. A byte-identical copy with .apks extension triggers bundle merging and resolves the failure. Supported bundle extensions in Desktop 2.4.0 are apkm, xapk, apks. This is an input format issue rather than a source patch regression.

### Static application matrix

All tests used Desktop 2.4.0 + local v2.5.0-dev.5 MPP, exclusive selected patches, default options, unsigned output and `--validate` (fingerprint uniqueness for match()). The larger group used `--continue-on-error`. All result JSONs reported success, no failed patches, PATCHING and REBUILDING both true.

| Group | 21.30.216 | 21.47.483 |
| --- | --- | --- |
| Channel search, Comment search, Feed card layout | 3/3 pass (6.8s) | 3/3 pass (8.8s) |
| Above plus Captions, Custom font, Disable haptic feedback, Glass menus, Hide status bar, Miniplayer, Theme, Wide search bar, Player icon style, Navigation bar | 13/13 pass (8.9s) | 13/13 pass (11.3s) |

The target split archive omits many language resources; resource injection logged warnings for unavailable locales. No runtime, signing, SDK verifier, fresh source build or release validation performed. No source defect reproduced yet. These 13 selected patches constitute 13/131 distinct declared YouTube patches (not a pass rate for the full bundle). Do not promote experimental status on this basis.

## Validation round 2: full catalog on 21.47.483

Morphe Desktop 2.4.0, Java 21, local MPP, all named YouTube patches explicitly enabled (including non-default patches), default options, exclusive selection, fingerprint uniqueness validation, continue-on-error, unsigned output. Universal patches tested separately to avoid conflating package identity modifications with the YouTube group.

| Bundle / group | Applied | Failed | Rebuild | Archive CRC | Time |
| --- | ---: | ---: | --- | --- | ---: |
| v2.5.0-dev.5 YouTube | 131 | 0 | Pass | Pass | 13.7 s |
| v2.5.0-dev.5 universal | 5 | 0 | Pass | Pass | 5.9 s |
| v2.4.0 YouTube | 129 | 0 | Pass | Pass | 13.3 s |

All three runs returned exit code 0 and success=true, with empty failedPatches arrays. Both YouTube groups produced 15 DEX files; universal group produced 10. Each YouTube run logged 75 missing-locale warnings because the input only includes English and Hebrew language splits. Universal run logged no warnings. CLI update check could not resolve raw.githubusercontent.com; local execution was unaffected. No source failure demonstrated by these tests; no code changes justified. These results cover static application and archive integrity only, not Android SDK verification, signing, installation, runtime behavior, every option permutation, or combined universal and YouTube groups. Maintain experimental status pending runtime evidence.
