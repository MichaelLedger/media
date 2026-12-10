# Chinese poetry animation

The reader fetches `v1/index.json`. Each app catalog poem ID maps to an immutable folder `<poem-slug>/r<revision>` beneath `v1/`. Multiple editions of the same poem can point to the same folder.

The first scene contains a Spine 3.8 JSON skeleton and its PNG attachments. The manifest maps each logical asset name to its file and SHA-256. Keep the four cue names in this scene aligned with its verse order. Update the resource files in a new revision directory and publish the new index and files in one commit. Cached readers check for revisions every 15 minutes on use.

## Authoring

Shared textures, object rigs and motion clips live in `library/v1/`. Each file in `recipes/` places instances and binds clips to verse cues. Generated revisions include a self-contained Spine skeleton, used textures, touch regions and a checksum manifest. [Quick generation guide](https://github.com/MichaelLedger/ChineseCharacter/blob/main/POEM-SCENE-QUICKSTART.md)
