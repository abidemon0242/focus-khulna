# Web Preview

The MovieBox Test Lab dashboard is a static website in this directory.

## Live deployment

Public Vercel project: https://moviebox-test-lab.vercel.app

Vercel project: `moviebox-test-lab`  
Git repository: `abidemon0242/focus-khulna`  
Production branch: `main`  
Project root: `preview/`

Changes pushed to `main` automatically trigger a new deployment. The dashboard is intentionally static and has no API routes, server-side data store, login form, or third-party analytics.

## Security controls

- Content Security Policy blocks external scripts, styles, frames, network connections, objects, media, and workers.
- JavaScript and CSS are loaded only from this site.
- The checklist is stored locally in the visitor's browser using localStorage; checklist contents are not uploaded.
- Referrer, MIME-sniffing, framing, browser-permission, and cross-origin isolation headers are set in `vercel.json`.
- No secrets, tokens, test credentials, or decompiled app source are included in the preview directory.

## Scope

The dashboard tracks research status and a browser-local test checklist. It does not execute or emulate the Android application. APK behaviour must be validated on Android.
