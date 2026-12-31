# Initial Static Review

## Scope

This is a preliminary review of a decompiled MovieBox project. It is based on the manifest, resources, and Smali code inspected so far. It is not a runtime malware verdict.

## App identity

- Package: `com.community.oneroom`
- Version: `4.0.01.0813.02`
- Version code: `50020121`
- Original APK: approximately 52.51 MiB
- Decompiled archive: approximately 148.59 MiB
- Decompiled project: approximately 73,383 archive entries and 8 DEX/Smali sets

## Observations

- The manifest declares network, storage/media, location, camera, microphone, calendar, account/sync, notification, overlay, package-installation, boot, and power-management capabilities.
- The presence of a permission does not prove that the app requests it at runtime or that a related feature is active.
- The project contains Firebase messaging/analytics, WorkManager, download-related components, push components, and multiple advertising SDK components.
- Static code includes ad initialization/configuration paths and URL-opening handlers that can launch an external browser through an Android view intent.
- A push-click fallback also contains an external activity-launch path.
- The original network security configuration allowed cleartext HTTP traffic.
- Tracking/ad-related SDK names and endpoint strings were found. The actual payloads, recipients, and runtime frequency have not yet been measured.
- A boot receiver was present; the inspected receiver implementation appeared empty. This does not establish that every other background component is inactive.
- WorkManager, job/alarm scheduling, push, download, and preload-related code exists. Runtime execution remains unverified.

## Interpretation limits

- Keyword matches are leads, not proof of execution.
- Manifest declarations are capabilities, not proof of misuse.
- Endpoint strings do not establish what information is transmitted.
- Static review alone cannot prove malware, data theft, complete ad removal, or that redirects are eliminated.

## Required follow-up

- Trace actual call paths for each network and browser-launch path.
- Inspect runtime network requests using a controlled test environment.
- Compare idle network activity with the app stopped, backgrounded, and actively used.
- Validate the app's key functions after any patch.
