# Chinese poetry authors

The [author index](v1/index.json) maps each supported simplified or traditional author name to a profile directory. Each directory contains a biography and source credits in `manifest.json` and a JPEG portrait in `portrait.jpg`.

To correct an introduction, edit the `profile.text` field in the author's manifest. Keep the biography source and portrait credit current. If you replace the JPEG, first update its SHA-256 in the manifest.

Run `shasum -a 256 v1/dufu/r1/manifest.json` for Du Fu, or substitute the edited author's path. Put the resulting digest in `v1/index.json` under the corresponding directory key, such as `dufu/r1`. Commit and push the changed files together. The app checks the index on first use in each session and reuses it for up to 15 minutes. When a refresh fails, it can display the previously cached profile.
