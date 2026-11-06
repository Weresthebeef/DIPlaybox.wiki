# XLDB tables and localization

## Important distinction

**XLDB is not established as a localization-only format in Disney Infinity.** Our inspected PC controls archive contains six `.xldb` files for avatar, mount and UI input routing. In the same installation, `lang/main/main.zip` contains 58 `.dct` members and no XLDB members.

The proposed expansion “XLF (XML Localization Interchange File Format) Localization Database” is **unverified**. Do not present that expansion, an XML origin, or universal localization semantics as a decoded specification.

## What the controls specimens establish

The binary signature is ASCII `XLDB` (`58 4C 44 42`). The reviewed avatar control sample contains:

- A compact sequence of `s`, `i` and `f` characters followed by the text `Control Scheme`; its complete schema is not specified here.
- Input/layer references such as `Avatar_Controls_Inputs_Win32.gcm`, `Avatar_Controls_Layer_Biped.gcm` and `Avatar_Controls_Layer_Default.gcm`.
- Boolean condition expressions involving game states and permissions, including `Allow_UseItems`, `Allow_UseForcePower`, `InCarry`, `RibbonMenu` and tutorial-disable flags.
- Companion suffix strings `.xlfl` and `.xlrw`; their presence is not a complete definition of those formats.

This is gameplay/input configuration rather than a table of translated menu sentences. XLDB may have other uses; each specimen needs its own schema and content inspection.

## Relation to our special-attack research

The Alice restoration investigation included changes to a cached controls table and controlled tap/hold activation tests. Control routing belongs in the dependency chain alongside toolsets, controller contexts and native activation routes. A skill-tree purchase or a valid attack asset does not ensure that the input table dispatches the required action.

The observed XLDB control use is useful evidence for that investigation. It does not establish that editing this format universally repairs every character or input issue. The inspected installation already contains research patches, so this page does not claim to describe pristine retail control contents.

## Where localized text was found

The inspected `lang/main/main.zip` inventory contains `.dct` resources such as:

- `polish_win32.dct`
- `frenchcanada_win32.dct`
- `japanese_win32.dct`
- `stringids_plala.dct`

These are the dictionary/string-ID resources to investigate for localized character names, descriptions and prompts in this installation. An inventory alone does not establish every DCT field, its hash algorithm, its character encoding, or a safe writer. Do not assume all text lookups originate in DNAX; Lua/UI/progression and native systems can also reference text identifiers.

For restoration work, follow the actual identifier from the progression/UI resource into the appropriate dictionary and language variant. Preserve IDs, encoding and unrelated entries; validate the result in the game. A correct text label does not supply missing gameplay assets or code.

## Extraction, viewing and editing limits

Archive extraction and resource decoding are separate steps. A successful QuickBMS or archive-reader extraction gives the resource bytes, not necessarily readable source or an editable XML document.

DIPlaybox does not yet have a dedicated complete XLDB or DCT editor/writer. A future XLDB inspector should show validated header fields, table/column information, row values and references, with unknown fields retained. A localization viewer should separately identify the reviewed DCT variant and show ID-to-text mappings only after that layout is validated.

Do not use an unrestricted text replacement on a binary database: changing byte lengths can invalidate offsets, counts or references. An editable round trip needs its own verification and fresh game tests.

## Evidence snapshot

The maintainer retained a November 6, 2026 read-only inspection report:

| Specimen | Observation |
|---|---|
| `controls/controls.zip` | Six members, all `.xldb`, with `XLDB` signatures and control-related tokens |
| Reviewed `avatar_controls_win32.xldb` research copy | 187,788 bytes; SHA-256 `a8cfd2267e2f8d6e49c1f5e56287284f96d29e7c176e7d25920302027dacbb51` |
| `lang/main/main.zip` | 58 `.dct` members; no `.xldb` members |

Descriptions of XLDB as localization-only, or claims that a particular restoration mod edits XLDB localization records, need supporting specimens or implementation evidence. Those specific claims remain unverified here.

Related: [[File Format Index|File-Format-Index]], [[Gameplay Configuration|Gameplay-Configuration]], [[Character Loading|Character-Loading]], [[Evidence and Method|Evidence-and-Method]].
