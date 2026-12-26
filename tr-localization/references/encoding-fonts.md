# Encoding, fonts, glyphs, case conversion and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the Turkish-specific parts are written for tr-TR. Sources: [turkish-notes.md](turkish-notes.md).

## Character set to support
- **Letters beyond ASCII:** ç ğ ı ö ş ü and Ç Ğ İ Ö Ş Ü (12 glyphs). Plan for all of them, capitals included.
- **The two i's are four letters:** i/İ (dotted) and ı/I (dotless). ı and İ need their own glyphs and codes; they are not decorations of i and I.
- **Circumflex â î û (Â Î Û):** TDK uses it for homographs (hala/hâlâ), after palatal k g l in loanwords (kâğıt, dükkân) and for the -î suffix (askerî). Decide in the style sheet whether the translation uses it; if yes, budget 6 more glyphs. Old-style or literary text uses it more.
- **q w x** appear only in foreign names; they are ASCII anyway.
- **Symbols:** ' or ’ before suffixes on names (Ankara'ya) is the most frequent non-letter; quotation marks (CLDR and print “ ” with ‘ ’ inside; Netflix TR and Microsoft use straight " "); ellipsis … (three dots are fine); % before the number (%50); ₺ (U+20BA) only in Unicode engines, write "TL" or "lira" otherwise. Microsoft treats the em dash as non-Turkish; do not budget it.
- **ş and ç take a cedilla, not a comma below.** Do not substitute Romanian ș (U+0219) and do not draw ş with a comma.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each candidate letter before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing from the atlas. UTF-8 makes every Turkish letter 2 bytes (ı C4 B1, İ C4 B0, ş C5 9F, ğ C4 9F), so byte-limited fields shrink.
- **Windows cp1252 / Latin-1 games:** they already have ç ö ü â î û and capitals. cp1254 and ISO-8859-9 (Latin-5) are cp1252 / Latin-1 with Ð Ý Þ ð ý þ replaced by Ğ İ Ş ğ ı ş (D0 DD DE F0 FD FE). For a game with its own cp1252 font, redraw those six cells (English text never uses the Icelandic letters) and feed cp1254 bytes. Without the redraw the text shows the classic Turkish mojibake "Ýstanbul, ðþý".
  - If the game converts through MultiByteToWideChar(CP_ACP) and draws with OS fonts, cp1254 works only on a Turkish system locale; pass 1254 explicitly.
- **DOS games and CP437:** CP437 has ç Ç ö Ö ü Ü â î û but lacks ğ Ğ ı İ ş Ş and Â Î Û. Options:
  - **CP857** (DOS Turkish; MS-DOS paired it with 850 for Turkey) has everything: ı 8D, İ 98, ğ A7, Ğ A6, ş 9F, Ş 9E, Â B6, Î D7, Û EA, with ç ö ü at their CP437 bytes. It differs from CP850 at 11 codes and keeps CP850's box-drawing. It only matters for the VGA text-mode font; graphics-mode games draw from their own font table, whose layout is the real encoding.
  - CP850 adds ı (D5) and Â Î Û but still lacks ğ Ğ İ ş Ş.
  - A custom mapping is usually simpler (next point).
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - Exclude every code the engine treats specially: string terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes that share the range (Ultima II, Ultima V).
  - Prefer the cp1254 or CP857 codes when they are free; that keeps the text files readable with a standard codec.
  - Turkish needs only 12 slots (18 with circumflexes), so static assignment almost always fits; dynamic glyph rings (Gold Box, Krynn, Wasteland) are rarely needed.
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## Case conversion: the Turkish I
**Correct pairs: i ↔ İ and ı ↔ I.** Every other letter pairs as usual (ç↔Ç, ğ↔Ğ, ö↔Ö, ş↔Ş, ü↔Ü).
- **What breaks with translated text:**
  - C-locale toupper / CharUpper on single bytes: i → I (should be İ) and ı ğ ş stay lowercase: "iksir" → "IKSIR" (should be İKSİR), "kılıç" → "KıLıÇ".
  - `and 0xDF` / `sub 0x20` on cp1254: ç ğ ö ş ü come out right by luck, but i → I and ı (FD) → İ (DD): the two i's swap. On CP857 or custom codes it garbles.
  - Lowercasing for display (sentence case of an all-caps source, "first letter capital"): I must become ı, İ must become i. Default Unicode lowercasing turns İ into i + U+0307 (two code points), which overflows fixed buffers and draws a stray dot.
  - Fix: find every call site (toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte tables, `.ToUpper()`) and route it through a Turkish table, or NOP it and write the capitals into the translation (HoMM1/2, ToEE, Apocalypse, Dungeon Lords). Microsoft's guide also says to do Turkish all-caps by hand.
