# Patch Register

## Preliminary patch — ad and redirect reduction

A separate modified-source archive was prepared with these intended changes:

- Bypass selected Transsion ad SDK initialization.
- Return a failure state for one H5 ad request path.
- Disable selected Transsion ad-plan/configuration paths.
- Disable a selected Transsion ad-click handler path.
- Suppress one generic external activity launch in the push-click fallback.
- Deny cleartext HTTP at the manifest and network-security configuration level.
- Remove the Google advertising ID permission.
- Add metadata to disable selected Firebase Analytics and Performance collection.

## Validation state

**Not yet validated.** No rebuilt APK, DEX verification, emulator test, device installation, or runtime network comparison has been completed.

## Known limitations

- Third-party ad SDK code remains in the project.
- Other independent ad, analytics, telemetry, or network paths may remain.
- The selected push change may prevent some notification links from opening externally.
- Disabling cleartext traffic may break endpoints that still depend on HTTP.
- The patch is not proof that all ads, redirects, or tracking have been removed.

Review each change against the original source before using the result.


## Narrow manifest hardening patch

A separately delivered patch artifact changes the test-only `TestSpWaitActivity` from exported to non-exported. It has passed XML parsing and ZIP integrity checks but has not been rebuilt into an APK or runtime tested. See [patch notes](manifest-hardening.md).
