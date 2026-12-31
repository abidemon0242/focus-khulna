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
| Hotfix/dynamic loading | Separate security review | Static presence alone is not proof of a threat |
