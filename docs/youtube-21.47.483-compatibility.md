# YouTube 21.47.483 compatibility investigation

## Baseline (2026-11-29)

- Fork and upstream `dev` both resolved to `59a70d240c5cf3dc830be03e3b89e991e520db31` at kickoff. README and changelog identify v2.5.0-dev.5.
- Stable comparison bundle: v2.4.0; Morphe Desktop 2.4.0 runs with Java 21 in the analysis environment.
- Local `list-versions --include-experimental --count-unused-patches` reports 129 compatible YouTube patches each for 21.47.483, 21.46.522, 21.45.82, 21.30.216, 21.28.208, 21.23.492, 20.51.39, and 20.26.46. These are declarations, not successful patch execution or runtime certification.
- Target input: YouTube 21.47.483 split APK archive (ARM64, English/Hebrew, xxhdpi), SHA-256 `876885f7a682c580be0b2d8028bd93e3d69b12084234d74b4e0da8b3cc0eff9d`.
- Older supplied original is 21.30.210, not 21.30.216. Exact original comparison reference: [APKMirror 21.30.216 universal nodpi](https://www.apkmirror.com/apk/google-inc/youtube/youtube-21-30-216-release/youtube-21-30-216-2-android-apk-download/), version code 1561187872. Binary not yet acquired or independently verified.
- Stable patch bundle SHA-256: `880d559a3a09846d729b6801638c84a7de446918198d590fa557b68c27a17cd2`.
- Desktop JAR SHA-256: `d5f75c05e6c84731dc18faa658810a3ed49ab32d60b756da8503432e78cf1477`.
- Blocker: desktop's remote pre-release retrieval failed due to DNS resolution for GitHub hosts in the local execution environment. GitHub connector source access works. No device runtime test or source build has been completed.

## Scope

Focus on UI, accessibility, localization, ordinary player controls, settings and legitimate playback stability. Do not weaken security, entitlement or access checks. Keep compatibility changes isolated and preserve older versions. Do not commit proprietary APKs, decompiled APK contents, keys, account details or unredacted logs to this public repository.

## Work plan

- [x] Verify fork permissions and upstream dev baseline.
- [x] Verify stable bundle can be read and inventory declared supported versions.
- [x] Locate exact original 21.30.216 reference.
- [ ] Obtain pinned v2.5.0-dev.5 bundle and verify its digest; confirm compatible desktop/patcher version.
- [ ] Acquire and verify exact older original APK; record SHA-256 locally.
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
