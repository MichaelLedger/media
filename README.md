# Mandarin poem recordings

The reader looks up the exact catalog poem ID in `v1/index.json`. All three 《绝句》 catalog entries point to `du-fu-jue-ju/r4`, the only published audio revision for this poem. [Audio manifest](v1/du-fu-jue-ju/r4/manifest.json)

To add recordings for an existing poem, add its ID and files together in one commit. To replace a recording, create a new revision and update the index. Readers discover revisions on use after a 15-minute cache interval.

Each manifest lists the title, dynasty and author, followed by verse clauses in reading order. Use modern simplified Chinese characters for matching, and one reviewed tone-number pinyin syllable per character. A section may also supply a same-length `spoken` string with unambiguous simplified homophones for system-voice fallback. The displayed characters remain those of the poem. Each voice has a verse file, its SHA-256, and one ascending start time in seconds per spoken character. To publish or update an explanation, include a top-level `note` object with `text`, an HTTPS `source` and its display name `sourceName`. The app displays this source behind its parental gate. Each optional explanation track includes the exact text it reads. Supported voice keys are `female` and `male`. Use plain local filenames with a single extension and publish all files before changing the index.

The 《绝句》 recordings use the Mandarin Kokoro 1.1 model, female speaker zf_001 and male speaker zm_009, at 24 kHz mono. Both voices were synthesized from explicit pronunciations, including háng in 一行 and bó in 门泊. Character timestamps come from the model’s phoneme durations. The recordings include the original plain-language explanation written for the app.

[Model and training credits](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh) · [ONNX export and speaker embeddings](https://huggingface.co/onnx-community/Kokoro-82M-v1.1-zh-ONNX/tree/6cc0f0d2ebe369a68b0df87c2b65c1af8c0ac3e3)
