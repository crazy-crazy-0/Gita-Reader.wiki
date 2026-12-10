# Gita Reader

An offline Bhagavad Gita reader for Android, in Kotlin and Jetpack Compose. Every verse,
translation, commentary and Sanskrit recitation is bundled on the device — the app has no
network permission at all.

> **Read in three languages.** Switching language changes the interface, the chapter names
> and summaries, the list of commentators, the verse translation and the commentary — all at
> once. The Sanskrit shloka and its recitation stay the same, because they are the verse
> itself, not a translation of it.

## What is in the app

| | |
|---|---|
| Chapters | 18 |
| Verses | 701 (the canonical 700 plus the 13.1 recension) |
| Commentators | 22 from the source dataset |
| Languages | English, Hindi, Odia |
| Recitations | 701 Sanskrit recordings, ~116 MB, fully offline |
| Minimum Android | 8.0 (API 24) |

Coverage is uneven by design, because the source data is uneven:

| Language | Verse translations | Commentary |
|---|---|---|
| English | 9 versions | 2 |
| Hindi | 3 versions | 2 |
| Odia | 1 version (machine translated) | none |
| Sanskrit | — | 10 classical commentaries, shown in every language |

## Pages

- **[Architecture](Architecture)** — MVVM and unidirectional data flow, the dependency graph, why there is no Hilt or Room.
- **[Data and assets](Data-and-Assets)** — asset layout, the chapter JSON schema, the version registry, the 719-vs-700 numbering rule.
- **[Recitation audio](Recitation-Audio)** — where the recordings come from, licensing, why they are not committed, playback rules.
- **[Build and release](Build-and-Release)** — pinned toolchain, local build, the CI workflow, signing and versioning.
- **[Data quality](Data-Quality)** — OCR damage in the English source, the Odia caveat, known edge cases.
- **[Contributing](Contributing)** — adding a language or a commentator, regenerating the Odia layer.

## Installing

Every push to `main` builds an APK and publishes it as a release. Take the newest from the
[releases page](https://github.com/crazy-crazy-0/Gita-Reader/releases), copy it to your phone,
and allow installs from unknown sources.

These are debug-signed builds: they install and run normally, but they are not signed for
store distribution.

## Source and licences

- Text, translations and commentaries: [vedicscriptures/bhagavad-gita](https://github.com/vedicscriptures/bhagavad-gita) (MIT). Each translator and commentator retains their rights.
- Recitations: [gita/gita](https://github.com/gita/gita) (Unlicense). The reciter is not named in that repository, so confirm provenance before any commercial release.
- App code: this repository.
