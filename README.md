# Test Lab 🧪 — MovieBox Android Research

A workspace for static analysis, defensive modification, build validation, and controlled testing of the MovieBox Android application.

## Current target

| Field | Value |
|---|---|
| App label | MovieBox |
| Package | `com.community.oneroom` |
| Version | `4.0.01.0813.02` |
| Version code | `50020121` |
| Original APK size | ~52.51 MiB |
| Decompiled project archive | ~148.59 MiB |
| Android minimum / target | Android 6.0 / Android 15 |

## Workspace

- `audit/` — static findings, permissions, endpoints, and retest checklist.
- `source/` — handling guidance for original and modified decompiled source.
- `patches/` — record of defensive changes and known limitations.
- `build/` — build, signing, and validation notes.

## Safety and evidence rules

1. Static code presence is not proof that a feature executes at runtime.
2. Do not claim that all ads, tracking, redirects, or risks are removed without testing.
3. Preserve an untouched original APK and source archive outside the working copy.
4. Never commit signing keys, API keys, personal data, or account tokens.
5. Do not install a rebuilt APK over the original until it has been validated separately.
6. This repository currently contains workspace documentation, not the proprietary decompiled application source.

## Current state

- Initial static review completed.
- A preliminary ad/redirect-reduction patch was prepared in a separate modified-source archive.
- APK rebuild, DEX verification, installation, and runtime network testing have **not** been completed.
- The source archive is intentionally not stored here while this repository is public.

## Next validation priorities

1. Move this repository to private visibility before adding app source.
2. Import the original and modified source into separate directories.
3. Review the patch against the exact source and preserve all unrelated app behaviour.
4. Build and sign a test APK.
5. Test launch, playback, downloads, push handling, external links, background network use, and crashes.
6. Compare network activity before and after the patch.

See the documents under `audit/`, `source/`, `patches/`, and `build/` before continuing.
