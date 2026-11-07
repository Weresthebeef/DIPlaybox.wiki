# DIPlaybox research wiki

DIPlaybox is a Windows archive browser for Disney Infinity research. This wiki documents file roles, verified structures, dependency chains and the limits of the available decoders.

This work builds on community tools, research and supplied material. See [[Credits and References|Credits-and-References]] and the [[Research Source Ledger|Research-Source-Ledger]] for original contributors and how their work was used.

**Research snapshot: November 6, 2026.** The public repository README currently describes the archive-only prototype. A newer local development build adds the Lua viewer described here; do not assume every feature below is included in the public branch or a downloadable release.

## Start here

- [[File Format Index|File-Format-Index]] — extensions, roles and what is actually decoded.
- [[Viewer Support|Viewer-Support]] — published baseline, local Lua update and proposed viewers.
- [[Lua and DNAX|Lua-and-DNAX]] — source, compiled configuration and encrypted literals.
- [[SX and SLNG|SX-and-SLNG]] — why engine scripts need their own inspector.
- [[Character Loading|Character-Loading]] — registration, blueprint, gameplay and presentation references.
- [[Breeze Mod Findings|Breeze-Mod-Findings]] — content-backed observations and installation order.

## Formats and systems

- [[Archives and Extraction|Archives-and-Extraction]]
- [[OCT Containers|OCT-Containers]]
- [[Animation Aliases and Graphs|Animation-Aliases-and-Graphs]]
- [[Meshes and Skinning|Meshes-and-Skinning]]
- [[Materials and Textures|Materials-and-Textures]]
- [[Audio and Video|Audio-and-Video]]
- [[Gameplay Configuration|Gameplay-Configuration]]
- [[XLDB Tables and Localization|XLDB-and-Localization]]

## Research standards

Each page distinguishes a known file role from a decoded binary layout and from runtime-verified behavior. A recognizable string or file extension does not establish a complete parser.

- [[Evidence and Method|Evidence-and-Method]]
- [[Contributing Research|Contributing-Research]]
- [[Credits and References|Credits-and-References]]

The wiki contains explanatory notes and small field examples, not game archives, character assets or full decompiled game scripts.
