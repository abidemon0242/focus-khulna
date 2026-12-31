# Branch Strategy

## Branches

- `main`: the clean application line. It should contain only retained app features, shared runtime dependencies, and verified build configuration.
- `quarantine/unneeded-components`: a reversible holding branch for ad-only SDKs, ad adapters, ad UI, proven dead code, and duplicate candidates.

## Current repository limitation

This GitHub repository is public. The decompiled MovieBox archive contains third-party application and SDK source code, so the archive and raw decompiled source have intentionally not been uploaded. The quarantine branch therefore starts as a classification/register branch, not a public dump of proprietary code.

The uploaded archive remains the working source for the local analysis. Actual source-file moves can be committed only after the repository is made private and the user confirms the source may be stored there, or after a suitable private repository is available.

## Change discipline

1. Keep the uploaded original source untouched.
2. Work on a separate modified copy.
3. Add a component to the quarantine register only after its callers and resource/manifest references are understood.
4. Detach ad-only call sites from main before removing SDK implementation files.
5. Never remove shared downloader, player, permission, membership, DRM, or entitlement code just because it appears near ad code.
6. Keep every change reversible and testable.

## Current status

- Source archive: received and ZIP integrity verified.
- Component inventory: initial static pass recorded.
- Actual source files moved between GitHub branches: not yet, because the repository is public and the source is not stored in it.
- APK rebuild and runtime validation: not yet completed.
