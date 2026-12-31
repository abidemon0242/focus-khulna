# Blood experiment + lightweight PWA

This branch is an isolated experiment. The original Android source and the `main` branch are not modified.

## Current scope

- Add a minimal installable PWA shell to the existing Test Lab preview.
- Cache only the app shell for repeat/offline visits.
- Keep the existing Android source, manifest patch, and security work separate.
- Validate Blood's browser target before adding Blood runtime code.

## Blood facts verified from upstream documentation

- Upstream: https://github.com/anomalyco/blood
- Blood supports `wasm32-unknown-unknown` and documents `wasm-ld` as a linker requirement.
- The upstream `pkg/ui/web` package is a browser host adapter for `ui.App`; its documented checks are `blood check pkg/ui/web/` and `blood test pkg/ui/web/`.
- The compiler is pre-alpha. Do not claim Android or browser runtime compatibility until a real build and browser test pass.

## Build gate

The PWA shell is standard web code and can be tested independently. Blood integration is not marked complete until a pinned compiler can compile a small project to WebAssembly, its JS host can load it, and a browser test exercises a real Blood function.

## Merge gate

Do not merge this branch into `main` until:
1. The PWA manifest and service worker validate.
2. Static files return successfully from Vercel.
3. Blood source passes `blood check` and `blood test`.
4. The WebAssembly artifact loads and its smoke test passes in a browser.
5. The user-facing preview is checked on mobile Chrome.

No Android source is copied or modified in this experiment.
