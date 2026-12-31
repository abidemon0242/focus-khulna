# Source Handling

The original and modified decompiled projects must remain separate.

Suggested local layout after the repository is private:

```text
original-source/
  MovieBox decompiled project
modified-source/
  patched decompiled project
```

The repository is currently public, so the large decompiled source archive is intentionally excluded. Decompilation can expose proprietary application code, embedded configuration, endpoint details, and other material that should not be published casually.

Do not commit:
- Original APKs or complete decompiled source while the repository is public.
- Signing keys, API keys, access tokens, account data, or private logs.
- Personal information collected during testing.

The source archive previously prepared is a decompiled project archive, not an installable APK.
