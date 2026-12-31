# Web Preview Security Hardening

Date: 2027-01-01
Branch: `security/hardening`

## Scope

This change reviews and hardens the files actually present in the repository's web preview:
- `preview/index.html`
- `preview/assets/app.js`
- `preview/assets/app.css`
- `preview/sw.js`
- `preview/manifest.webmanifest`
- `preview/vercel.json`
- `.github/workflows/blood-pwa.yml`

The preview is a static research dashboard and a small Blood/WebAssembly smoke test. It is **not** the MovieBox Android application or a MovieBox streaming backend.

The decompiled Android source archive and original APK are not present in this repository tree. Earlier inventory notes describe a separate uploaded archive, but its bytes are not available in the current project file search. Therefore this commit does not modify or claim to secure the Android APK.

## Changes made

### 1. Service-worker cache isolation

Before:
- The service worker cached every successful same-origin GET response.
- On activation it deleted every Cache Storage entry except its own cache, including caches potentially belonging to another application hosted on the same origin.

After:
- Only an explicit allowlist of static app-shell paths is eligible for caching.
- Query-string variants and all other same-origin requests are network-only.
- Navigations are network-first with the cached app root as an offline fallback.
- Activation deletes only older cache names beginning with `test-lab-shell-`.
- Other applications' caches on the same origin are left untouched.

### 2. GitHub Actions least privilege

Before:
- The workflow granted `contents: write` at workflow scope.
- The job pushed a generated WebAssembly artifact back to the branch.

After:
- The workflow grants `contents: read` only.
- The automatic repository write/push step has been removed.
- The checkout action remains pinned to a full commit SHA.
- The Blood compiler release remains version-pinned and SHA-256 verified before extraction.
- Compiler checks, Blood tests, WebAssembly smoke test, JavaScript syntax checks, and PWA file checks remain.

## Reviewed controls retained

- Content Security Policy denies by default and blocks inline scripts, framing, objects, and forms.
- Same-origin script/style/connect policies are retained.
- `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, a restrictive `Permissions-Policy`, COOP/CORP, and HSTS are configured.
- The current preview has no account system, server API, or user-upload endpoint in the reviewed files.
- The client-side checklist stores only local browser state; it is not an authentication or authorization mechanism.

## Verification status

The branch changes have been committed. The GitHub Actions workflow must complete on this branch before these edits can be called CI-verified. Browser-level offline, cache-isolation, and deployment-header tests are still required.

## Android application findings still open

The separate static Android review previously identified these areas requiring source-level remediation and runtime verification:
1. Permissive cleartext HTTP configuration.
2. Exported Binder services without an identified manifest permission; Binder caller validation is unverified.
3. Exported deep-link and media-intent handlers requiring strict URI, host, MIME, grant, and extras validation.
4. An exported test-only activity.
5. Broad permissions requiring a feature-to-permission map.
6. Advertising ID and attribution declarations.
7. Tinker hotfix provenance, signature/hash validation, HTTPS transport, and rollback behaviour.
8. Exported provider contract and caller requirements.
9. Native CrashGuard behaviour requiring deeper native review.

These are not fixed by the web-preview changes. Removing or disabling them blindly could break core playback, downloads, notifications, or app startup. They require the actual APK/decompiled source bytes, dependency/reference analysis, a reproducible rebuild, and device/network regression tests.

## Security statement

This is a scoped hardening change, not a certification. No claim is made that every vulnerability in the Android application or all possible runtime paths has been eliminated.
