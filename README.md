# Mandarin poem recordings

The reader looks up the exact catalog poem ID in `v1/index.json`. Point each edition at an immutable directory, for example `du-fu-jue-ju/r1`. To add recordings for an existing poem, add its ID and files together in one commit. To replace a recording, create a new revision and update the index. Readers discover revisions on use after a 15-minute cache interval.

Each manifest lists the title, dynasty and author, followed by verse clauses in reading order. Use modern simplified Chinese characters for matching, and one reviewed tone-number pinyin syllable per character. A section may also supply a same-length `spoken` string with unambiguous simplified homophones for system-voice fallback. The displayed characters remain those of the poem. Each voice has a verse file, its SHA-256, and one ascending start time in seconds per spoken character. Optional explanation audio includes the exact text it reads. Supported voice keys are `female` and `male`. Use plain local filenames with a single extension and publish all files before changing the index.

The first recordings use the Mandarin Kokoro 1.1 model, female speaker zf_001 and male speaker zm_009, at 24 kHz mono. Both voices were synthesized from explicit pronunciations, including háng in 一行 and bó in 门泊. Character timestamps come from the model’s phoneme durations. The recordings include the original plain-language explanation written for the app.

[Model and training credits](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh) · [ONNX export and speaker embeddings](https://huggingface.co/onnx-community/Kokoro-82M-v1.1-zh-ONNX/tree/6cc0f0d2ebe369a68b0df87c2b65c1af8c0ac3e3)
