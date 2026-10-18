# floris-dict-keyboard

Signed **arm64-v8a** APK builds of [Dictate](https://github.com/DevEmperor/DictateKeyboard), an
on-device dictation keyboard for Android. No source lives here — the builds come straight from
upstream releases.

**[→ Download the latest APK](../../releases/latest)**

## How it works

Every Sunday at 04:43 UTC the workflow checks for a new upstream release and, if one exists,
builds, signs and publishes it. Manual run: **Actions → Build arm64 release → Run workflow**.

```mermaid
flowchart TD
    T(["Sunday 04:43 UTC<br/>or manual run"]) --> C{"Upstream tag<br/>already released here?"}
    C -->|yes| S["Skip — nothing to do"]
    C -->|no| A["Clone upstream at the tag"]
    A --> B["Fetch sherpa-onnx native libs"]
    B --> D{"Bergamot lib cached?"}
    D -->|no| E["Compile libdictate_bergamot.so<br/>(Mozilla sources, arm64-v8a)"]
    D -->|yes| F["Pin abiFilters to arm64-v8a"]
    E --> F
    F --> G["Build + sign the APK"]
    G --> H{"Signed and only<br/>lib/arm64-v8a?"}
    H -->|no| X["Fail the run"]
    H -->|yes| P["Publish the release"]
```

## Notes

- `arm64-v8a` only — ~25 MB smaller than upstream's multi-ABI build; covers phones from roughly 2016 onward.
- Releases are signed with a stable key, so newer versions install straight over older ones.
- License: Apache-2.0, same as upstream.

---
<sub>Upstream: [DevEmperor/DictateKeyboard](https://github.com/DevEmperor/DictateKeyboard) · built weekly by GitHub Actions</sub>
