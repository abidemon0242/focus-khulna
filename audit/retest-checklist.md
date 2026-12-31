# Retest Checklist

## Before testing

- [ ] Keep the original APK untouched.
- [ ] Keep the original decompiled project separate from the modified copy.
- [ ] Record APK hashes and build metadata.
- [ ] Confirm the test device and Android version.
- [ ] Use a test account; do not include personal credentials in logs or commits.

## Build validation

- [ ] Rebuild the decompiled project with APKTool M.
- [ ] Check for Smali/Dex assembly errors.
- [ ] Sign the test APK.
- [ ] Confirm package name and version metadata.
- [ ] Install as a separate test build where possible.
- [ ] Confirm the original app remains recoverable.

## Functional validation

- [ ] App launch and first-run flow.
- [ ] Main screens and navigation.
- [ ] Search and playback.
- [ ] Download flow and storage permissions.
- [ ] Push notification behaviour.
- [ ] External links and browser handoff.
- [ ] Background/idle behaviour.
- [ ] Rotation, resume, and process restart.
- [ ] Crash and log review.

## Network comparison

- [ ] Record baseline requests from the unmodified app.
- [ ] Record requests from the modified app.
- [ ] Separate content/media traffic from analytics, ads, push, and configuration.
- [ ] Measure idle traffic over the same time window.
- [ ] Record destination host, timing, request type, and byte count.
- [ ] Do not infer payload contents where they were not captured.

## Completion criteria

The patch is not considered validated until build checks pass, core features work, redirect tests are completed, and before/after network observations are documented.
