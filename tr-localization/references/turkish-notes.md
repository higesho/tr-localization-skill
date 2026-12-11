# Turkish reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items marked *unverified* are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Turkish a player in Türkiye expects: the address forms of the setting (sen, siz, Bey/Hanım, Majesteleri), the speaker's own vocabulary, gendered words where the original has them (kral/kraliçe, abi/abla, lordum/leydim). Inclusive-language guidance in vendor style guides (avoiding adam, bayan, bilim adamı) is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender where Turkish marks it.

**Corporate style guides are not the culture.** MS-TR and NF-TR describe Microsoft's and Netflix's house styles. Real usage differs in places: Microsoft addresses the user with siz, while game text often addresses the player with sen (MC "Öldün!", SPD); Microsoft wants straight quotes, printed Turkish and CLDR use “ ”. The default is what Turkish speakers read and write: games and platforms published in Türkiye, books and comics, dictionaries and TDK. Corporate rules are listed below as such.

## Sources
| Short | Source |
|---|---|
| MS-TR | Microsoft Turkish Localization Style Guide — https://aka.ms/turkish-styleguide |
| NF-TR | Netflix Turkish Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215342858 |
| NF-GEN | Netflix Timed Text Style Guide: General Requirements — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617 |
| TDK | Türk Dil Kurumu spelling rules: numbers https://www.tdk.gov.tr/icerik/yazim-kurallari/sayilarin-yazilisi/ ; apostrophe .../kesme-isareti/ ; circumflex .../duzeltme-isareti/ |
| CLDR | Unicode CLDR JSON, tr (numbers, currencies, delimiters, ca-gregorian), plurals/ordinals — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables — https://www.unicode.org/Public/MAPPINGS/ (VENDORS/MICSFT/PC CP437, CP850, CP857; WINDOWS/CP1254; ISO8859/8859-9) |
| UCD | Unicode SpecialCasing.txt and CaseFolding.txt — https://www.unicode.org/Public/UCD/latest/ucd/ |
| NET | Microsoft, Best practices for comparing strings in .NET ("Turkish-I problem") — https://learn.microsoft.com/en-us/dotnet/standard/base-types/best-practices-strings |
| JAVA | Java SE String API: toUpperCase()/toLowerCase() use the default locale — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html |
| KBD | Microsoft Windows keyboard layouts — https://learn.microsoft.com/en-us/globalization/windows-keyboard-layouts ; CLDR keyboard data tr-t-k0-windows.xml (cldr release-35) |
| WP-KB | Wikipedia, Keyboard layout: Turkish — https://en.wikipedia.org/wiki/Turkish_keyboard |
| DOS | MS-DOS 6.22 COUNTRY.TXT (mirror) — https://data.phys.ucalgary.ca/sort_by_project/other/poca/eu9363/001/DOS/COUNTRY.TXT |
| W3C | W3C, Text size in translation (IBM figures) — https://www.w3.org/International/articles/article-text-size |
| LD | LocalizeDirect, Turkish game localization — https://www.localizedirect.com/posts/turkish-game-localization |
| STEAM | Steam client strings steamui_turkish.txt — https://github.com/SteamDatabase/SteamTracking |
| PS | PlayStation support, /tr-tr/ — https://www.playstation.com/tr-tr/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| MC | Minecraft Java 1.21.4 tr_tr.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth tr.po, wesnoth-lib tr.po (community) — https://github.com/wesnoth/wesnoth |
| SPD | Shattered Pixel Dungeon messages *_tr.properties (community) — https://github.com/00-Evan/shattered-pixel-dungeon |
| U4 | Onar & Çatak (2022), Translation and localization of video games: Uncharted 4 in Turkish, Connectist 62 — https://doi.org/10.26650/CONNECTIST2022-997543 |
| WV | Wikiversity, TESOL/False Friends in Turkish — https://en.wikiversity.org/wiki/TESOL/False_Friends_in_Turkish |
| FAN | Community hubs: DonanımHaber forum "Türkçe Yamalar" / "Resmi Çeviriler" sections; Techolay guides to Turkish patch teams |

