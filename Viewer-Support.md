# DIPlaybox viewer support

## Public repository baseline

The README inspected on November 6, 2026 documents archive browsing, filtering, extraction, tests and ordinary ZIP editing. It does not yet document the newer Lua viewer. Check the actual commit/release rather than treating this wiki as a release announcement.

## Tested local Lua update

- Open loose Lua/configuration files, or view a selected archive member directly.
- Double-click `.lua`, `.luac`, `.dnax` or `.sx` members. An SX with an unsupported SLNG payload reports that limitation rather than becoming Lua source.
- Read-only Lua, bytecode, constants and bounded hex tabs.
- Syntax highlighting for keywords, numbers, quoted/long strings and line/long comments.
- Search, copy and export a text copy. No bytecode compilation or archive replacement.
- Native Lua 5.1 literal-table reconstruction with preserved numeric/string key types.
- Optional user-selected unluac JAR for fuller source decompilation; Java is required. No third-party decompiler is bundled.

The local build passed **24 automated assertions**, including little/big endian chunks, malformed input, literal arrays, real Baloo configurations, archive members, Unicode RTF text and keyword colour. Release build: zero compiler warnings/errors. Full interactive UI coverage and the optional external unluac action were not tested.

Input limit is 16 MiB. Generated text views are bounded at 8 MiB; screen previews show up to 1,000,000 characters. Hex shows the first 64 KiB. Exports are research copies, not verified recompiled game resources.

## Candidate next viewers

| Viewer | Useful first implementation | Limits to preserve |
|---|---|---|
| Structured tree | BENT aliases and reviewed graph/resource sections | Collapsed by default; unknown fields labelled |
| Material inspector | MTB sections, shaders, sampler bindings and texture IDs | Do not guess the colour sampler |
| Texture viewer | Supported DDS/TBODY/TSTREAM images and dimensions | Detect format and platform; resolve external streams |
| OCT inspector | Tree/metadata and supported model or motion payloads | Not all OCTs are meshes or animations |
| Dependency browser | Click through alias, blueprint, tool and UI references | Unresolved links remain visible |
| SX inspector | SLNG header, strings/references and reviewed instruction data | No claim of complete source decompilation |

Existing AssetWiiUdio/native-viewer research makes these plausible additions. It does not mean they are already integrated into DIPlaybox.
