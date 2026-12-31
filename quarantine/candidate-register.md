# Candidate Register

| Area | Decision | Reason / next check |
|---|---|---|
| Transsion MBAd and ad wrapper | Quarantine after detachment | Startup and app-level views call into it |
| Hisavana mediation | Quarantine after detachment | Several adapters and manifest providers |
| Pangle / ByteDance | Quarantine after detachment | Mediation SDK dependency |
| Mintegral / MBridge | Quarantine after detachment | Mediation SDK and network receiver |
| Vungle | Quarantine after detachment | SDK provider registration |
| Google Mobile Ads | Quarantine after detachment | Ad activity and app metadata |
| Ad-only layouts/views | Quarantine after callers are removed | Avoid dangling resource references |
| DownloadInterceptAdHelper | Split ad-only UI from entitlement logic | References both ad operation and MemberCheckResult |
| Downloader engine/workers | Keep on main | Required for download functionality |
| Player/media session/subtitles | Keep on main | Required playback functionality |
| Exact duplicate resource files | Review individually | Resource qualifiers and generated IDs can still matter |
| Duplicate Smali files | None observed in byte-identical scan | Do not infer class duplication from file names |
| Push/analytics/boot/background | Separate review | Not all are ad-only; preserve user-requested notifications and core jobs |

## Security-sensitive components — do not delete by name alone

These are review items, not confirmed threats and not automatic quarantine candidates:

- **Cleartext networking:** the manifest and network security config explicitly permit HTTP. Inventory endpoints, migrate them to HTTPS, then deny cleartext and regression-test.
- **Exported mini-app IPC:** `IpcMiniLauncherService`, `IpcMiniPSService`, and `MiniAppProtocolMainService` are exported without manifest permissions. Inspect Binder transaction authentication. If cross-app access is not required, make them non-exported; otherwise use signature permissions and caller checks.
- **External intents:** `DeepLinkHandler` accepts app deep links and HTTPS links; `LocalVideoDetailActivity` handles externally supplied media URIs. Preserve intended share/deep-link features but validate schemes, hosts, paths, MIME types, and URI grants.
- **Test activity:** `TestSpWaitActivity` is exported without an intent filter and contains test-only scheduling code. Consider marking it non-exported or excluding it from release builds.
- **Runtime hotfix:** the Application uses Tinker/TinkerLoader. Verify patch origin, signature/hash checks, HTTPS transport, and rollback before deciding whether it is required.
- **CrashGuard/native library:** keep until native behaviour is understood; it appears to install signal handling and perform an environment check, not enough to label it malicious.
- **FastCleanerProvider:** exported and syncable; confirm the complete provider contract and intended consumers before changing visibility.

The detailed security findings are in `main:audit/security-review.md`.

## Removal gate

A candidate can be marked **moved** only when:

1. All direct and reflective references are accounted for.
2. Manifest/provider/receiver/service registrations are reconciled.
3. Resource and generated identifier references are reconciled.
4. DEX assembly succeeds.
5. Retained app features pass regression tests.

## Current status

- [x] Candidate categories identified from the uploaded archive.
- [x] Main feature boundary documented.
- [x] Security-sensitive components classified for further verification.
- [ ] App source moved into a private working repository.
- [ ] Ad call sites detached from main.
- [ ] SDK code physically moved to this branch.
- [ ] DEX rebuild and runtime tests passed.
