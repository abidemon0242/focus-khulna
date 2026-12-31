# Blood experiment + lightweight PWA

This branch is isolated from `main`. The original Android source and existing patch artifacts remain untouched.

## Current scope

- Add an installable PWA shell to the Test Lab preview.
- Cache the small app shell for repeat/offline visits.
- Add a minimal Blood probe with a unit test.
- Validate the Blood compiler and WebAssembly target in CI.
- Keep the Android application and all existing Android patches outside this experiment.

## Blood toolchain

- Upstream: https://github.com/anomalyco/blood
- Pinned compiler: `v0.0.29`
- Compiler release archive is SHA-256 verified in CI.
- Target: `wasm32-unknown-unknown` (requires Clang and `wasm-ld`).
- The upstream `pkg/ui/web` package is a browser host adapter for `ui.App`; it is not yet wired into this minimal probe.

## PWA

The PWA shell uses a manifest, same-origin service worker, and a small static asset set. It does not download or cache the original APK. Browser storage is local to each device.

## Validation gates

1. PWA JavaScript syntax and manifest validation.
2. Blood source check and tests.
3. Blood WebAssembly build.
4. Browser execution/integration test before describing Blood functionality as active.
5. Mobile Chrome install and offline smoke test.

## Merge gate

Do not merge into `main` until all required CI checks pass and the deployed preview is verified. No Android source is copied or modified in this experiment.