Reference works: TDK Yazım Kılavuzu and Güncel Türkçe Sözlük (sozluk.gov.tr); MS-TR also names the Dil Derneği dictionary.

## Alphabet and spelling
- 29 letters; ç ğ ı ö ş ü and capitals Ç Ğ I İ Ö Ş Ü beyond ASCII; q w x only in foreign words (*unverified* here, standard school grammar).
- Circumflex â î û (TDK): distinguishes homographs (hala/hâlâ, alem/âlem), marks a/u after palatal k g l in loanwords (kâğıt, dükkân, Lâle), and the -î suffix (askerî, millî). Netflix TR requires it on homographs (hala/hâlâ, kar/kâr).
- Case pairs (UCD SpecialCasing, tr/az): i ↔ İ, ı ↔ I. Default Unicode lowercasing of İ gives i + U+0307 (two code points); CaseFolding has separate T (Turkic) entries for I and İ.
- NET: the "Turkish-I problem" is Microsoft's canonical example of culture-sensitive bugs; `"file:"` matched with a culture-aware case-insensitive compare against "FILE:" fails under tr-TR. Use ordinal comparison for identifiers. JAVA: toUpperCase()/toLowerCase() without a locale use the default locale.
- MS-TR: automatic case changes corrupt i/İ and ı/I; do all-caps by hand.

## Apostrophe and suffixes (TDK, NF-TR, MS-TR)
- Apostrophe before inflectional suffixes on proper names, abbreviations, numerals and named dates: Ankara'ya, TDK'nin, TV'ye, 1985'te, 8'inci, 17 Aralık'a kadar.
- No apostrophe: derivational suffixes and the plural on proper names (Türkçe, Avrupalı, Ahmetler); institution names (Türk Dil Kurumundan); after an added possessive (Boğaz Köprümüzün).
- Proper names ending in p ç t k soften before a vowel in speech; TDK spells "Ahmedi" (Ahmet + -i).
- Suffixes on foreign names and acronyms follow pronunciation: Tommy'ye, Darryl'ın, FBI'a, UNICEF'e (NF-TR); OLE DB'den, SMTP'ye, API'si (MS-TR).
- Unadapted foreign words take an apostrophe (Bluetooth'u, selfie'ler); adapted ones do not (hamburgerim) (NF-TR).

## Address and register
- MS-TR: siz toward the user in general; sen acceptable for younger audiences and marketing calls to action. Avoid old-style formal words (suretiyle, vasıtasıyla, muhakkak, nihayet, halihazırda); "üzgünüz" is unnatural, use "maalesef" or "özür dileriz".
- STEAM, PS: siz in messages ("silmek istediğinizden emin misiniz?", "üyesi olun"); buttons in the bare imperative (Sil, İndir, Senkronize Et).
- MC, WES, SPD (community game text): "Öldün!", "Galip olarak tamamladın!", and also siz in confirmations; SPD mixes sen and siz within one screen family (a consistency defect, not a style).
- NF-TR: keep sen/siz consistent per character across a series; kinship terms need a choice (aunt: teyze/hala/yenge; brother: abi/ağabey/kardeş).
- Archaic or royal speech with Ottoman-flavoured words (Majesteleri, efendim, zira, lakin, hükümdar, kulunuz): *unverified* as a documented convention; MS-TR's avoid-list is the same vocabulary, which is why it reads as old.

