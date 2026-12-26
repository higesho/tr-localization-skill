# Case index by engine and technique

Use these tables to find earlier work on the same engine or with the same technique as a new title. Wherever a reference file cites a title in parentheses, the concrete technique is described there.

> **Note.** These titles were localized into **Japanese**. The engine-specific techniques (injection method, hook points, file formats, archive rebuilding, test harness) transfer directly to a Turkish patch. The encoding and font notes do not: Japanese needed double-byte encodings, large glyph sets and hi-res overlays, while Turkish needs only a handful of single-byte Latin letters (ç ğ ı İ ö ş ü), usually added to the game's own font, plus Turkish-aware case conversion. See encoding-fonts.md for the Turkish side.

## DOS games under DOSBox (winmm.dll proxy in the DOSBox folder)
| Kind | Titles | Main techniques |
|---|---|---|
| Gold Box (Turbo Pascal, ECL scripts) | Pool of Radiance and the other Gold Box games | Unpack EXEPACK inside the DLL, allocate glyph codes dynamically (LRU) for characters the font lacks, keep hotkeys |
| Krynn / Dark Sun (Borland, GFF, 7-bit compression) | Champions / Death Knights / Dark Queen of Krynn, Dark Sun 1/2 | Do not translate command words compared with strcmp, do not translate while button rows are assembled; 7-bit text cannot hold Turkish letters directly, so they need escape or remapped codes |
| Westwood | Eye of the Beholder 1/2, DragonStrike, Lands of Lore | Draw-time FNV hash table, two-character dictionary, voice file names derived from the English name |
| SSI Watcom LE games | EoB3 (AESOP), Dungeon Hack, Menzoberranzan | LE analysis, turn every movsx site into a callback |
| Dragonlance silver box | Shadow Sorcerer, Dragons of Flame, Heroes / War of the Lance | QuickBASIC EXEPACK, 7-bit data, Mode X sprites |
| GPL (Mac NFNT fonts) | Al-Qadim | Move strings to unused space, there are two wrap functions |
| DreamForge | Ravenloft (both games) | Prose drawn in a 320x400 mode with a custom font, do not hook a shared exit point |
| Other SSI | Spelljammer, Stronghold, Fantasy Empires, DeathKeep | Tail-shared strings, VROOMM overlays, subtitles for DM voice, Smacker subtitles |
| Hi-res overlay | Arena, Drakkhen, Master of Orion | Draw 12–16 px text over the scaled screen (needed for Japanese; for Turkish usually only if the original font is too small to show İ Ğ and the cedillas) |
| LE string relocation | Heroes of M&M 1/2, X-COM UFO / TFTD | Rewrite fixups, place strings after vsize, NOP the uppercasing operation (also what breaks Turkish letters and the i/İ, ı/I pairs) |
| LBX image redraw | Master of Orion 2, Battle at Antares (Godot) | Image frame format, read length limits from the exe, keep glyph codes fixed |
| TSR COM + DAT | Might and Magic 2/3, Ultima V | In-place strings under fixed lengths, fields that show only the first N bytes (class initials) |
| OpenGL proxy | Ultima II | Match 8x8 glyphs and replace them |
| inXile DOSBox | Wasteland | Redraw paragraph images, glyph ring |
| wing32.dll (Win3.x) | Wizardry 7 Gold | Do not translate answer lists |
| ROM under an emulator | Dragon View (SNES) | Patch the ROM in memory, RAM layout table |
| Sierra SCI (SCI0 parser, SCI1.1, SCI32) | Quest for Glory 1-4 | Insert strings before the relocation table, rebuild the message map, command picker for the parser, one DLL for four games |
| MicroProse, New World Computing | Darklands, Planet's Edge | Search-based DOSBox addresses, private copies of the executables, 12-16px overlay |
| Dynamix | Betrayal at Krondor | Repacked dialogue files, file positions in command arguments |
| id Software (LZEXE, EGAGRAPH) | Commander Keen 1-5 | Hash lookup, tiles redrawn at 16x16 |

## Builds from modified source
| Title | Main techniques |
|---|---|
| fheroes2 | Custom text encoding, glyphs generated on demand, GPL source shipped with the release |
| ScummVM (Xeen) | Modify the engine itself |
| Orion2 Re (GPL) | `Tr()` at call sites, translated override layer, source included |

