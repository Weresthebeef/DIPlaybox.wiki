# Lua and DNAX

## Identify the bytes first

A `.lua` filename may contain plain source, compiled Lua bytecode or compiled code with encrypted string literals. A reviewed compiled Lua 5.1 chunk begins `1B 4C 75 61 51` (`ESC Lua`, version 0x51).

DNAX specimens commonly use the same compiled Lua format to store entity blueprints. For example, the reviewed Baloo DNAX decodes to a `DNA` table containing `AgentGadgets`. DNAX is not evidence that every entity has a single main Lua script.

## What native literal decoding recovers

The local DIPlaybox decoder supports reviewed Lua 5.1 layouts: little/big endian, four-byte instructions/integers, four/eight-byte size_t and floating-point number layouts. It validates lengths, counts, depth and trailing bytes. Numeric and string keys remain distinct; binary strings use byte-preserving escapes.

Supported constructor operations produce readable table assignments. This suits many EmuInfo, toolset, progression and DNAX resources. Function calls, control flow and nested function prototypes trigger an explicitly labelled bytecode/constants fallback.

Illustrative structure, not a complete game file:

```lua
DNA = {
  AgentGadgets = {
    Identification = { Name = "ExampleCharacter" },
    Progression = { FileName = "IN3_ExampleCharacter" },
  },
}
```

## Reading AgentGadgets

Fields observed in character workflows select identification hierarchy, model, animation graph/script/overrides, progression, toolset, audio and character-specific gadgets. The selected system still needs its referenced files and native implementation.

For reviewed Baloo data, AnimTree points to the Biped project and shared `characters/animtreescript.sx`, with a Baloo override file. This identifies a dependency; it does not decode the SX program.

## Decompilation and encryption are separate

unluac can be used as an external source decompiler, but reconstructed source is not automatically a byte-identical or behavior-equivalent round trip. It also does not automatically decrypt the engine's encrypted Gateway/ActionRouter literals.

Prior crypto research preserves uncertain numeric/boolean payloads as bytes rather than guessing their meaning. Do not convert every opaque constant to text merely because some string values decrypt successfully.

Related: [[SX and SLNG|SX-and-SLNG]], [[Gameplay Configuration|Gameplay-Configuration]], [[Evidence and Method|Evidence-and-Method]].