## UI conventions (MS-TR, corporate)
- Buttons and commands: bare imperative (Kaydet, Sil, Ayarla); instructions: -in/-ın plural imperative (seçin, tıklayın). Progress: present continuous + "..." with no space (Güncelleştirmeler indiriliyor...).
- Errors: passive verb forms: "... gönderilemiyor", "... gönderilemedi", "... bulunamıyor".
- Placeholders: find out what replaces them; with unknown content attach no suffix; after a number the noun stays singular ("%d öğe silinemiyor"); percent sign leads ("%%%d").
- Capitalization: sentence case; following the source's UI caps is common practice; no colon in titles; lowercase after a colon unless a full sentence follows.
- Em dash is not used in Turkish; use a colon, semicolon or parentheses. Do not keep "&". Exclamation marks less than in English. Suffix goes on the word before a parenthesis.
- Abbreviations are a last resort (pgm, msj); never in titles.
- Access keys: Turkish letters allowed but not preferred; duplicates allowed when nothing else is free.

## Runtime text (MS-TR, MC, LD)
- Suffixes on an inserted name change with it: Rodrigo'ya / Elly'ye. Fix by restructuring, e.g. putting the name before a fixed noun ("adı {player_name} olan oyuncuya") (LD); MC writes "%s kişisine fısıldadınız", "%2$s oyuncusuna ... verildi", "%1$s, %2$s tarafından katledildi".
- MC reorders arguments with %1$s/%2$s; MS-TR notes unnumbered placeholders must keep their order.
- CLDR plurals: cardinal one (n = 1) / other; ordinal: other only. Nouns after a numeral are singular (MS-TR), so "%d altın" fits every number.

## Text expansion
- LD: allow up to 30% for English → Turkish; buttons and menu items are the hardest.
- W3C (IBM averages, all European languages): 1–10 source characters → 200–300% of the source length; 71+ → 130%.

## Encodings (CP, DOS, LCID)
| Code page | Turkish letters |
|---|---|
| CP437 | has ç Ç ö Ö ü Ü â î û; lacks ğ Ğ ı İ ş Ş Â Î Û |
| CP850 | adds ı (D5), Â Î Û; lacks ğ Ğ İ ş Ş |
| CP857 | all; ı 8D, İ 98, ğ A7, Ğ A6, ş 9F, Ş 9E; differs from CP850 at 11 codes; D5 E7 F2 undefined |
| cp1254 | all; = cp1252 with Ğ D0, İ DD, Ş DE, ğ F0, ı FD, ş FE; “ ” ’ — … at 93 94 92 97 85; no ₺ |
| ISO-8859-9 (Latin-5) | = ISO-8859-1 with the same six swaps; no “ ” — … |
- MS-DOS 6.22: Turkey 090, code pages 857 and 850, EGA2.CPI, KEYB tr with keyboard IDs 440 and 179 (DOS).
- Windows: tr-TR LCID 0x041F; ANSI cp1254, OEM CP857 (*unverified* here for the OEM pairing on modern Windows).
- Keyboards (KBD): Turkish Q 0000041F, Turkish F 0001041F. On Turkish Q the US I key types ı, the US ' key types i, US ; is ş, US / is the period (CLDR keyboard data). Q is the more common layout (WP-KB).

