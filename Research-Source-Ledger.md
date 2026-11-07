# Research source ledger

**Adapted** means code, logic or metadata carried forward. **Reference** means studied/compared. **Tool** means a separate program used. **Input** means supplied files or leads. Local components reused between our tools still inherit their upstream provenance.

A repository owner/uploader is not automatically every file's author. Current links do not replace retained historical files/commits. Unless specified, source-file licensing still needs review; an absent license field is not a public-domain declaration. This ledger is not a compatibility or redistribution approval.

## Containers, meshes, materials and textures

| Source / people | Relationship and contribution | Evidence / limits |
|---|---|---|
| [decode-tup.py](https://github.com/LucasLhomme/Disney-Infinity-Modding-Tools/blob/main/(OLD)%20.BENT%2C%20.OCT%2C%20.MER%20Converter/decode-tup.py) — zzh8829; updated by JiroTheOne | **Reference / Adapted.** Tuple grammar, local safe decoder, BENT viewer lineage and OCT comparisons. | Both names appear in the retained source header. Preserve them in derived readers. Exact source-file terms unresolved. |
| [RevOctane](https://github.com/zzh8829/RevOctane) — zzh8829 | **Reference.** `revoctane.py` / `log2.txt`; ClipData, ClipDataBlock, LayerBind, ConnectionTemplate and related animation structures. | Current repository declares MIT. Preserve revision-specific notices. This reference does not establish full animation decoding. |
| [DisneyInfinityCreator](https://github.com/LucasLhomme/DisneyInfinityCreator) — LucasLhomme/project contributors | **Reference / Adapted metadata.** Scene/skin/material and character-output comparisons; PC shader record sizes and sampler offsets from supplied `shader_layouts.json`. | Supplied review records 161 layouts. Local `PcShaderProfiles.cs` explicitly identifies this origin. File-level terms not established; do not label this table an original project discovery. |
| [infinity-3-custom-models](https://github.com/haydensnow/infinity-3-custom-models) — Hayden Snow/contributors | **Reference.** Buffer layouts, skin palettes, bind matrices and material investigation. | Existing converter notes document format comparison rather than a Python-source port at that checkpoint. |
| [Cars2TheVideoGameModding / C2DITools](https://github.com/TKFRvisionOfficial/Cars2TheVideoGameModding) — TKFRvisionOfficial/contributors | **Reference.** BinaryTup flags, hierarchy, widths, references and payloads. | Retained tree `4a2fa295f2b071fdeb2ebdae42588b8b1ad00c3b`; October 27 review records no import of its Python implementation. Current metadata declares Apache-2.0. |
| [Darkcranio95's tools](https://github.com/Darkcranio95/Disney-Infinity-Modding-Tools) and [LucasLhomme's fork](https://github.com/LucasLhomme/Disney-Infinity-Modding-Tools) | **Reference / distribution provenance.** Legacy tuple readers, PS4 MTB and archive/repacking research. | Retained comparison tree `ea24803d66b3b5b58180563750d6ecf491082a7b`. Current metadata identifies the latter as a fork. Credit original file authors as well as hosts. |
| Legacy Blender 2.49 Disney Infinity importer package — author unresolved | **Reference.** `DisneyInfinityPC.py`, `newGameLib`, skeleton/bind/influence research. | [Distribution lead](https://reshax.com/files/file/1699-blender249disneyinfinity3pcoct2015-11-14zip/). The inspected entry point has no author header. Earlier BeyondCarl/Eidan Yoson associations do not prove package authorship. |
| [GTX Extractor](https://github.com/aboood40091/GTX-Extractor) — AboodXD; Exzap credited for swizzling help | **Tool / Reference.** GX2/GTX conversion, layout investigation and comparison outputs. | Supplied v5.4 headers identify AboodXD and GPL-3.0-or-later; README credits Exzap. Our native viewer supports a narrower reviewed subset. “Native” is not a claim that texture research began here. |
| Unity static converter → AssetWiiUdio → DIPlaybox preview | **Local lineage.** Readers, decoding, shader profiles, rig and normal handling carried between tools. | Inherits the external sources above. Wii U profiles were recovered from game shader metadata; PC profiles use Creator-derived data. A local filename is not proof of independent origin. |

## themadgoblin's tools and datasets

Selectively cached/compared October 15, 2026. The retained review records source inspection, not running every tool or incorporating every implementation. Original authors and file-level notices remain relevant.

| Project | Contribution | Retained commit / status |
|---|---|---|
| [DI3ModelConverter](https://github.com/themadgoblin/DI3ModelConverter) | Static mesh conversion/reverse experiments; its reader credits zzh8829. Not complete skeletal-animation export. | `a956d107e72227e8fde4e5a69c6435634093fa3a` |
| [DI3TextureExtractor](https://github.com/themadgoblin/DI3TextureExtractor) | Embedded textures and global two-hex texture-archive lookup. | `54400f9d56e2c0b06358e658121eec5d03e23775` |
| [DI3SaveGameEditor](https://github.com/themadgoblin/DI3SaveGameEditor) | Disk-save containers, compression, integrity and screenshots; not NFC XP offsets. | `fb3ba4425b80c1255a6dabeda51dbcdb58689838` |
| [DI3-blenderExporter-ibuf-vbuf](https://github.com/themadgoblin/DI3-blenderExporter-ibuf-vbuf) | Static buffer writing, UV seams and triangulation; not a complete OCT/animation writer. | `c4a33755c6a2005febe0765884b57fa76229ddf6` |
| [DI3TextureNames](https://github.com/themadgoblin/DI3TextureNames) | Texture-name/ID candidates, not all applied or verified. | `4a9730b49fdf206084d743b4248744a4cddd707f` |
| [DI3ListOfAllFiles](https://github.com/themadgoblin/DI3ListOfAllFiles) | File/path inventory lead/dataset, not claimed as independently recovered here. | Specific consumed revision/use still needs pinning. |

## Archives, scripts and restoration

| Source / people | Relationship and use | Evidence / limits |
|---|---|---|
| [QuickBMS](https://aluigi.altervista.org/quickbms.htm) — Luigi Auriemma; Disney Infinity BMS contributors | **Tool / Reference.** Archive extraction and supplied BMS comparison. | Supplied script header identifies DI3 script `0.2.2a` and QuickBMS. Verify the script author/revision separately from the program and later changes. |
| Supplied `DI3Archives.cs` — original author unresolved | **Adapted source.** DIPlaybox archive implementation. | Existing README records the dependency, but original author, source URL and file-level terms are not identified. Do not relabel as wholly original. |
| Gateway/ActionRouter package — JiroTheOne and Cassinni4 | **Reference / ported behavior.** AES/Lua-literal inspection and crypto tooling. | Source attribution retained; ZIP SHA-256 `0e831b64e2e9b0d099e41bd77e9ff68b3b88cabbeb5a047affa966a57dab806f`. File-level terms still need confirmation. |
| [CrabeLoader](https://github.com/LucasLhomme/CrabeLoader) — LucasLhomme/contributors | **Tool / platform.** Lua/VFS environment for mods and in-game research. | Current project declares GPL-3.0. This separate loader's architecture is not our invention. |
| [CrabeMenu](https://github.com/LucasLhomme/CrabeMenu) — its maintainers/contributors | **Related interface/platform reference.** | Separate project; do not conflate it with our panels or with the loader. |
| Breeze 1.2.4 — Cassinni4 and credited contributors | **Input / Reference.** Existing restoration content, configuration and installation rules used for comparisons/trials. | Full supplied credits appear on the Credits and References page. Identify Breeze-derived trial files explicitly; file ownership/terms remain distinct. |
| [Continuum Mod Manager](https://github.com/dasorik/continuum-mod-manager) — Dasorik/contributors | **Tool / Reference.** Breeze packaging and ordered install behavior. | Current metadata declares GPL-3.0. A CrabeLoader overlay is not automatically equivalent to that installer. |
| [Anyone Can Cook II](https://github.com/AaBysT/Anyone-Can-Cook-II-Any-Character-in-Any-Playset-Mod-for-Disney-Infinity-3.0) — AaBysT/contributors | **Reference lead.** Character/playset routing. | Not a claim that its whole implementation is bundled or solves missing native animation code. |

## NFC, runtime tools and intended behavior

| Source | Contribution | Evidence / limits |
|---|---|---|
| [NFC Toys interoperability](https://nfc.toys/interop-inf.html) / [workflow](https://nfc.toys/workflow-inf.html) — Vitorio Miliano | NFC interoperability/key-generation reference. | The page identifies `infsha.py`'s author and CC0 dedication; do not extend that to unrelated files/assets. |
| [Dolphin](https://github.com/dolphin-emu/dolphin) / contributors | Virtual portal, identity/block implementation reference and emulator tooling. | Studying emulator code does not make it our original implementation. |
| [Cemu](https://github.com/cemu-project/Cemu), [RPCS3](https://github.com/RPCS3/rpcs3) / contributors | Console runtime/extraction/debug experiments. | Keep completed tests, source patches and failures distinct. Not bundled engine reconstructions. |
| [Cheat Engine](https://www.cheatengine.org), [Unicorn](https://github.com/unicorn-engine/unicorn), [Capstone](https://github.com/capstone-engine/capstone) | Live bridge/captures, isolated native calls and disassembly. | Local research imports Unicorn/Capstone. The native instructions examined originate in the game. Retain dependency notices when distributing dependencies. |
| [unluac](https://sourceforge.net/projects/unluac/) / maintainers | External Lua decompiler; optional user-selected JAR in DIPlaybox. | Not bundled by the local viewer feature. Record the version/notices if distributing a copy. |
| [Game Anim](https://www.gameanim.com/2016/05/16/disney-infinity-animations/); [Paul Mombourquette run reel](https://vimeo.com/166218404) / [horse sequence](https://vimeo.com/166535892); [Joe Percival reel](https://vimeo.com/171242422) | Creator descriptions of layered locomotion and hybrid animation. Horse reel credits Jared Monsen, Joe Cosman and Nate Allison. | Retained review used accessible descriptions, not a binary specification or full frame analysis. Some pages were inaccessible on rechecks. |
| ResHax, ZenHAX, VG Resource, GameBanana and Reddit discussions cited in project notes | Extraction, identifier, cut-content and behavior leads. | Keep post-level authors/links for specific observations; general community thanks does not replace identifiable tool-author credits. |

## Inputs with incomplete origin records

| Input | Current record |
|---|---|
| PS3 full-tree CSV; `mappings.7z`; Knowledge Explorer material | Supplied datasets; original creator, generating tool and revision not fully established. Not claimed as original datasets. |
| Legacy Blender importer package | Title/date retained; exact authorship/license unresolved. |
| Centacus and other community-supplied comparison material | Contributor/lead recorded; per-file creator/version/permission need clearer records. |
| Bulk Infinity reset script, NFC infographic and supplied guides | Research leads, not verified specifications or proof of authorship. Locate original sources before reproducing substantial material. |

See [[Credits and References|Credits-and-References]] and [[Attribution Guide|Attribution-Guide]].
