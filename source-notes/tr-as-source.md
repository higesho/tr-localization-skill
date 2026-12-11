# Turkish as the source language

Notes for translating a game **from Turkish** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try, by era**
  - DOS: CP857 (ı 8D, İ 98, ğ A7, Ğ A6, ş 9F, Ş 9E; ç ö ü at their CP437 bytes 87 94 81). MS-DOS paired 857 with 850 for Turkey (CP, DOS). Some DOS-era text avoided the missing letters and is plain ASCII (*check per title*).
  - Windows: cp1254 (ğ F0, ı FD, ş FE, Ğ D0, İ DD, Ş DE; otherwise cp1252); ISO-8859-9 has the same letters at the same codes. Modern engines: UTF-8 (ı C4 B1, İ C4 B0, ğ C4 9F, ş C5 9F) or UTF-16LE (ı 31 01, ş 5F 01) (CP).
- **Byte patterns** for locating string tables:

| Word | cp1254 / Latin-5 | CP857 | UTF-8 |
|---|---|---|---|
| Çıkış (exit) | C7 FD 6B FD FE | 80 8D 6B 8D 9F | C3 87 C4 B1 6B C4 B1 C5 9F |
| Değiştir (change) | 44 65 F0 69 FE 74 69 72 | 44 65 A7 69 9F 74 69 72 | 44 65 C4 9F 69 C5 9F 74 69 72 |

  Plain-ASCII words (Ayarlar, Kaydet, Devam, Oyun, Tamam) are easier first anchors.
- **Mojibake tells you the encoding:** `Ýstanbul`, `ðþý` = cp1254 read as cp1252/Latin-1 (the six Turkish letters land on Icelandic ones); `Ä± ÅŸ ÄŸ Ä°` = UTF-8 read as cp1252; `ì ÿ º ƒ` for ı İ ğ ş = CP857 read as CP850/437.
- **Fonts in the original** are Latin fonts: proportional or fixed-width bitmaps or atlases with the Turkish letters at their code-page positions. They rarely include characters other targets need (Cyrillic, Greek, Polish, CJK); plan glyph supply.
- **Case-converted strings may already be lossy:** a Turkish-built game that uppercased with ASCII rules may show "SILAH" for "SİLAH" or "IKSIR"; recover the intended word before translating.
- **Turkish-locale bugs travel with the code:** code written and tested on Turkish systems may contain culture-sensitive case operations that only work there, or that were patched around (NET).
- **Which language is the master:** Turkish studios often author UI and dialogue in English first (*unverified as a general rule*); check whether the Turkish or the English text is the original before choosing the source.

## What Turkish does not mark (the translator must decide)
- **Gender:** one 3rd-person pronoun, o (he, she, it); no gendered verbs or adjectives. A character's sex must come from names, nouns (adam, kadın, kız), titles (Bey, Hanım) or context. Gendered targets (de, fr, es, it, pt, ru, pl) must decide for every reference.
- **Subject:** pronouns are dropped; the verb ending gives person and number only (geldim = I came).
- **Number after numerals:** nouns stay singular ("üç kılıç", "%d öğe") (MS-TR), and 3rd-person plural verbs may be singular with plural subjects. Targets need real plurals.
- **Definiteness:** no articles. Accusative -(y)ı marks a definite object (kılıcı aldım = I took the sword; kılıç aldım = I bought a sword/swords); bir is often "a" but also "one".
- **Tense/aspect breadth:** the aorist (-r) covers habit, ability, offers and promises ("Yardım ederim" = I (will/would) help); -miş marks hearsay or inference as well as perfect (see below).

## What Turkish marks that targets may lose
- **Address:** sen (close) vs siz (polite or plural); 3rd-person address with titles (Majesteleri, efendim) (NF-TR). English loses it; T/V targets map it with different thresholds; Japanese and Korean need honorific choices.
- **Evidentiality:** -miş vs -di ("Gelmiş" = he apparently came / I hear he came; "Geldi" = he came, witnessed). Most targets need a word (apparently, it seems) or lose it.
- **Possession and case chains:** one word can carry what a target spreads over a phrase (evlerimizdenmiş = apparently from our houses).
- **Kinship precision:** teyze/hala/yenge (aunt), abi/ağabey vs kardeş, enişte (NF-TR); English collapses them.
- **Question particle mi** and focus: placement marks what is questioned ("Sen mi geldin?" = was it you who came?).