## Locale formats (CLDR unless noted)
| Item | tr-TR |
|---|---|
| Number | 1.234,5 (TDK, NF-TR; CLDR groups four digits too) |
| Percent | %50 (CLDR %#,##0; TDK %25; MS-TR) |
| Currency | CLDR ₺1.234,56; everyday and NF-TR "lira" / "TL" after the number |
| Short / long date | 31.12.2026 (d.MM.y) / 31 Aralık 2026 Perşembe; months and weekdays lowercase unless a specific date (NF-TR: eylülün, 17 Aralık'a) |
| Time | CLDR HH:mm (18:30); TDK and NF-TR write 18.30 (17.30'da) |
| Ordinals | 15. or 15'inci, never 8.'inci (TDK); II. Dünya Savaşı, XX. yüzyıl |
| Quotes | CLDR “ ” then ‘ ’; NF-TR straight " " then ' '; MS-TR straight quotes |
| Distributives | ikişer, not 2'şer (TDK) |

## Subtitles (NF-TR, NF-GEN)
- 2 lines max, one line unless over the limit; font sized for 42 characters; pyramid or rectangular shape.
- Reading speed: adults 17 cps, children 13 (SDH 20 / 17). Duration 5/6 s to 7 s.
- Break after gerunds, adverbs (daha, göre, önce), postpositions (için, dek) and punctuation; before conjunctions; keep gibi/diye with their phrase; never split noun/adjective or verb/auxiliary.
- Dual speakers: "-" with no space. Ellipsis U+2026; italics for transmitted voices, narration, inner voice, lyrics; suffixes on italic words are italic too.
- Numbers: one to nine in words, 10+ as numerals; more than six digits in words (Üç milyon, 1,5 milyar); scores as numerals. Currency spelled out. Time 00.30.
- Never censor profanity; match the source's strength.

## Game terms
| English | Turkish | Source |
|---|---|---|
| Settings / Options | Ayarlar (MC also for Options) / Seçenekler | STEAM, WES, MC, SPD |
| Controls / Controller | Kontroller / Kontrolcü | MC, STEAM |
| New Game / Continue | Yeni Oyun / Devam Et | SPD, WES |
| Save / Load / Loading | Kaydet / Yükle / Yükleniyor | WES, SPD, MC |
| Quit Game / Back to Game | Oyundan Çık / Oyuna Dön | MC, WES |
| Exit / Quit (app) | Çıkış | STEAM |
| Yes / No / Cancel / Back | Evet / Hayır / İptal / Geri | MC |
| Inventory | Envanter | STEAM, MC, SPD |
| Achievements | Başarımlar (Steam) / Başarılar (WES) | STEAM, WES |
| Quests / Journal | Görevler / Günlük | SPD |
| Level / Experience | Seviye / Tecrübe (MC, WES TP) or Deneyim (SPD) | MC, SPD, WES |
| Health / Max Health | Can or Sağlık / En Fazla Sağlık | SPD, MC |
| HP / XP (abbrev.) | YP / TP | WES |
| Attack / Armor / Strength | Saldırı (Saldır) / Zırh / Güç or Kuvvet | MC, SPD |
| Difficulty: Easy/Normal/Hard | Zorluk: Kolay/Normal/Zor | MC |
| Screenshot / Mouse | Ekran görüntüsü / Fare | STEAM, MC |
| Delete / Download / Upload / Install | Sil / İndir / Yükle / Yükle | STEAM, PS |
| You Died! | Öldün! | MC |
"Yükle" means load, install and upload; label context matters.

**D&D:** no current official Turkish edition was found (2014 or 2024 rules); Turkish players often keep English abbreviations. "Zindanlar ve Ejderhalar" appears as a translated title in a bookseller listing, edition unverified. Zırh Sınıfı (AC) and Can Puanı (HP) are common community terms, *unverified*.

**Fan translation scene (FAN):** volunteer and paid teams publish "Türkçe yama" patches (e.g. Hangar Çeviri, ApeX Çeviri); DonanımHaber hosts the main patch forum. Licences and quality vary; some patches are announced as machine/AI-assisted.

**U4:** many official Uncharted 4 Turkish subtitle lines were judged too literal; adapt colloquial speech to the characters' age and tone.

## False friends (WV)
actual ≠ aktüel (topical; actual = gerçek), apartment ≠ apartman (building; flat = daire), petrol (UK) ≠ petrol (crude oil; benzin), market ≠ market (shop). Also eventually ≠ eventüel (sonunda) (Lemon Academy list, secondary).

## Not yet confirmed by a source checked here
Which address form major official PC releases use in menus; Can vs Sağlık frequency in official releases; Turkish dubbing usage of "Majesteleri", "Lordum", "Leydim"; the F/Q mapping of DOS keyboard IDs 440 and 179.
