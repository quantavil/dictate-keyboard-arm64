# floris-dict-keyboard — arm64 builds

Signed `arm64-v8a` APK builds of floris-dict-keyboard, an on-device dictation keyboard for
Android.

**[→ Download the latest APK](../../releases/latest)**

## How it works

No source code lives here. Every Sunday at 04:43 UTC a workflow checks for a newer
version, and if there is one, downloads the source, builds it arm64-only, signs it, and
publishes the APK here. Nothing to maintain.

Manual run: **Actions → Build arm64 release → Run workflow**.

## Notes

- Signed with a personal key — uninstall any Play Store build first, or it won't install.
- `arm64-v8a` only, ~25 MB smaller. Covers phones from roughly 2016 onward.
- Apache-2.0. Unofficial personal build.
