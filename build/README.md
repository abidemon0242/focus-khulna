# Build and Signing

The current modified-source archive is not an APK. It must be imported and rebuilt with APKTool M.

## Required checks

1. Rebuild the decompiled project.
2. Resolve any Smali assembly or resource compilation errors.
3. Sign the rebuilt APK.
4. Verify package metadata and installation.
5. Test on a non-critical device/profile.
6. Keep the original APK available for rollback.

A rebuilt APK signed with a different certificate normally cannot update the installed original app in place. Do not uninstall or overwrite the original until the test build has been validated and app data has been backed up where appropriate.

Record tool versions, build output, signing method, APK hash, installation result, and test results here.
