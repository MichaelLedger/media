# Mandarin practice pronunciations

Each published WAV contains an adult female Qwen3-TTS pronunciation. The app selects it by tone-marked pinyin so homophones can share a recording. Contextual pronunciation overrides take precedence.

- [Published recordings](v1/index.json)
- [Coverage of the bundled practice corpus](v1/coverage.json)
- [Known readings using the on-device female voice after a generation or pronunciation-check failure](v1/system-fallback.tsv)
- [Glyphs skipped because a Mandarin reading could not be verified](v1/unresolved-readings.tsv)

The gap audit covers 12,122 distinct glyphs from the bundled practice corpus, including script and orthographic variants. The TSV also identifies gaps found only in the bundled stroke catalog. A missing or unavailable recording for a known pronunciation uses on-device speech. No system-voice WAVs are stored here.

The [character lookup](v1/readings.json) uses the first reading in [pinyin-data](https://github.com/mozillazg/pinyin-data/blob/056e333e26926c3f532519264ec32a6c71aafed2/pinyin.txt). See its [MIT license](pinyin-data-LICENSE.txt).

All recordings are 24 kHz mono PCM16 WAVs. File paths use `v1/female/<SHA-256>.wav`, where the filename hashes the NFC-normalized UTF-8 lookup key.