- **What breaks in the English game on Turkish systems (not your patch):** culture-aware case conversion on identifiers. .NET ToUpper()/ToLower() and culture-aware StartsWith/Equals, and Java toUpperCase() without a locale, follow tr-TR rules on a Turkish PC: "file" → "FİLE", "ITEM" → "ıtem", so file names, keywords, ini keys and asset names stop matching. Microsoft calls this the canonical culture bug. In your own code (hooks, C# patches) always use ordinal/invariant case (`StringComparison.OrdinalIgnoreCase`, `ToUpperInvariant`, `Locale.ROOT`). When a Turkish player reports "file not found", first try the English game with the system locale set to Turkish.
- **Keyword compares:** a game that compares typed commands case-insensitively with ASCII rules rejects İ/ı input; one with culture rules on a Turkish PC rejects "i" against "I". Keep compared words English (translation.md) and, if you patch the compare, fold i İ ı I together.

## What else the game's own text code breaks (search for all of it)
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 0x80 and above negative, so Turkish letters index outside tables or count as separators. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page: they work on a Turkish Windows (1254) and break elsewhere or with the UTF-8 beta option. Pass 1254 explicitly (Divine Divinity, ToEE). Save and file names built from player text need the same care (HoMM3 had to move to W APIs).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Input filters and keyboards:** name entry often accepts only A–Z. Turkish Q puts ı on the US I key and i on the US ' key; Turkish F moves almost every letter. Games reading scan codes or WM_KEYDOWN get the US letter for the key position, not what the player sees. Read WM_CHAR, widen the filter, or keep entry ASCII-only and say so on the page.
- **Sorting and comparison:** strcmp sorts ç ğ ı ö ş ü after z; Turkish order is a b c ç d e f g ğ h ı i j … o ö … s ş t u ü v y z. Matters for sorted lists and for typed answers the game compares.
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" truncate mid-character in UTF-8 or multibyte custom codes. With one-byte codes they are safe but can still collide (Savaşçı/Sihirbaz both become "S"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, same stroke weight, same shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
  - ı = i without its dot; İ = I with a dot; ğ/Ğ = g/G with a breve; ş/Ş and ç/Ç = s/S and c/C with a cedilla. Building them from the existing letters keeps the style.
- **Compose at draw time when slots are scarce:** draw the base letter, then the dot, breve or cedilla as a small overlay at a per-letter offset.
- **Marks outside the cap height need headroom.** An 8px cell may clip the dot of İ and the breve of Ğ; ç ş need a descender row for the cedilla, and ğ needs both. Options, in order of preference:
  1. Shorten the capitals by one pixel in the whole font so the marks fit.
  2. Squeeze the mark to one pixel, or let it touch the letter.
  3. Raise the line height if the layout allows (and fix everything positioned from it; see below).
  4. Never drop the dot of İ or the cedillas: ı/i and s/ş distinguish different words.
- **Atlases (modern engines):** add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce); enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3). An enlarged font file overflowed a fixed buffer, so swap the font in at the setup function and fill unused cells with space records (Demon Stone). GL: one glyph cache per context, a reserved texture-name range (KOTOR). Decode the built atlas and check that new glyphs do not overlap old ones (LEGO LOTR).
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every planned letter in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans / PT Serif, Fira Sans cover the full Turkish set. Check that ş/ç show a cedilla.
- **Small pixel sizes:** drawing the six extra glyphs by hand in the game's own style usually looks better than swapping the font. Many pixel fonts are ASCII- or Latin-1-only; check for ğ ı İ ş before choosing one. GNU Unifont (OFL) covers everything at 8x16.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): rarely needed, but an option when an 8px font cannot hold İ Ğ and the cedillas; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph (ı is as narrow as i); a missing entry defaults to 0 (overlap) or the full cell (gaps). Know who adds letter spacing: ink-width advance (Infinity EE) or extra engine spacing (LEGO ft2). Scaleform puts the baseline at hhea ascent; without adjusting it, descenders and cedillas were clipped (HoMM6).

## Text expansion and layout
- **Plan for up to ~30% more text than English** (LocalizeDirect), much more in short labels (IBM averages: up to 2–3× for 1–10 characters). Turkish drops articles but adds suffixes and long words; one Turkish word often fills an English phrase's width. Measure your own corpus.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures and another draws, patch both, or the last line gets cut (Al-Qadim). **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Abbreviations** for tight fields: Microsoft treats them as a last resort, and Turkish has few conventional ones. House choices: Sv. (Seviye), Sld. (Saldırı), Sav. (Savunma), Maks./Min., dk./sn. (dakika/saniye). Community games use YP / TP (Wesnoth) or keep HP / XP. Keep each abbreviation in the glossary and use it everywhere.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no suffixes. Turkish is verb-final and attaches case suffixes to the inserted word; see translation.md for suffix resolution (Beyond Divinity, Divine Divinity, SpellForce 2).

## Line breaking
- **Space-based wrapping works.** No kinsoku rules and no inserted break spaces are needed.
- **Long single words** (Yerleştirilemeyenlerden) can exceed a narrow box: shorten the wording; do not let the wrapper cut mid-word without a hyphen.
- **Hyphenation:** TDK practice breaks between syllables with a hyphen and never leaves a single letter at a line end or start; most engines can't do that, so do not hyphenate.
- **Apostrophes:** keep a name and its suffix together (Ankara'ya). Patch the wrap if it treats `'` or `’` as a break point.
- **Non-breaking spaces** (number and unit, "25 dk.") are optional polish; use U+00A0 or the engine's own glue character only if the font and wrap handle it.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines early (each Turkish letter counts as 2) and can split a character in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- Decimal comma, dot for thousands, four-digit numbers grouped too: 1.234,5 (TDK, CLDR, Netflix).
- Percent sign first, no space: %50 (TDK, CLDR, Microsoft). A template "%d%%" becomes "%%%d".
- Currency: "1.234,56 TL" or "lira" in running text; CLDR's ₺1.234,56 needs a Unicode font.
- Ordinals: a period after the digit (15., "%d. kat") or an apostrophe suffix (15'inci), never both. "%d. katına" works for every number; "%d'inci" needs the suffix chosen by the number (1'inci, 2'nci, 3'üncü, 6'ncı).
- Suffixes after numerals follow the spoken number: 3'te, 6'da, 10'a, 100'e, 1985'te. See translation.md for the digit table.
- Dates: 31.12.2026 (CLDR d.MM.y), "31 Aralık 2026"; month and weekday names lowercase unless part of a specific date. Time: 18:30 in UI (CLDR); TDK and subtitles write 18.30.

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
