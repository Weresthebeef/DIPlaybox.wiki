# Character loading and dependency routing

This is a working research map. Specific editions and loaders can change registration paths and precedence.

```text
toy/character registration
  → actor record / DNAFile
  → preload/datamap entries
  → DNAX AgentGadgets
      → model package
      → animation project / SX / overrides
      → progression registration
      → toolset and abilities
      → audio and character-specific gadgets
```

Selection and presentation require their own roster rows, lock/unlock data, text and image references. Making a character selectable is not a complete gameplay restoration.

## Names that must agree

- Registered progression names versus the DNA progression reference.
- Toolset and tool identifiers versus startup/equip/context references.
- Identification hierarchy versus EmuInfo class registration.
- Reaction codes versus named streams and referenced animation aliases.
- Actor CreationKey/model/material identity for spawned props.
- UI reference names versus descriptors and texture payloads.

Global names can collide. A copied toolset retaining another character's identifiers can select the wrong items. Our restoration work has also shown that correct-looking registration can still fail because a cached/shared table or native path differs.

## Loader precedence

Record the loader, version, base modifications and active mod order. A CrabeLoader overlay is not identical to a Continuum installation that extracts archives, writes loose files and deletes original containers. Equal per-character files do not prove equal effective runtime content.

Use controlled captures to check which actor, graph, stream and bank are actually active. Keep static lookup results and live execution evidence separate.
