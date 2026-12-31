# Security Review Queue

This is a static-review queue, not a malware verdict. The presence of a permission, component, endpoint, or SDK does not prove that it is misused or executes at runtime.

## Higher-priority verification

### Network transport

- The original network security configuration sets `cleartextTrafficPermitted="true"`.
- Identify every endpoint that still uses HTTP before changing this setting.
- Prefer HTTPS and verified system trust anchors; test the actual login, search, playback, subtitle, and download endpoints afterward.

### External navigation and redirects

- The manifest declares browser-visible HTTP/HTTPS intents.
- Static code also contains external activity-launch paths.
- Trace the source URL, redirect chain, and caller for each path.
- Keep user-initiated links; prevent unexpected automatic navigation and reject invalid schemes/hosts.

### Sensitive manifest capabilities

The manifest declares capabilities including location, camera, microphone, calendar read/write, account/sync, overlay, write-settings, package-install request, boot reception, and battery-optimization exemption.

For each capability:
1. Identify the feature that needs it.
2. Verify runtime permission timing and user-facing purpose.
3. Remove it only if no retained feature requires it.
4. Test the affected feature after removal.

### Dynamic update and native loading

- Tinker hotfix/update services are present.
- A native loading service is declared in a separate process.
- Trace the code source, signature/hash validation, update origin, and loading lifecycle before deciding whether either component is required or trustworthy.

### Background and telemetry

- WorkManager, job services, push services, an Athena tracking service, and media/download foreground services are present.
- Preserve background work required for user-requested downloads, media playback, and notifications.
- Review analytics/telemetry collection and startup scheduling independently from core workers.

## Ad/privacy clean-up

- Advertising ID and ad-attribution permissions/metadata are present.
- Multiple ad providers and app-level ad wrappers were identified.
- Remove ad-only SDK initialization and invocations after caller/resource/manifest references are accounted for.
- Measure outbound traffic before and after modification; static SDK removal alone does not prove that all ad or telemetry traffic has stopped.

## Do not label as a threat based on names alone

`CrashGuard`, WorkManager, Tinker, push, media services, coroutine/thread executors, and downloader workers require contextual review. Keep the parts used by core features unless evidence demonstrates they are unused or unsafe.

## Required evidence

- Call path and initiating event.
- Exact manifest declaration or code location.
- Whether the component executes in the test scenario.
- Network destination and request metadata where observable.
- Impact of disabling it on retained app functions.
- Rebuild and device regression result.