## Layout assumptions that break
- **Single-byte Latin text:** fixed cells and byte limits sized for Turkish break with multibyte targets (CJK, UTF-8 Cyrillic) or with wider scripts.
- **Long words, few of them:** agglutinated words are long but sentences have fewer words; targets with articles and prepositions (en, fr, de) can run longer per line count, and wrap points move.
- **Suffixes on variables:** Turkish templates often reorder or wrap placeholders ("%2$s oyuncusuna %1$s", "%s adlı …"); targets need their own word order, and templates with suffix tokens or per-case name tables must be rebuilt for the target's grammar.
- **Case rules:** an engine set up for Turkish casing (i → İ) will mangle other languages' i if left on; turn it off or make it per-language.
- **Number and percent formats:** %50, 1.234,5, 18.30, 31.12.2026 (TDK, CLDR) must be converted, especially decimal commas in stats.
- **Apostrophes** inside words (Ankara'ya) are not quotes; scripts that treat ' as a string delimiter or a break point need care.

## Style features needing target equivalents
- **Register per character** (sen/siz, Bey/Hanım/Efendi, abi/abla used to strangers) and Ottoman-flavoured vocabulary for age, rank or religion (efendim, zira, lakin, hükümdar).
- **Honorifics after names:** Ahmet Bey, Ayşe Hanım, Ali Efendi, Ayşe Hocam (NF-TR); decide per target (Mr/Ms, -san, keep as is).
- **Dialect and regional speech:** marked in Netflix SDH (e.g. Aegean accent) (NF-TR); choose a target strategy per character.
- **Reduplication and onomatopoeia:** m-doubling (kitap mitap = books and such), emphatic forms (masmavi, bambaşka), sound words (şıp diye, pat pat). Render with the target's own devices.
- **Wordplay** on homographs distinguished by circumflex or by ı/i (hala/hâlâ; kır/kir) (TDK).
- **Names:** many Turkish personal names are words (Aslan = lion, Demir = iron, Deniz = sea); keep them as names unless the source plays on the meaning. Transliterate ç ğ ı ş for targets that can't show them (Çağrı → Cagri or Chaghri); ğ has no sound of its own and is often dropped or written as a lengthened vowel; never write ı as i for scripts that can show it.

## Common LLM/MT misreadings
- -miş read only as a perfect; evidential meaning lost.
- Long suffix chains split at the wrong boundary (-ler-i: "their X" vs "the Xs (object)"; -sı/-ı possessive vs accusative).
- The aorist read as plain present ("Yardım ederim" as "I am helping").
- Negative -me- vs aorist -er/-ir confused (gelmem = I won't come; gelirim = I'll come).
- siz read as plural when it is polite singular, or the reverse.
- "o" given a gender by guess; Bey/Hanım treated as surnames.
- Text that lost its Turkish letters (ASCII Turkish: "sik", "cikis") read as different words; restore ı ş ç ğ ö ü before translating.
- Ordinal period read as a full stop (3. kat = third floor) and "%50" read as a format specifier.
- False friends read backwards: aktüel = topical, apartman = apartment building, petrol = crude oil, market = shop (WV).

## Sources
- CP — Unicode mapping tables CP437, CP850, CP857, CP1254, ISO-8859-9: https://www.unicode.org/Public/MAPPINGS/
- DOS — MS-DOS 6.22 COUNTRY.TXT (Turkey 090, code pages 857 and 850): https://data.phys.ucalgary.ca/sort_by_project/other/poca/eu9363/001/DOS/COUNTRY.TXT
- MS-TR — Microsoft Turkish Localization Style Guide: https://aka.ms/turkish-styleguide
- NF-TR — Netflix Turkish Timed Text Style Guide: https://partnerhelp.netflixstudios.com/hc/en-us/articles/215342858
- TDK — Türk Dil Kurumu spelling rules (numbers, apostrophe, circumflex): https://www.tdk.gov.tr/icerik/yazim-kurallari/sayilarin-yazilisi/
- CLDR — Unicode CLDR JSON, tr: https://github.com/unicode-org/cldr-json
- NET — Microsoft, Best practices for comparing strings in .NET (Turkish-I): https://learn.microsoft.com/en-us/dotnet/standard/base-types/best-practices-strings
- WV — Wikiversity, TESOL/False Friends in Turkish: https://en.wikiversity.org/wiki/TESOL/False_Friends_in_Turkish
