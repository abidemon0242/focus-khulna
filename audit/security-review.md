# Android App Security Review

## Scope and confidence

Target: MovieBox `com.community.oneroom`, version `4.0.01.0813.02`, version code `50020121`.

This is a static review of the uploaded decompiled archive: manifest, network security configuration, and selected application classes. It is not a malware verdict or a runtime penetration test. A declaration or class reference shows capability or code presence; it does not prove that the behaviour runs in normal use.

**Conclusion:** several security-sensitive surfaces deserve remediation and testing. No malicious payload or confirmed data-exfiltration path is established by this review.

## High-priority findings

### 1. Cleartext HTTP is explicitly permitted

Evidence:
- The application manifest sets `android:usesCleartextTraffic="true"`.
- `res/xml/network_security_config.xml` sets `base-config cleartextTrafficPermitted="true"`.
- The network config has a domain entry for `aoneroom.com`, but it does not override the permissive base configuration.
- The system certificate store is used as a trust anchor; `overridePins="true"` is set.

Risk: any code path that uses HTTP can send traffic without TLS protection. This increases exposure to interception or modification on untrusted networks.

Recommended remediation:
1. Inventory actual HTTP endpoints in app code, SDKs, and remote configuration.
2. Move supported endpoints to HTTPS.
3. Set the manifest cleartext flag and network-security base config to false.
4. Test login, search, content metadata, playback, subtitles, and downloads after the change.
5. Do not claim this is fixed until network captures confirm no required cleartext endpoint remains.

The debug-overrides section also trusts user-installed certificates. The manifest does not set `android:debuggable="true"`; debug overrides are intended for debuggable builds and are not evidence that production accepts user CAs.

### 2. Exported IPC services have no manifest permission

The manifest declares these services exported without an `android:permission`:
- `com.cloud.tmc.miniapp.ipc.IpcMiniLauncherService`
- `com.cloud.tmc.miniapp.ipc.IpcMiniPSService`
- `com.cloud.tmc.component_api_ps.ipc.service.MiniAppProtocolMainService`

The first two services return Binder implementations from `onBind`. The service wrappers do not perform caller checks themselves. Binder implementation classes still need inspection for UID/package/signature validation.

Risk: other installed applications may be able to bind to exported IPC entry points if their Binder methods do not authenticate callers.

Recommended remediation:
- Check each Binder transaction for calling UID, package identity, and required permission.
- If cross-application access is not required, make the service non-exported.
- Otherwise protect it with an appropriate signature-level permission and validate every sensitive operation.
- Retest the mini-app framework after changing the boundary.

### 3. External deep-link and media intents are broad input surfaces

Evidence:
- `DeepLinkHandler` is exported and browsable for the app's custom `oneroom` scheme and multiple HTTPS hosts.
- `LocalVideoDetailActivity` is exported and accepts `SEND` video intents plus `VIEW` intents for `file`, `content`, `http`, and `https` schemes.
- The deep-link activity forwards the received intent to the push-click handler when present.

Risk: externally supplied URIs and intent extras can trigger app navigation or media handling. The declared schemes and hosts provide some filtering, but the handler must still validate paths, hosts, MIME types, URI grants, and extras before use. Unintended browser handoff should be traced separately.

Recommended remediation:
- Allow only the app's expected schemes, hosts, paths, and action types.
- Reject unexpected schemes such as `javascript:` and arbitrary `intent:` URIs.
- For shared `content://` media, enforce URI-grant and MIME checks; avoid trusting raw file paths from callers.
- Keep user-initiated links, but prevent unsolicited external launches.

### 4. A test-only activity is exported

The manifest declares `com.transsion.spwaitkiller.test.TestSpWaitActivity` with `android:exported="true"` and no intent filter. Its class contains a test harness that manipulates queued-work scheduling and waits on background threads.

Recommended remediation: if no external QA harness must launch it, set it non-exported or remove it from the release build. Internal app calls can still use a non-exported activity.

## Other security-sensitive areas

### Broad permissions

The manifest declares permissions for location, camera, microphone, calendar read/write, overlay windows, system settings modification, package installation requests, boot reception, account/sync access, battery-optimization exemption, notification policy, and other system capabilities.

These declarations are not proof that each permission is requested or used. Build a feature-to-permission map and remove only permissions with no retained feature dependency. Ask only at the point a user invokes the feature that needs a runtime permission.

### Advertising identifiers

The manifest declares:
- `com.google.android.gms.permission.AD_ID`
- `android.permission.ACCESS_ADSERVICES_AD_ID`
- `android.permission.ACCESS_ADSERVICES_ATTRIBUTION`

These are advertising/attribution identifiers and should be candidates for removal as part of the ad/privacy cleanup, after checking retained SDK references.

### Runtime hotfix framework

Evidence:
- The app Application class extends `com.tencent.tinker.loader.app.TinkerApplication`.
- It configures `com.tencent.tinker.loader.TinkerLoader`.
- `SubRoomAppLike` initializes Tinker and calls its hotfix-configuration path.

This confirms a runtime patch framework is integrated. It does not by itself prove that an untrusted patch is downloaded or installed.

Required review:
- Identify the patch source and transport.
- Verify patch signatures and hashes before installation.
- Confirm HTTPS certificate validation and rollback behaviour.
- Determine whether remote hotfix delivery is required for the retained app.

### Native CrashGuard

`SubRoomAppLike.onCreate` invokes `CrashGuard`. The class loads `libor_signal.so`, runs a native environment check, and installs native signal handling. The library strings examined were consistent with JNI/NDK signal code; this limited strings review cannot establish all native behaviour.

Do not remove this component merely because it performs an environment check. Review its native implementation and data effects before classifying it as unnecessary or harmful.

### Exported provider

`com.transsion.al.ka.FastCleanerProvider` is exported and syncable without a manifest permission. Several CRUD methods appear to be no-op implementations, but the complete provider contract and its consumers should be verified before changing its export state.

## Positive controls observed

- The application sets `android:allowBackup="false"`.
- Some exported system services use Android system binding permissions, such as `BIND_JOB_SERVICE` and account/sync permissions.
- The network config uses the system certificate store rather than a custom all-trusting certificate manager in the reviewed XML.

## Safe remediation order

1. Trace and close exported IPC boundaries after authenticating each Binder implementation.
2. Validate deep-link and media intent inputs; preserve expected user-initiated actions.
3. Inventory HTTP use, migrate endpoints, then deny cleartext traffic.
4. Remove advertising identifiers and ad-only SDK call sites.
5. Reduce permissions using a retained-feature dependency map.
6. Audit Tinker patch origin, integrity checks, and rollback.
7. Rebuild, verify every DEX file, install as a separate test app, and regression-test launch, search, playback, subtitles, downloads, notifications, deep links, and background work.
8. Compare network traffic before and after.

## Not yet done

- No runtime network capture.
- No Binder fuzzing or cross-app IPC test.
- No deep-link fuzzing.
- No native-library reverse engineering beyond a limited strings inspection.
- No patched APK rebuild, signature verification, or device regression test.

Until those tests are complete, the app must not be described as fully secure, malware-free, or fully ad-free.
