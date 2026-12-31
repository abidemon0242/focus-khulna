# Narrow Android Manifest Hardening Patch

## Change applied to the patch artifact

The supplied decompiled source archive had an exported test-only activity:

`com.transsion.spwaitkiller.test.TestSpWaitActivity`

It had:
- `android:exported="true"`
- No manifest intent filter.
- A test harness implementation that manipulates queued-work scheduling.
- No references from non-test Smali classes in the uploaded archive scan.

The patch changes only this manifest attribute to:

`android:exported="false"`

That restricts explicit launches to the same application while retaining the component for same-app use.

## Artifact

The patch is delivered separately in the conversation as `MovieBox_Manifest_Hardening_Patch.zip`. It contains:
- The patched `AndroidManifest.xml`.
- A unified diff.
- Patch notes and hashes.

SHA-256:
`b7f18a7d4936eb8e92cc96218b7dfe9a298becc4c17e40bf0d7473daa3fdaea4`

## Validation

- Manifest parsed after the change.
- Exactly one component changed.
- The resulting patch ZIP passes its integrity test.
- No DEX assembly, rebuild, signing, install, or runtime tests have been performed.

## Deliberately not changed yet

- Cleartext HTTP remains enabled in the source pending endpoint migration. The code includes a dynamic video-cache proxy, cloud config, remote mini-app JavaScript assets, and cloud object-storage clients. Turning off cleartext globally without establishing endpoint support could break core features.
- The three mini-app IPC services remain exported pending inspection of Binder implementation caller checks and framework expectations.
- External deep-link/media entry points remain because they are part of expected app navigation and sharing; URI validation needs a separate code-path fix.
- Tinker hotfix and CrashGuard remain pending source and runtime verification.
- No membership, DRM, licensing, or server authorization controls were bypassed.

This is one narrow attack-surface reduction. It does not make the Android app fully secure or malware-free.
