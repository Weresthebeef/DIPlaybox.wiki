# Credits and references

These projects build on years of Disney Infinity community research. **I do not claim to have created all the tools, discoveries, formats, or restored content documented here.** My contribution is collecting and comparing sources, developing and adapting tools, running experiments, testing results, and documenting what we learn.

Where another person's code, algorithms, metadata, assets, or research informed that work, their contribution should remain visible. A new interface or a port to another language does not make the upstream work mine.

This page covers DIPlaybox and the related AssetWiiUdio, Unity Toolbox, native animation viewer, and character-restoration research maintained by **Kurariahunter**. Inclusion is not a claim that every listed project is bundled, every contributor worked directly on these tools, or an upstream author endorses them.

- [[Research Source Ledger|Research-Source-Ledger]] records each source's contribution and the relationship to our work.
- [[Attribution Guide and Open Questions|Attribution-Guide]] records credit gaps and how to keep contributions traceable.

This is a working credit inventory, not a completed source-by-source license audit. Preserve original copyright and license notices with the code they cover; a thank-you list does not replace them.

## Research and implementation provenance

- DIPlaybox's archive implementation was adapted from the supplied `DI3Archives.cs`. Its original author/source and file-level terms are not established in the current record. This dependency must not be silently described as wholly original code.
- The retained `decode-tup.py` names **zzh8829** as author and **JiroTheOne** as updater. The local safe tuple decoder and BENT reader carry forward that research lineage.
- **LucasLhomme / DisneyInfinityCreator contributors:** scene/material/rigging comparisons and the supplied PC shader-layout table. Our `PcShaderProfiles.cs` uses Creator-derived metadata; this is a concrete data contribution, not just general inspiration.
- **LucasLhomme / CrabeLoader contributors:** the separate loader, virtual-file and Lua platform used by restoration mods and in-game research. We did not create its architecture. CrabeMenu is a separate related project.
- **Luigi Auriemma / QuickBMS and Disney Infinity BMS contributors:** archive extraction tooling and workflow. QuickBMS authorship does not establish the author of every script revision or later key change.
- **JiroTheOne and Cassinni4:** explicitly credited in the supplied Gateway/ActionRouter scripts used as research and porting references.
- **themadgoblin and original authors retained in those repositories:** model, texture, save, mesh-export and file-name research. Repository hosting/maintenance is distinguished from writing every file.
- **Hayden Snow / infinity-3-custom-models:** mesh buffers, skin/bind and material-format references.
- **TKFRvisionOfficial / Cars2 tools contributors:** BinaryTup scene-format comparison; the reviewed checkpoint records reference use rather than importing that Python implementation.
- **AboodXD / GTX Extractor contributors, and Exzap:** Wii U GX2/GTX texture and swizzling references/comparison tooling. The supplied README credits AboodXD for the tool and Exzap for swizzling help.
- **Vitorio Miliano / NFC Toys:** Disney Infinity NFC interoperability and key-generation documentation. Its sample `infsha.py` explicitly identifies the author and CC0 dedication.
- **Dolphin, Cemu, RPCS3, Cheat Engine, Unicorn and Capstone contributors:** portal/runtime references, emulator experiments, debugging, disassembly and isolated native-routine tooling.
- The native Lua viewer is a project implementation of reviewed Lua 5.1 parsing and literal-table reconstruction. Optional unluac is an external, user-selected tool; its source is not bundled by that feature.

Some distributions were obtained through repositories maintained or mirrored by **LucasLhomme** and **Darkcranio95**. Those links preserve discovery provenance; original authors named inside their files must also be credited.

## Breeze 1.2.4's own credits

The following is paraphrased from the supplied Breeze **1.2.4 `config.json`**. These are **Breeze's credits**, not a claim that all these people directly contributed to our viewer or wiki.

