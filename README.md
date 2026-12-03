# ReHoMM4 translations

Translations of Heroes of Might and Magic IV for ReHoMM4, the native port for Mac, Linux,
iPhone, iPad, Android and the Switch. Players pick a language from the list in the game's main
menu. The app then downloads that language's pack from this repository's latest release and applies
it to their own GOG copy of the game.

The translations are managed here, apart from the game's code, and reach players **only through a
release**. Commits change nothing for them. At every start the apps read the latest release's
`languages.json`, and they take a new pack when a release changes it.

| Language | Code | Code page | State |
|---|---|---|---|
| Українська (Ukrainian) | `uk` | Windows-1251 | interface, campaigns (with The Gathering Storm), single scenarios, voice-over of the original campaigns |
| Русский (Russian) | `ru` | Windows-1251 | Buka's localization, from a Russification folder for the English GOG game (`Data/new.h4r`, `Maps/RUS`) |

The Ukrainian translation was taken from [HoMM4Deadware](https://github.com/LeoDeadware/HoMM4Deadware).

## The Windows game (without ReHoMM4)

The original Windows game from GOG (Heroes IV Complete 3.0, English) can be played in a translation
too: download `<code>-windows.zip` (for Ukrainian, `uk-windows.zip`) from the
[latest release](https://github.com/evilHazzarD/ReHoMM4-translations/releases/latest) and unzip it
into the game folder (the one with `heroes4.exe`), replacing the files. Nothing of the game is
changed: the translation is a separate archive, `Data/new.h4r`, which the game reads last, and the
translated maps go into `maps/`. Deleting `Data/new.h4r` brings the English text back. The zip's
`WINDOWS.txt` tells the player the same, step by step (`tools/windows.py` makes the zip;
`release.sh` adds it for each language that has `languages/<code>/WINDOWS.txt`).

Want to add your language? [TRANSLATING.md](TRANSLATING.md) walks through the whole path, from
creating the files to the release. A language GOG sells the game in (an official translation) needs
no translating at all: see [Official translations](TRANSLATING.md#official-translations).

## Translating with an AI agent (Claude, Codex, others)

**Which languages are possible.** Heroes IV writes one byte per character in a single Windows code
page, so a language works if its alphabet fits one:

- `cp1250`: Czech, Polish, Slovak, Hungarian, Slovenian, Croatian, Romanian, Albanian
- `cp1251`: Ukrainian (done), Russian (done), Belarusian, Bulgarian, Serbian (Cyrillic), Macedonian
- `cp1252`: French, German, Spanish, Italian, Portuguese, Dutch, Swedish, Danish, Norwegian, Finnish, Icelandic
- `cp1253`: Greek
- `cp1254`: Turkish
- `cp1257`: Lithuanian, Latvian, Estonian

Chinese, Japanese, Korean, Arabic, Hebrew, Thai and others cannot be done this way. A language GOG
sells the game in needs no translating (see [Official translations](TRANSLATING.md#official-translations)).

**A prompt to give the agent** (fill in the language, its code and the path to your GOG game):

```
Goal: add the <LANGUAGE> translation of Heroes of Might and Magic IV to ReHoMM4.
Repo: https://github.com/evilHazzarD/ReHoMM4-translations (clone it, work on a branch).
Read README.md and TRANSLATING.md fully first, and follow them exactly.

1. Check the language fits a single-byte Windows code page (cp1250/1251/1252/1253/1254/1257).
   If it does not, stop and tell me.
2. Create it: python3 tools/new_language.py <code> <codepage> "<native name>" "<English name>".
3. My legal GOG copy of Heroes IV Complete 3.0 (English) is at <GAME DIR>. Run tools/prepare.py
   as TRANSLATING.md says, so the English text is restored into build/ (ignored by git).
   Never commit game text: entries are keyed by SHA-1 prefixes only.
4. Write languages/<code>/GLOSSARY.md first (heroes, creatures, spells, towns, skills) and use it
   everywhere. Then translate the catalogs in batches and merge each with
   python3 tools/set_text.py <code> <catalog> <batch.json>. An empty entry keeps the English.
5. Keep placeholders and %keywords exactly as in the English, never glued to letters. Stay inside
   the code page (no emoji or foreign letters; use `replace` in language.json for typographic
   characters it lacks). Keep texts short enough for buttons and dialogs.
6. Run python3 tools/check.py until it passes. Commit in small steps and open a pull request.
   Do not make a release: a maintainer builds it from their own copy of the game.
Report: which catalogs are done, the check result, and open questions about terms.
```

Tips: split the work by catalog or campaign (one agent or chat per batch) and let the first one write
`GLOSSARY.md` for the others; have a second agent review for consistency and for lines too long for
the interface. To try the result in an app: `H4_TRANSLATIONS_DIR=<this checkout> platforms/build.sh <platform>`
in ReHoMM4.

## What is here, and what is not

```
languages/<code>/
  language.json       name, code page, options (tools/lang.py documents every field);
                      an official translation has only this file
  text/*.json         the translation: one file per campaign or interface table
  voice/clips.json    the campaign narration, line by line (for a recorded voice-over)
  voice/raw/*.mp3     the recordings, one per clip
  GLOSSARY.md         how names and terms are translated
tools/                building, checking and releasing (Python 3; the fonts need macOS)
```

The repository carries **no game text**. Every entry names its English original by a key, the first
12 hex digits of the SHA-1 of the English text. `tools/prepare.py` puts the English back from your
own copy of the game, in `build/` (ignored by git). The recorded voice-over
(`languages/<code>/voice/raw/*.mp3`) is the translators' own and is committed.

## Releases

`tools/release.sh <version> <game dir> [<code>...]` makes the GitHub release `<version>` (tagged as given, e.g. `0.1`), for every
language or only those named (the others keep their packs from earlier releases). A pack is made from
the game, so a release is built on a maintainer's Mac, from their own GOG copy. The release
carries:

| File | What |
|---|---|
| `languages.json` | the list the apps read: each language's name, restart note, pack address, size and SHA-256 |
| `<code>.h4p` | the language pack: a delta of the game's archives that the app applies in place |
| `<code>-windows.zip` | the same translation for the Windows GOG game, to unzip into the game folder |

The source of a release is GitHub's own archive of its tag ("Source code").

Every push is checked by `tools/check.py` (the `check` workflow). It validates `language.json`,
checks that the entries match the reference translation, that every text fits the code page, and
that no `%keyword` is glued to letters.

## In ReHoMM4

ReHoMM4 does not include this repository: its apps get the translations only from the releases
here. Their builds start with the latest release's list and check for a newer one at every start;
the Mac DMG installer downloads the packs while it installs the game.
`H4_TRANSLATIONS_DIR=<this checkout> platforms/build.sh <platform>` in ReHoMM4 builds the packs
from a checkout into the app, for testing a translation before it is released.

## License

MIT ([LICENSE](LICENSE)). The Ukrainian translation and the tools started in
[HoMM4Deadware](https://github.com/LeoDeadware/HoMM4Deadware) (MIT, LeoDeadware).
