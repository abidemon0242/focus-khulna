# Quarantine Register — Unneeded Components

This branch is the reversible holding area for components that are confirmed to be unnecessary after dependency analysis.

## Important: source files are not uploaded here yet

The repository is public. The full decompiled MovieBox source and third-party SDK implementation files are intentionally excluded. This branch currently contains a quarantine register only; it does not yet contain moved Smali, resource, or manifest files.

## Candidate categories

### Ad-only components — high-confidence quarantine candidates after detachment

- Transsion MBAd / wrapper-ad SDK implementation and its ad-only UI/adapters.
- Hisavana mediation and its provider/ad-format adapters.
- Pangle / ByteDance OpenAds SDK.
- Mintegral / MBridge SDK.
- Vungle Ads SDK.
- Google Mobile Ads classes and ad-only manifest components.
- Ad-only resources, campaign helpers, rewarded/interstitial/native/banner layouts, and ad load entry points.

### Shared integration code — review before moving

- Startup manager code that initializes the ad provider.
- Trending/profile/download-list UI that embeds ad views.
- Download intercept helper that uses an ad operation plus a membership result.
- Manifest components and providers used by more than one subsystem.

Do not move these until every caller is detached and a replacement no-op/empty state is verified where appropriate.

### Do not quarantine as generic “unnecessary” code

- Player, media session, subtitle, search, detail, home, and navigation modules.
- Downloader engine, queue, state/database, storage, foreground download service, and required workers.
- User/account and entitlement checks.
- DRM, server-side authorization, licensing, or service protections.
- Shared networking, routing, persistence, Kotlin/AndroidX, and base UI code.
- Background workers and threads needed for user-requested playback/download tasks.

### Separate security review

Hotfix/update, dynamic native loading, external URL handling, push, telemetry, and boot/background components need individual call-path review. They are not automatically malicious or dead code.

## Removal gate

A candidate can be marked **moved** only when:

1. All direct and reflective references are accounted for.
2. Manifest/provider/receiver/service registrations are reconciled.
3. Resource and generated identifier references are reconciled.
4. DEX assembly succeeds.
5. Retained app features pass regression tests.

## Current status

- [x] Candidate categories identified from the uploaded archive.
- [x] Main feature boundary documented.
- [ ] App source moved into a private working repository.
- [ ] Ad call sites detached from main.
- [ ] SDK code physically moved to this branch.
- [ ] DEX rebuild and runtime tests passed.
