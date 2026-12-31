# Decompiled Source Inventory

## Input and integrity

- Archive: `MovieBox_v4.0.01.0813.zip`
- Package: `com.community.oneroom`
- App version: `4.0.01.0813.02` (version code `50020121`)
- ZIP entries: 73,383
- Smali source files: 61,957 across eight Smali roots
- ZIP integrity test: passed
- SHA-256: `343e9c20145c84416c8689a0932508dc04b1bb570fdde5a67de9bdcc0895ce93`

This is a decompiled APK project, not an original Gradle source project. No APK rebuild, DEX assembly, install, or runtime test has been completed.

## Ad-related components found

The source and manifest contain several independent ad integrations:

- Transsion ad wrapper / MBAd integration.
- Hisavana mediation and adapters.
- Pangle / ByteDance OpenAds SDK.
- Mintegral / MBridge SDK.
- Vungle Ads SDK.
- Google Mobile Ads components.

Manifest evidence includes the Google Mobile Ads `AdActivity`, a Hisavana splash activity and providers, a Vungle provider, an MBridge network receiver, a Google advertising application ID, and the advertising ID permission.

App-level integration points include:

- Startup ad-provider initialization through `IWrapperAdApi` in `StartupManager$coldBootStage$2`.
- `WrapperAdProvider` initializing the Transsion MBAd layer.
- Ad views used by the trending and profile screens.
- Ad-manager/listener references in the download-list flow.

These are static findings. Their exact runtime execution and all ad delivery paths still require tracing and testing.

## Core feature areas to retain on main

The following areas are part of ordinary app behaviour and must not be deleted merely because they share a vendor namespace:

- Home, search, movie/video detail, and navigation.
- Video player, playback state, media session, and subtitles.
- Download manager, queue/state/database, storage integration, and foreground download service.
- Shared base UI, networking, routing, persistence, and startup infrastructure.
- User/account state and permission handling required by retained features.

Notably, the `com.transsion` namespace contains both ad wrappers and core application modules. Removing the entire namespace would remove essential app behaviour.

## Download gates and restrictions

The source contains `DownloadInterceptAdHelper`, which references an ad operation type, a `MemberCheckResult`, an ad manager, and an intercept dialog. The download task provider invokes this helper.

This establishes an ad-interception path, but does not establish that every download restriction is ad-only. Membership/entitlement checks, server authorization, DRM, content licensing, and service-side limits must remain intact. The safe cleanup target is ad-only presentation and ad SDK invocation—not bypassing authorization or media protections.

## Duplicate scan

The archive contains exact byte-identical duplicate file groups among resources and metadata. No byte-identical duplicate Smali files were found in this scan.

Identical resource files are not automatically safe to delete: alternate resource folders, resource IDs, manifest references, generated metadata, and build packaging can make apparently redundant files necessary. Candidate deletions require resource-table and rebuild validation.

## Background and security-sensitive components

The manifest and code include WorkManager/job scheduling, push services, download foreground services, media-session services, telemetry/tracking components, hotfix/update services, and dynamic native loading support.

Keep background work required by downloads, playback, and user-requested notifications. Review analytics, advertising, and unsolicited startup work separately. Do not remove every thread, worker, receiver, or service by name alone.

Hotfix/dynamic-loading and external-link paths are review candidates, not proof of malware. Findings must be supported by call-path analysis and runtime evidence before labelling them threats.

## Validation still required

- Trace every ad provider, view, adapter, receiver, and startup reference.
- Remove/replace ad call sites before moving SDK classes out of main.
- Run static reference checks after each removal.
- Rebuild and assemble all DEX files.
- Verify manifest/resource consistency.
- Test launch, search, playback, subtitles, downloads, notifications, external links, and app restart.
- Compare baseline and modified network traffic in a controlled test.
