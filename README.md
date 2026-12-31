# Test Lab 🧪 — MovieBox Android Research

A workspace for static analysis, defensive cleanup planning, build validation, and controlled testing of the MovieBox Android application.

## Current target

| Field | Value |
|---|---|
| App label | MovieBox |
| Package | `com.community.oneroom` |
| Version | `4.0.01.0813.02` |
| Version code | `50020121` |
| Original APK size | ~52.51 MiB |
| Decompiled project archive | ~148.59 MiB |
| Decompiled source | 73,383 archive entries; 61,957 Smali files |

## Branch structure

- `main` — intended clean application line: launch, navigation, search, playback, subtitles, downloader, shared runtime, and verified configuration.
- `quarantine/unneeded-components` — reversible register for ad-only SDKs/UI, proven dead code, and safe duplicate candidates.

The quarantine branch currently contains the classification register, not moved app source files. The repository is public, so decompiled third-party application source is intentionally not uploaded.

## Workspace

- `audit/` — static findings, source inventory, and retest checklist.
- `source/` — source handling and main-branch feature boundary.
- `patches/` — previous preliminary patch record and limitations.
- `build/` — rebuild, signing, and validation notes.
- `architecture/` — branch and dependency strategy.
- `preview/` — public Vercel-hosted static Test Lab dashboard with restrictive browser security headers.

## Core safety and evidence rules

1. Static code presence is not proof of runtime execution.
2. Keep player, search, subtitles, downloader engine, storage handling, and shared runtime dependencies on the main line.
3. Do not remove shared `com.transsion` code wholesale; that namespace contains both ad integrations and core features.
4. Remove ad-only call paths only after references, resources, manifest entries, and providers are reconciled.
5. Do not bypass membership/entitlement checks, DRM, licensing, server authorization, or service-side protections as part of ad cleanup.
6. Preserve background work needed for user-requested playback, downloads, and notifications.
7. Never commit signing keys, API keys, tokens, account data, or private test logs.

## Current state

- Source archive integrity checked; initial static dependency inventory recorded.
- Ad frameworks and app-level integration points identified.
- Exact duplicate-content scan found duplicate resources/metadata, but no byte-identical Smali duplicates.
- Main feature boundary documented.
- `quarantine/unneeded-components` branch created with a candidate register.
- Actual app source files have **not** been moved between branches because the repository is public and the decompiled source is excluded.
- No rebuilt APK, DEX verification, device install, or runtime network comparison has been completed.

See [source inventory](audit/source-inventory.md), [security findings](audit/security-review.md), [security review queue](audit/security-review-queue.md), [main feature boundary](source/feature-boundary.md), and [branch strategy](architecture/branch-strategy.md).
