# tr-localization — Turkish game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Turkish (tr-TR) translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files).

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, case conversion, layout and grammar have been rewritten for Turkish: ç ğ ı İ ö ş ü in cp1254, ISO-8859-9 and CP857, the dotted/dotless i problem, text expansion, vowel harmony and suffixes in runtime-assembled text, and sen/siz register.

*İngiliz PC oyunlarını Türkçeye çeviren yamalar hazırlamak için bir kılavuz (metin İngilizce, örnekler Türkçe).*

## Contents

| File | What it covers |
|---|---|
| `tr-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Turkish letters and code pages, the Turkish I in case conversion and comparisons, adding glyphs to game fonts, text expansion and layout, line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, sen/siz register, gender, suffixes and word order in assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, register and suffix checks, what not to apply |
| `references/turkish-notes.md` | Sourced facts: TDK spelling and apostrophe rules, Microsoft/Netflix style rules, address forms, game terms, CLDR formats, code pages, keyboards |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `tr-localization/references/`.)

`source-notes/tr-as-source.md` (outside the skill folder) covers the reverse direction: what to know when a game written in Turkish is the source of a translation.

## Usage

- **Claude Code**: put the `tr-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Turkish" or "Türkçe yama yap".
- **Claude apps (claude.ai etc.)**: zip the `tr-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing community translations ("Türkçe yama"); use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_tr/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