## Windows-native games (proxy DLLs and hooks)
| Method / engine | Titles |
|---|---|
| dinput.dll, replaced draw functions | Arcanum |
| wsock32, nine draw functions, HD Mod support | Heroes of M&M 3 |
| Build glyphs in the game's own font format | Heroes of M&M 4 |
| version.dll, replaced font APIs | Divine Divinity, Beyond Divinity |
| dinput8.dll, D3D9, custom text encoding | Dungeon Lords |
| Swap fonts in the font setup function | Demon Stone |
| Find hook sites by pattern search | Dragonshard |
| DWrite.dll | Temple of Elemental Evil |
| dsound.dll, Bink subtitles | Fallout Tactics, Hexplore |
| Display-time template matching | IVAN |
| Wrap/uppercase hooks, translation kept in external user-editable files | Darkest Hour |
| SDL_ttf, PhysicsFS | Dungeons of Dredmor |
| BlitzMax, XOR image diffs | Eschalon Book I/II |
| Comparison with the drawn log | Geneforge, Avernum |
| PUA labels | Grimoire |
| Relocating the exe string pool | X-COM Apocalypse |
| Sprite fonts | X-COM Interceptor |
| Unreal Engine 1 | X-COM Enforcer |
| Atlases, movie subtitles, SteamStub | SpellForce 1/2 |
| RTTI vtables, DirectShow subtitles | Divinity II |
| Bink IAT subtitles, GL | Knights of the Old Republic 1/2 |
| Masked pattern search, everything found at startup | Eschalon: Book I/II/III, Queen's Wish 1/2, Two Worlds, X-Tension, X: Beyond the Frontier, X2, X3 |
| Hooks by export name or import name | Gothic 3, Gothic 3: Forsaken Gods, Rune Classic (Unreal Engine 1), Two Worlds II |
| ZenGin (wsock32/winmm proxy, compiled script text keyed by source line) | Gothic, Gothic II |
| DirectDraw + GDI, or OpenGL with bitmap fonts | Geneforge 2-5 |
| GDI functions replaced through the import table | Return to Krondor, The Longest Journey |
| Resource API replacement, own line breaking | Sacred Gold |
| UTF-16 text file merged at load, subtitles over cutscenes | Arx Fatalis |
| Merged text file at load, bitmap map labels | Divinity: Dragon Commander |
| Archive directory pointed at virtual data | Dreamfall: The Longest Journey, ArcaniA |
| SCUMM and its remakes, bundled ScummVM, GrimE | LOOM, Monkey Island 1-4 |
| Lua engine, subtitles added for voice without text | Battlestations: Midway, Battlestations: Pacific |
| Own engine, text looked up by hash, image diffs | Capitalism II, Silver, The Quest, Din's Curse, Prince of Qin, Port Royale 2 |
| Glyph positions stored in saves (append-only order) | Silent Storm, Silent Storm: Sentinels |
| Asura (.asr text and fonts rebuilt in a cache) | Sniper Elite, Sniper Elite V2 |
| Override archive built on first launch | HELLGATE: London |
| Win32 SCI successor, GDI glyphs, movie subtitles | Quest for Glory V |
| Win32, movie subtitles | Betrayal in Antara |

## Newer engines
| Engine | Titles |
|---|---|
| Infinity Engine EE (no DLL, WeiDU) | Baldur's Gate EE / SoD / EET, BG2EE, Icewind Dale EE |
| Eclipse (override folder, TLK) | Dragon Age: Origins |
| Unreal Engine 3 (Localization folder) | Might & Magic Heroes VII |
| Custom archives, Scaleform | Might & Magic Heroes VI |
| pak priority | Heroes of M&M V |
| Unity IL2CPP | Wasteland 3 |
| Unity | Wasteland 2 |
| Unity Mono + C# DLL | Fallout Shelter |
| Telltale | Back to the Future |
| Electron | Emerald Woods |
| Virtools (GDI drawing; subtitles wrap only at spaces) | Syberia |
| Virtools (the font only breaks on the two-character literal "\n"; images live in .syb files, hook VxBigFile::Find) | Syberia II |
| Unity Mono (version.dll + embedded C# DLL; old TMP font assets replaced wholesale) | Syberia 3 |
| Unity 2022 Mono x64 (version.dll + embedded C# DLL, Harmony shipped with the game; display-time template translation; generated history text is translated by extracting sentence skeletons and parts from the code into a DF-style template table, lazily loaded with an anchor-word index; hook targets found by name and argument shape, and IL member-reference comparison lets one DLL support several game versions) | Caves of Qud |
| id Tech 3 | Return to Castle Wolfenstein, RealRTCW |
| LEGO TT (ft2 fonts, DAT) | LEGO games |
| Online games (watch the EULA) | Elite Dangerous |
| SteamStub, in-memory tables | Mystara HD |
| Unity IL2CPP, classes and methods found by name | Five Dates, Ten Dates |
| Unity Mono with Utage (text columns rewritten in memory) | Rail of Mobius |
| Unity Mono with NGUI (hard-coded English replaced at the wrap stage) | Dreamfall Chapters |
| KEX remasters and the original engines (console files and pak merged in a cache) | Quake, Quake II |
| id Tech 3 without code changes (in-memory pk3) | Quake III Arena |
| Positech engine (official translations folder, Pango) | Democracy 3 |
| SBCL Lisp image (scripts loaded through the game's own LOAD) | Jettatura |
| inkle engine (Objective-C, content replaced by index) | Sorcery! 1-4 |
