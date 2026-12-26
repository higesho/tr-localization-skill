---
name: tr-localization
description: Step-by-step guide for building Turkish (Türkçe, tr-TR) translation patches for English PC games. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, Turkish encodings (cp1254, ISO-8859-9, CP857) and glyphs, the dotted/dotless i problem in case conversion and comparisons, text expansion and layout, Turkish grammar in runtime-assembled text (vowel harmony, case suffixes and apostrophes on inserted names and numbers, verb-final word order), sen/siz register, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into Turkish", "make a Turkish patch", "Türkçe yama yap", "oyunu Türkçeye çevir", "Türkçe yerelleştirme", "fix a bug in the Turkish patch".
---

# Turkish Game Localization Patch Skill

A guide for turning English PC games into Turkish with a patch. It was derived from a skill written after localizing about 250 games into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, while encoding, fonts, case conversion, layout and grammar were rewritten for Turkish. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar, e.g. Noto). Include the license text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Reassign keys from letters of the translated label, unique within each menu; never use ç ğ ı İ ö ş ü, and avoid I (it types ı on Turkish Q keyboards). Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Get the four i's right.** i ↔ İ and ı ↔ I. Find every case conversion the game applies to text (toupper, `& 0xDF`, tables) and make it Turkish-aware or write the capitals into the translation. In your own code, compare identifiers ordinally, never with the current culture.
8. **Inflect inserted text correctly.** Case suffixes follow the inserted word's last vowel and consonant (Ankara'ya, İzmir'e, 3'te). Rephrase templates so variables need no suffix, store inflected forms for closed sets, or resolve suffix tokens at draw time. Never leave a fixed suffix on a variable.
9. **Treat text expansion as a first-class problem.** Turkish runs up to ~30% longer than English, short labels far more, and single words can be long. Give the translator per-string limits, detect overflow automatically, and prefer relocating strings over truncating them.
10. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
11. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x041F Turkish). Test code and missing VERSIONINFO invite antivirus false positives.
12. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
13. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
14. **Ask before downloading** fonts, mods, packages or any other external files.
15. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
16. **Write the Turkish the target culture actually uses.** Turkish players get their own vocabulary, address forms (sen, siz, Bey/Hanım, Majesteleri) and conventions (TDK spelling, apostrophes, %50, 1.234,5). Pick sen or siz deliberately per character and for player-directed text, and never mix them within one speaker or menu. Characters keep the gender the original gives them; keep one string per player gender where Turkish uses a gendered word (abi/abla, lordum/leydim). Do not flatten sentences into neutral wording or adopt inclusive-language forms as a default.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, case, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, Turkish I, line breaking, text expansion | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, register, suffixes in assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, glossary) | [references/review.md](references/review.md) |
| Sourced facts: spelling, UI conventions, game terms, locale formats, code pages, keyboards, subtitles | [references/turkish-notes.md](references/turkish-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for existing official or community Turkish translations ("Türkçe yama"). Use them for terminology only, and respect their licenses.
- For games with online features, read the EULA (rule 15).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_tr\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break) and every case conversion.
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Check early whether the fonts already contain ç ö ü (most Latin-1 fonts do) and which code page the text path assumes; ğ ı İ ş are usually the missing ones.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the byte encoding from what the game's text path and fonts can carry: UTF-8/UTF-16 where supported; cp1254 for cp1252/Latin-1 fonts (redraw the six cells Ð Ý Þ ð ý þ as Ğ İ Ş ğ ı ş); CP857 or a custom mapping for DOS fonts (CP437 lacks ğ Ğ ı İ ş Ş). Freeze any custom mapping in a file.
3. Patch case conversion for the Turkish I.
4. Plan for longer text: relocate strings out of fixed-size slots, widen boxes where the layout is data-driven, define standard abbreviations.

### 4. Translation
1. extract (with per-string length limits and what each placeholder holds)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary (with suffix tags for proper nouns) and the style sheet. Decide proper nouns and the character sheet (gender, sen/siz, speech style) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, length, leftover English, sen/siz mixing, suffixes on placeholders, ASCII Turkish)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term normalization)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, meaning and register ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for i/ı swaps, lost cedillas and breves, boxes in place of letters, clipped İ dots, wrong suffixes in assembled lines, truncation and overflow.
- Run once with the Windows system locale set to Turkish, with and without the patch.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, Turkish system locale, Turkish F keyboard).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
