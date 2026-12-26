# Pre-release checks and handling bug reports

Distribution itself (hosting, release pages, announcements) is out of scope here. This file only covers how to verify the quality of what you ship.

## Pre-release checklist

### Build
- [ ] The build is clean, with no test code.
  - Search the DLL for strings to confirm no test identifiers, cmd.txt or log strings remain.
  - Make the zip-building script refuse a test DLL.
- [ ] Your own PE files have VERSIONINFO, no RWX sections, and as few raw English strings as possible.
- [ ] A proxy DLL has the same number of exports as the real one (192 for winmm).
  - With the proxy loaded first, confirm that LoadLibrary of other system DLLs such as dinput.dll still succeeds.
- [ ] For DOSBox titles, checks for every DOSBox build (Steam, GOG, SVN, ...) are in place.
- [ ] A version check is in place, and the patch does nothing on an unknown version.
- [ ] dbg() disappears together with its arguments in the release build, so never put calls with side effects in dbg() arguments.

### Text and fonts (Turkish)
- [ ] Every font and size the game uses has all Turkish glyphs, capitals included: ç ğ ı ö ş ü and Ç Ğ İ Ö Ş Ü (plus â î û Â Î Û and “ ” ’ if the translation uses them). ı is a separate glyph, not i with the dot removed at draw time. Check the small fonts too (status lines, numbers, tooltips), not only the dialogue font.
- [ ] The dot of İ, the breve of Ğ and the cedillas of Ç Ş ç ş are not clipped at the top or bottom of the glyph cell (testing.md, "Turkish checks on drawn text").
- [ ] Worst-case-length strings fit their boxes and buttons: the longest string per box, the longest names inside templates, maximum-digit numbers. overflow.txt is empty or every entry is accepted on purpose.
- [ ] Hotkeys are reassigned to letters of the translated labels, with no duplicates within a menu. If a key is compared in code and cannot be changed, show the original key letter in front of the label instead. Either way, every key still triggers the item it names.
- [ ] Typed input (character names, riddle and copy-protection answers, save names) accepts ç ğ ı İ ö ş ü from Turkish Q and F keyboards, or the patch accepts the ASCII spelling too (s for ş, i or I for ı/İ, case-insensitively with Turkish rules) and the readme says so. No hotkey depends on the I key (it types ı on Turkish Q).
- [ ] All-caps text shows Turkish capitals correctly: İ for i and I for ı (KILIÇ, İKSİR), no lowercase ğ ş in an uppercase heading.
- [ ] The readme states the address form the patch uses toward the player (sen or siz) if players are likely to ask, and the spelling reference (TDK).

### In-game checks
- [ ] **Every hotkey in every menu was pressed.**
  - Take character creation all the way to the end. Check that each translated item shows its key letter.
  - Open at least one script-driven choice menu (such as the first-town destination) and compare its buttons with the English game.
  - Translating while the game is still assembling a button row (sprintf and the like) loses the initial letter. Add the initial at draw time.
- [ ] **One conversation was played from start to finish**: line appears, choice made, reply appears, window closes.
- [ ] **Drawn text was read at native size and compared with the translation.**
  - Read at least one confirmation dialog, one help or reference text, and one long description.
  - If the drawn log allows automatic comparison, do that too.
- [ ] Command words the game compares in code are not translated (translation.md).
- [ ] Riddle answers are not printed. Copy-protection answers are shown (not needed if the store version already disabled the check).
- [ ] Tested with the settings players actually use.
  - Example: HoMM3's HD Mod defaults to mode 5 (32-bit colour), which was not the mode used in testing.
  - Also test without DLC, with mods, derived editions, the GOG version, and each scaler.
- [ ] Works with non-ASCII paths.
  - Players' user names and Documents folders often contain Turkish letters (e.g. "Şükrü", "Kullanıcı", "Masaüstü"). Reproduce with a fake Personal folder in a test registry.
  - Non-ASCII file names passed to A-family APIs get garbled. Convert to W-family APIs (SetCurrentDirectoryA included).
