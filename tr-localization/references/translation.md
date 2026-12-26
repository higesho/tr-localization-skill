# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Turkish. Sources for the Turkish facts: [turkish-notes.md](turkish-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, what each %s holds)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, sen/siz, suffix-token and ASCII-Turkish lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes
postfix.py       postfix.tsv (shared terms); * and regex allowed
make_patch.py    patch blob, data files, TLK; name/item tables with suffix tags
make_font.py     collect every character used (ç ğ ı İ ö ş ü â î û ’ “ ”) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Register (sen / siz)
- **Turkish marks address in every verb and possessive:** sen (gidiyorsun, kılıcın), siz (gidiyorsunuz, kılıcınız; also plural "you"). Switching changes the whole line.
- **Real usage:** game text addresses the player with sen ("Öldün!" in Minecraft, Shattered Pixel Dungeon narration); platform messages use siz ("…emin misiniz?" on Steam, PlayStation), as does Microsoft's house style. Community translations often mix both on one screen; that reads as an error.
- **Default for a game:** sen in narration and game messages to the player; siz only if the game's tone is formal or the meta UI (confirmations, settings help) deliberately follows platform style. Record the choice in the style sheet and apply it to every player-directed string of that category.
- **Buttons and menu commands:** bare imperative regardless of register (Kaydet, Yükle, Sil, Devam Et, Oyundan Çık). Instructions follow the register: "Bir sınıf seç" (sen) / "Bir sınıf seçin" (siz). Never mix the two in one menu.
- **Characters (character sheet):** each NPC's address to the player and to others. Typical: sen among adventurers, friends, enemies, rough speakers, gods to mortals; siz from servants, merchants and officials to strangers, often with efendim; Bey/Hanım after a first name (Ahmet Bey); royalty addressed in the 3rd person (Majesteleri emrederse…). Kinship words need a choice per relation (aunt: teyze/hala/yenge; older brother: abi/ağabey).
- **Old, royal and religious speech:** Ottoman-flavoured words (efendim, zira, lakin, hükümdar, kulunuz; the layer Microsoft's avoid-list targets) give age and rank. Use them for the speakers who need them, keep them readable, never in UI.

## Gender
- Turkish has no grammatical gender and one 3rd-person pronoun (o). Verbs and adjectives do not agree, so most player-gender variants collapse.
- **Gendered words remain:** kral/kraliçe, lordum/leydim, beyefendi/hanımefendi, abi/abla, oğlum/kızım, delikanlı, adam/kadın. Keep one string per player gender where the original has a gender token (dialog/dialogF in BG/EE) or where the Turkish needs such a word; add a token in the patch if the engine lacks one.
- **Do not flatten:** characters keep the gender the original gives them. When the English he/she carries information (who did what), keep it with a name or a noun (adam, kadın) instead of an ambiguous "o"; do not add gender the original does not state.

## Runtime-assembled text (suffixes)
Turkish attaches case, plural and possessive suffixes to the inserted word, and the suffix's form depends on that word. "Send to %s" cannot be one fixed string: Rodrigo'ya / Elly'ye.
- **Vowel harmony, from the last vowel of the word:**
  - Two-way (e/a): e i ö ü → e; a ı o u → a. Dative -e, locative -de, ablative -den, plural -ler, with -le.
  - Four-way: e i → i; a ı → ı; o u → u; ö ü → ü. Accusative -i, genitive -in, possessive -i, question mi, ordinal -inci.
- **Buffer letters after a final vowel:** y for accusative/dative (Baltayı, Baltaya), n for genitive (Baltanın), s for 3rd possessive (Baltası).
- **Consonant assimilation:** after f s t k ç ş h p the d of -de/-den becomes t (kitapta, Ahmet'ten, 3'te).
- **Compound names already ending in a possessive** take an extra n: Ateş Kılıcı → Ateş Kılıcını, Ateş Kılıcına, Ateş Kılıcında.
- **Lexical exceptions** a rule cannot see: softening in common nouns (kitap → kitabı, renk → rengi; proper names keep their spelling: Ahmet'i); loanwords with front suffixes after a back vowel (saat → saate, kontrol → kontrolü, rol → rolü).
- **Proper names take an apostrophe; common nouns do not** (Ankara'ya, but kılıca). Foreign names and acronyms follow pronunciation, not spelling: Tommy'ye, FBI'a, TV'ye (te-ve). Raistlin'e, not Raistlin'a.
- **Numbers inflect by the spoken last word:**

| Spoken last word | Dative / accusative / locative |
|---|---|
| 1 bir, 5 beş, 8 sekiz | 'e / 'i / 'de (5'te) |
| 2 iki, 7 yedi, 20 yirmi, 50 elli | 'ye / 'yi / 'de |
| 3 üç, 4 dört, 100 yüz | 'e / 'ü / 'te (100'de) |
| 6 altı | 'ya / 'yı / 'da |
| 9 dokuz, 10 on, 30 otuz, milyon | 'a / 'u / 'da |
| 40 kırk, 60 altmış | 'a / 'ı / 'ta |
| 70 yetmiş, 80 seksen, 1000 bin | 'e / 'i / 'te (80'de, 1000'de) |
| 90 doksan, 0 sıfır, milyar | 'a / 'ı / 'da |
  The last spoken word decides: units if non-zero, else tens, else yüz, else bin (1985 → beş → 1985'te; 300 → yüz → 300'e; 2000 → bin → 2000'de).
- **Strategies, in order of preference:**
  1. Rephrase so the variable needs no suffix: subject or label position ("%s seni gördü", "Hedef: %s"), a fixed head noun after it ("%s adlı oyuncuya" (LocalizeDirect), Minecraft's "%s kişisine", "%2$s oyuncusuna"), or passive with tarafından ("%1$s, %2$s tarafından katledildi").
  2. Closed sets (items, classes, towns): store each inflected form in the table (nom/acc/dat/loc/abl/gen) and pick it by template token.
  3. Open sets (player-typed names): a draw-time resolver for tokens like `%s{dat}` that reads the last vowel and final letter, adds the apostrophe for proper names, and lets a per-name tag override (pronunciation, softening, possessive compound).
  4. Microsoft's fallback for unknown content: no suffix at all, rephrased around it.
- **Word order is verb-final** (SOV): "%s hits %s with %s" → "%1$s, %3$s ile %2$s{acc} vurdu". Unnumbered printf arguments keep their order; if the engine has no %1$s, reorder the arguments in the hook per caller (context.json).
- **Possessives:** "%s's %s" needs two suffixes ("Raistlin'in Asası"); translate the whole phrase per item where possible.
- **Numbers:** the noun stays singular after a numeral ("3 altın", "%d öğe silinemiyor"), so "%d gold" works for every count. CLDR plural keys (one/other) usually get the same text.
- **Lists:** "A, B and C" → "A, B ve C"; the last item carries the suffix for the whole list ("kılıç, kalkan ve miğfere").

## Before translating
- **Glossary and style sheet** fixing register per speaker, the apostrophe and circumflex choices, quotes, and capitalization (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2). Proper nouns get their suffix tags in the same pass.
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Turkish releases of the series for setting terms (Dungeon Lords). No current official Turkish D&D edition was found; keep D&D terms in the series glossary.
  - Fan patches ("Türkçe yama" teams), fan wikis (FoT, Elite), community mods (DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Terms:** Turkish UI words (Seviye, Tecrübe/Deneyim, Can/Sağlık, Zırh, Saldırı, Envanter, Eşya, Görev, Yetenek); gamer anglicisms ("level atladım", "item") only in casual character speech. Pick one of each pair and use it everywhere.
- **Length.**
  - Up to ~30% longer; short labels much more. Give the translator each string's max width or bytes. Turkish letters are 1 byte in cp1254/CP857, 2 in UTF-8.
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere (encoding-fonts.md). Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
- **UI conventions (Microsoft's house style; check against games):** progress "Kaydediliyor..."; errors in the passive ("… yüklenemedi"), "maalesef" not "üzgünüz"; no em dash or "&"; lowercase after a colon unless a sentence follows.
- **Hotkeys:** reassign from the translated label's letters (Kaydet → K, Yükle → Y), unique per menu, never ç ğ ı İ ö ş ü, and avoid I (it types ı on Turkish Q). If no letter fits, show the original key: "Çıkış (Q)". Scan-code games see key positions, which differ on Turkish F. Press every key before release.

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; push offset then strcmp/strncmp means a keyword. List them in keep_en.json.
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name; BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); sprite file names from name tables (HoMM1); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Folder names with ı ş ğ add path bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a Turkish→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and Turkish, case-insensitively with i İ ı I folded together and ş/s, ğ/g, ç/c, ö/o, ü/u accepted. Otherwise show the keyword: "belediye başkanı (MAYOR)" plus "type the answer in English".
- **Riddles:** never print the answer; check needed numbers and names survived (MM3); offer multiple choice with decoys and "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** N/S/E/W → K/G/D/B (Kuzey, Güney, Doğu, Batı); Space (uzay vs Boşluk tuşu); Save → "Kaydet" but "save the prince" is kurtar; Load/Install/Upload all "Yükle"; Open → "Açık" (shop sign) vs "Aç"; Free → bedava vs serbest; Light → ışık vs hafif. Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** suffixes by spelling instead of pronunciation; apostrophes missing on proper names or added to common nouns; names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Keep English brand names (Elite); add no quotation marks the English lacks (SpellForce).
- **Turkish-specific:**
  - English structure: verb mid-sentence, "bir" for every "a", needless pronouns and possessives ("Senin kılıcın" → "Kılıcın"), overused passive and "için" (Microsoft); plural after a numeral ("3 altınlar"); "üzgünüm" for every "sorry"; Title Case in sentences.
  - sen and siz mixed in one speaker; Seç / Seçin mixed in one menu.
  - i/ı confusion and ASCII Turkish (cikis, kilic): kır/kir and ılık/ilik are different words. Many hits mean an ASCII fallback in the pipeline; fix the encoding step.
  - Circumflex dropped on homographs (hala for hâlâ).
  - False friends: actual ≠ aktüel (gerçek), eventually ≠ eventüel (sonunda), apartment ≠ apartman (daire).
  - Literal idioms and over-literal colloquial speech (the Uncharted 4 study's main finding).
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / ASCII_TR / MOJIBAKE / NO_GLYPH (SpellForce 2). Lints for register, suffix tokens, apostrophes, false friends: [review.md](review.md); name_scan.py, glosscheck.py for spelling variants.
- **English left:** scan_gap.py, cache_scan.py. **Overflow:** texttest.py (every string through width, wrap, draw, with the longest names inserted). **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon); *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_tr.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Netflix Turkish norms (lines, 17 cps, break points, dual speakers, italics, numbers one to nine in words): [turkish-notes.md](turkish-notes.md), "Subtitles". Do not censor profanity.

## Review builds and post-release fixes
- F12 toggles English/Turkish and shows bilingual-table IDs (MOO2, BaA); ID tags in short fixed fields crashed, so test save/load. Review code sits inside `#review{ }` markers, stripped at release (pkg.py).
- `fixes.json` (English key, highest priority); if re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7). Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B ve C" only when every item is translated.** Passing capitalized words as names turned "Save and Quit" into "Save, Quit".

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
