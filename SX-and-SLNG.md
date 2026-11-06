# SX and SLNG engine scripts

**Confirmed specimen:** `characters/animtreescript.sx` in the reviewed Breeze resources is 99,356 bytes and begins with the ASCII signature `SLNG` (`53 4C 4E 47`). It does not have the Lua chunk header.

Character DNAX AnimTree configuration can name this shared script along with an animation-tree project and character-specific overrides. That supports its animation/controller-script role.

## What we know versus what we can decode

- The script's role and references can be established from the surrounding blueprint/graph and reviewed executable research.
- Header sections, string/reference data and known instruction structures can support an inspector.
- A string dump alone does not establish function boundaries, argument types, branching or a working decompiler.
- The Lua literal decoder must not interpret an SLNG file as compiled Lua.

We are not declaring that every `.sx` across every platform/version uses the same layout. Record the actual signature, byte order, build and callers for each new specimen.

## Next research steps

1. Document bounded header/section layouts from multiple files.
2. Resolve script references against DNAX and graph files.
3. Map loader/interpreter routines to validated instruction fields.
4. Capture input/output behavior for a known script operation.
5. Add instruction/section viewing before claiming high-level decompilation.

Knowing what a script controls and recovering its executable semantics are different milestones.