- [ ] Save compatibility was checked.
  - Custom glyph codes are fixed, so saved text stays readable across versions.
  - Either text is converted back to English when saving, or only the display is translated.
  - The behaviour after removing the patch was checked and written in the readme.
  - Any feature that does not work with old saves is announced.
- [ ] Every text kind skipped during extraction was listed and checked one by one.
- [ ] Images were inventoried, and places where baked-in English was left are listed in the readme.
- [ ] The release zip was extracted, installed exactly as its instructions say, and launched (smoke test).
  - If the release DLL's window appears and steals focus, do the in-place launch check with the test DLL. Load the release DLL with the 32-bit `C:\Windows\SysWOW64\rundll32.exe "<dll>",<export name>` and confirm exit code 0 (Syberia).
- [ ] No path inside the zip contains `\`. Confirm that `python -c "import zipfile,sys;print([n for n in zipfile.ZipFile(sys.argv[1]).namelist() if chr(92) in n])" X.zip` prints an empty list. A zip with `\` separators opens in 7-Zip and Expand-Archive but other extractors report it as corrupt (reported for Eschalon Book I).
- [ ] Test cleanup was done (last section of testing.md).
- [ ] The previous release's zip and DLL are archived.

## What goes into the release
- **Zip contents**
  - The patch DLL or data.
  - A readme, saved as UTF-8 (with BOM, so old Notepad versions show ğ ı ş correctly) and CRLF.
  - Font licence texts (OFL.txt etc.).
  - Modified source code, if you modified a GPL engine.
- **Building the zip**
  - Prefer ASCII-only file names inside the zip (e.g. `BENIOKU.txt`, not `BENİOKU.txt`). If a name must contain Turkish letters, store it as UTF-8 with the UTF-8 flag set (Python's zipfile does this automatically); never write cp1254/CP857 names with the UTF-8 flag, or vice versa, since extractors will garble them.
  - Do not use PowerShell's Compress-Archive: it writes `\` as the path separator.
  - Check that files the release script does not pick up (extra DLLs etc.) are not missing.
- **For an update**, start from the previous release zip and replace only the changed files. This causes fewer accidents.
- **What the readme says**
  - Overview, how to install, how to uninstall (deleting the files restores English).
  - Supported versions and what is untested (e.g. "the GOG version itself is untested").
  - Known issues. Before listing one, zoom in on the English game and check whether it happens there too. There have been cases where a "known issue" also occurred in the original.
  - Workarounds, e.g. how to type names if Turkish letters cannot be entered.
  - Credits.
  - A sentence saying the release contains no program or data from the original game.
- **Screenshots**
  - Focus on real play screens: title screen, field, combat.
  - Capture DOS games at native resolution. Shrinking an upscaled image drops every other line.
  - Blur any personal information such as the Steam user name.

## Handling bug reports
1. Read the report and try to reproduce it. Even if it does not reproduce, fix it if there is a plausible cause. Suspect differences in the reporter's environment (version, mods, settings, paths, DLC, system locale/code page).
2. Find the cause. For random problems such as a struct overflow, read the code instead of bisecting.
3. After fixing, **look sideways for the same cause elsewhere.**
   - Other patches using the same engine or the same encoding.
   - Every place with the same kind of code (fixed-length copies, uppercasing, control codes, shared pointers, ...).
   - A rendering quirk found in one port means checking every related patch.
4. Bump the version and record the changes. Reply to the reporter or close the issue only after confirming with the person you work for.

### Prevention lessons from past reports
| Symptom | Kind of cause | Prevention |
|---|---|---|
| Character creation never finishes / cannot leave town | Hotkey letter lost / translated while the button row was being assembled | Press every key, add initials at draw time |
| Menu key triggers the wrong item | Duplicate hotkeys after translation | Check for duplicates per menu |
| Conversation does not advance | A command word (END/CLOSE) was translated | Find every strcmp target in the exe |
| Almost all text garbled | A control code swallowed the next byte / Turkish bytes ≥ 0x80 collide with the game's control or escape codes | Read at native size, compare with the drawn log, map the letters to codes the game treats as plain text |
| ğ ş ı İ shown as ?, a box, ð þ ý Ý, or the bare letter | The font lacks the glyph / code-page mismatch (cp1254 vs cp1252, CP857 vs CP437/850, UTF-8 read as ANSI) | Glyph inventory per font and size, per-letter count check in the drawn log |
| Wrong i/İ/ı/I in all-caps or lowercased text | toupper / C-locale uppercasing, `& 0xDF` (swaps i and ı in cp1254) | Custom Turkish case table, or NOP the case conversion |
| File or keyword not found on Turkish Windows | Culture-aware ToUpper/ToLower on non-linguistic strings ("file" → "FİLE") | Test the English game on tr-TR too; ordinal/invariant case in the patch's own code |
| Dot of İ or cedilla of Ş Ç cut off | Glyph cell or line height too small | Zoomed native-size check of capitals, adjust glyph design or line spacing |
| Class names etc. cut off or garbled | Fixed-length copy / first-N-bytes slice (a cut in a UTF-8 sequence breaks the letter) | Know each field's byte limit, unique abbreviations, assert lengths at build time |
| A different text appears | Shared pointer / missed mid-string reference | Slot check, search for mid-string references |
| Clicks do nothing | The trailing mask was dropped when an image was rebuilt | Keep trailing data |
| "Disk full" / garbled folder names | Save-folder name was translated / A-family API used | Keep folder names in English, use W-family APIs |
| Typed name or answer rejected / hotkey dead | Input filter accepts only A–Z / the key labelled I types ı on Turkish Q | Widen the filter, accept ASCII spellings, avoid I as a hotkey, document it |
| Does not start / DLL error | Missing exports / a compatibility shim loads DLLs early | Forward every export, test LoadLibrary |
| Antivirus false positive | Test code, RWX, raw English strings | Clean build, VERSIONINFO, translation in external files, scan locally before release |
| Some text still English | Extraction gap (wrong column, misjudged tag, mod package) | Validate column layout, list skipped kinds, scan every package |
| Garbled text after a movie | GL context recreated | Separate texture-name ranges, rebuild on width check |
| Text does not fit / disappears | Overflow of a fixed rectangle (Turkish is up to ~30% longer, short labels more) | Shrink, clip, abbreviate, overflow log |
| The game stops when a conversation or choice screen is closed | File positions inside command arguments were not updated after repacking | Test which arguments are positions; leave every choice screen through its exit |
| The end of each paragraph is missing in books | No space before the paragraph mark | Break space before the mark; read paragraph ends |
| An item turns into a different item | A script still uses the source name | Translate names in every script type, or none |
| The shop freezes | A name lookup without a match loops | Reverse table that covers every name used in scripts |
| Save names are garbled or saves do not load | A translated default name went through A-series functions | Save, list, load and delete with the default name |
| The patch does nothing with a mod loader or on some PCs | A compatibility layer loads the system DLL first | Choose another proxy DLL; test with the common mods |
| The patch does nothing with another DOSBox | A build the patch does not know | Support the official build; list unsupported forks |
| Text in old saves is garbled after an update | The glyph order changed | Append only |

## More checks before publishing
- [ ] Opened the text files inside the zip and confirmed that the source text is not in them. If the source is only a lookup key, replace it with a hash. One release had shipped the whole original text until just before publication (Silver).
- [ ] Confirmed by hash that each bundled font is the freely licensed file, not the one installed with the OS.
- [ ] Looked at every picture for the page at full size, next to its caption, before uploading.
- [ ] Read the license agreement of offline games too. Some forbid translation, modification or derived works by name. Report it to the requester and let them decide before anything is published.
- [ ] For games with online play, the readme says to remove the patch before playing online, or says that online play is untested.
- [ ] If the file set changed since the last version, the readme tells players which old files to delete.
- [ ] Listed what was not checked (full playthrough, full screen, other stores, multiplayer) instead of leaving it out.
- [ ] After uploading, downloaded the published zip and compared its hash.
