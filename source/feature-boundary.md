# Main Branch Feature Boundary

This document defines what belongs in the runnable `main` branch during the MovieBox cleanup.

## Keep on main

| Area | Keep because |
|---|---|
| App startup and navigation | Required to launch and move through the app |
| Home, search, and detail screens | Core discovery and browsing |
| Player, media session, subtitles | Core playback |
| Download manager and queue | Core download functionality for content the user is authorized to access |
| Storage and foreground download service | Required to persist and complete user-requested downloads |
| Shared networking, routing, database, and UI | Cross-feature infrastructure |
| User account and membership state | Required to preserve valid account and entitlement behaviour |

## Move to the quarantine branch only after safe detachment

- Ad-network SDK implementation packages.
- Ad-only adapters, mediation providers, ad views, ad layouts, ad campaign/configuration helpers.
- App-specific ad startup and ad-load call sites.
- Proven dead code and exact duplicates after dependency/resource/build checks.

Quarantine is reversible history, not a place to leave unresolved references. Before a component is moved out of `main`, replace or remove every caller, manifest entry, resource reference, provider, receiver, and initialization path that depends on it.

## Shared code that must not be removed wholesale

- The `com.transsion` tree: it contains both ad-related packages and core app modules such as player, search, detail, and downloader.
- Download and playback workers, coroutine/thread executors, WorkManager jobs, media services, and foreground services that support user-requested features.
- Common networking, routing, serialization, database, and AndroidX/Kotlin runtime dependencies.

## Download restrictions

An ad-only download prompt can be reviewed as an ad integration. Membership/entitlement checks, DRM, server-side authorization, content licensing, and service-side protections are separate. They must not be bypassed as part of ad cleanup. Fix or preserve legitimate download functionality without overriding those controls.

## Exit criteria for a cleaned main branch

1. No reachable ad initialization or ad-load entry point remains.
2. Removed SDK classes have no unresolved code, manifest, resource, or reflection references.
3. All required features build and launch.
4. Search, playback, subtitles, downloads, and background processing pass regression tests.
5. The before/after network comparison confirms ad traffic is gone; remaining analytics/telemetry is documented separately.
6. Build, signing, and runtime test results are recorded before the branch is called runnable or ad-free.
