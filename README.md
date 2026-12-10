# Chinese poetry animation

Browse [shared images](shared/images), [object rigs and reusable clips](library/v1/objects.json), and [poem recipes](recipes). A recipe selects images, placements, motions and verse cues. Each generated revision contains its own Spine skeleton, scene cues and checksum manifest.

The current [scene index](v1/scene-index.json) maps exact app catalog IDs to revision directories under `v1/`. In a manifest, `"location": "shared-images"` resolves the filename against the branch-wide `shared/images/` directory. A file entry without a location resolves in the revision directory. Keep shared image names descriptive and immutable, for example `river-boat-woven-canopy-tan-sail-watercolor-v1.png`. Use a new name for an edited image.

The [legacy index](v1/index.json) and published r1/r2 bundles support readers that load images from individual poem folders. Publish new shared-image scenes through the scene index. [Quick generation guide](https://github.com/MichaelLedger/ChineseCharacter/blob/main/POEM-SCENE-QUICKSTART.md)
