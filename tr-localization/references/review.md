# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Turkish.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Turkish the damage shows in register: a wrong sen/siz choice changes every verb ending and possessive of the character's lines, and a wrong rank changes how others address them (Bey, Hanım, Efendi, Majesteleri). A wrong gender shows in gendered words (abi/abla, kral/kraliçe, lordum/leydim, oğlum/kızım).
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration (Turkish "o" hides them, so take them from the English).
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech, archaic).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (sen / siz / 3rd person with title), how the player addresses them, own formality and vocabulary layer (everyday, slangy, Ottoman-flavoured), quirks. No archaic speech or coarse slang for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "plaka zırh" (should be tabak), general-goods Scales as "pullar" (terazi), Divine Host as "ev sahibi" or "host" (ordu).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = arbalet okları vs şimşekler). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Ejderha"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Büyücü Pryss" is fine; "Biblo Büyücüsü" loses the name).
- **Every proper noun carries its suffix tag** (last vowel by pronunciation, softening, possessive compound). A wrong tag produces a wrong suffix in every assembled line (Raistlin'a for Raistlin'e).

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (TR examples), including the address form actually used (sen or siz endings)
- **Glossary job:** per term:
  - English, current translation, suffix tag
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples, including assembled lines with the term inserted
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / TR, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown content).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "tr"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / suffix / orthography
  - `tr`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, register lint, ASCII-Turkish lint.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / suffix / orthography: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Turkish (`Note:` lines and post-checks)
- **Register vs sheet:** siz endings (`(m[ıiuü]s[ıiuü]n[ıiuü]z|s[ıiuü]n[ıiuü]z|[ıiuü]n[ıiuü]z)\b`) in lines of a speaker the sheet marks sen, or sen endings (`\b(sen|sana|seni|senin)\b`, `m[ıiuü]s[ıiuü]n\b`, `-d[ıiuü]n\b` verbs) where it says siz. Plural "you" legitimately uses siz; check before fixing.
- **Menu consistency:** a menu mixing bare imperatives (Seç) with -in/-ın forms (Seçin).
- **Suffixes on placeholders:** a placeholder directly followed by letters or an apostrophe suffix (`%s'a`, `{0}ye`, `%sın`) without a resolver token; a fused suffix on a name whose glossary tag disagrees with it (harmony check: last vowel of the name vs suffix vowel).
- **Apostrophes:** glossary proper nouns followed by a case suffix without an apostrophe (Ankaraya); common nouns with one (kılıç'a); institution names (TDK writes Türk Dil Kurumundan without one).
- **ASCII Turkish:** common words without Turkish letters (icin, degil, cok, simdi, sey, boyle, cikis), or a low share of ı ş ğ per 1,000 letters. Many hits mean an ASCII fallback in the encoding or font step; fix the pipeline, not the lines.
- **Case:** all-caps strings with I where the word has i (IKSIR for İKSİR) or İ where it has ı; compare with the lowercase glossary form.
- **Numerals:** a plural noun after a number (`\d+\s+\w+(ler|lar)\b`); "%d%%" not turned into "%%%d"; ordinals with both period and suffix (8.'inci).
- **Calques and false friends:** "üzgünüz/üzgünüm" for routine "sorry"; aktüel for actual, eventüel for eventually, apartman for apartment; "bir" at the start of most noun phrases; mid-sentence Title Case.
- **Circumflex:** hala where the English says "still" (hâlâ); one spelling per word across the text.
- **Terms:** counts of each variant of a term or name (Can/Sağlık, Tecrübe/Deneyim, Yetenek/Kabiliyet) and of each abbreviation.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to TR. Turkish puts the verb last: check that the final verb carries the English tense, negation and person.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → the Haste spell name; "So I gathered" (so it seems) → "Ben de topladım"; "more than one space" (two or more squares) → "birden fazla boşluk".
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → "... olmalı"; "You can't return" → "Dönmene gerek yok".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "gözlerini yuvarladı" (gözlerini devirdi).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "Şahin!".
  - **False friends**, and gender invented for "o" or for "they" where the English leaves it open.
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character through a gender token where Turkish uses a gendered word (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every verb ending, possessive and pronoun in the line (gidiyorsun / kılıcın / sana ↔ gidiyorsunuz / kılıcınız / size).
- Do not "fix" correct Turkish: bare imperatives on buttons, singular nouns after numbers, suffixes that follow a foreign name's pronunciation.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young ghost another ghost's archaic speech).
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for adding a case suffix to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- Switching a whole character or the UI between sen and siz without a sheet decision.
- Reviewer Turkish that reads unnaturally or is neutralized: where English leaves gender or relation open (cousin, friend, sibling, singular they), decide in Turkish (kuzen, arkadaş, kardeş, abi/abla), record it in the sheet, and rewrite the line by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