| Name as credited | Role stated by Breeze |
|---|---|
| Cassinni4 | Lead project developer. |
| Bread | Text Creator assistance, early developer-character work, and the Hall of Heroes fix. |
| satoru-kun | Gateway insight and the original character-creation graph. |
| Jumanji Alan | Help restoring Premium Buzz Lightyear, Doctor Strange, Spider-Gwen, Maui, Zurg and Peter Pan. |
| JiroTheOne | Gateway/character-addition script work with Cassinni4. |
| JohnLogostini | Existing Nexus Mods work used with permission, as stated by Breeze. |
| BeyondCarL | Custom Premium Elsa textures. |
| TheSithEternal | Zurg files. |
| GBA64 | Dory and Nemo files. |
| Chronis | UI for Zurg, Maui and Captain Marvel; character-description research. |
| Dasorik | Continuum port support. |
| maximilian | Language-file editing guidance. |
| ThatBrownBat | Video tutorials. |
| mrc | Beta testing and bug finding. |
| C.M.M. | Beta testing and bug finding. |

These statements record that release's attribution. They are not independent verification of permission for a different redistribution. Preserve the original distribution's fuller notices when carrying its work forward.

## Community help and research leads

Project notes retain leads and supplied comparison material associated with **Centacus**, **mrc**, and **Traveler Sun**: character behavior/comparison-file leads, late-update and cloth questions, and differences between motion families. Their specific artifact authorship and preferred public credit details are not fully documented yet. We do not assign them ownership of unidentified files or imply direct project membership.

Earlier notes associate **BeyondCarl** and **Eidan Yoson** with legacy importer/community research. The inspected `DisneyInfinityPC.py` entry point in the supplied Blender 2.49 package has no author header; these notes do not prove authorship of the entire package. The association is retained as an open attribution question.

The supplied PS3 file tree, mapping archives, Knowledge Explorer material, older importer packages and other research inputs also came from outside our implementation work. Where the original creator is unidentified, the ledger says so.

## Original game and animation creators

Disney Infinity's engine, assets and authored animations originate with **Avalanche Software, Disney, the game's developers and other respective rights holders**. Reading a game function, extracting a mesh or reconstructing its behavior is not authorship of the original material.

Retained animation-system references include creator descriptions by **Paul Mombourquette** and **Joe Percival**. A referenced horse-animation reel credits riggers **Jared Monsen, Joe Cosman and Nate Allison**. These helped contextualize intended behavior; they are not a published binary-animation specification. The ledger retains links and access limits.

## Project-specific work and AI assistance

Local work includes integration/interfaces, bounded readers/diagnostics, platform comparisons, executable/runtime investigations, test fixtures, controlled captures, viewer/export experiments and documentation. Individual components can still incorporate upstream research or adapted data. There is no blanket claim that every line or discovery is original to this project.

**ChatGPT/Codex has been used as an AI-assisted development and research tool**, including code drafting, debugging, analysis and documentation. Generated output still needs verification and attribution; AI assistance does not transfer credit for another person's work. Kurariahunter maintains the project and its credit records.

This is an unofficial community effort. Please report missing or incorrect attribution with a source, file or revision so the record can be corrected.

## Related primary projects and tools

These links are starting points and attribution, not claims that every linked project supports every format described here.

- [DIPlaybox repository](https://github.com/Kurariahunter/DIPlaybox)
- [unluac project](https://sourceforge.net/projects/unluac/)
- [Luigi Auriemma / QuickBMS](https://aluigi.altervista.org/quickbms.htm)
- [Disney Infinity Modding Tools](https://github.com/LucasLhomme/Disney-Infinity-Modding-Tools)
- [DisneyInfinityCreator](https://github.com/LucasLhomme/DisneyInfinityCreator)
- [RevOctane](https://github.com/zzh8829/RevOctane)
- [Dolphin source](https://github.com/dolphin-emu/dolphin)

## Snapshot evidence retained by the maintainer

The November 6, 2026 credit review uses retained source headers, earlier research notes, pinned community-tool comparisons, supplied Breeze credits, and public repository metadata. The related local Playbox build now has 71 passing checks; those tests do not establish original authorship of upstream work. The Breeze audit and Gateway source records are retained separately.

Those records support the scoped statements here. They do not replace independent testing or establish commercial redistribution rights for game assets or third-party tools.
