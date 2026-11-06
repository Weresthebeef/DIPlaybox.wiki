# File format index

Status applies to our reviewed specimens, not every platform or game revision. **Inspect** means readable metadata, references or structure; **decode** means a reviewed payload layout; **runtime-verified** requires a controlled game or viewer test.

| Extension | Observed role | Current research status |
|---|---|---|
| `.lua`, `.luac` | Lua source or compiled Lua chunks; strings may also be encrypted | Lua 5.1 literal tables decoded; function scripts need bytecode inspection or a fuller decompiler |
| `.dnax` | Entity blueprint and AgentGadgets configuration | Many specimens are compiled Lua 5.1 tables; not a universal main-script format |
| `.sx` | Compiled engine script, including animation-tree logic | Representative animation script has `SLNG` signature; complete decompilation not established |
| `.xldb` | Binary table/database resources; reviewed controls specimens contain input routing and conditions | `XLDB` signature verified; not a localization-only format; complete typed editor/writer not established |
| `.dct` | Dictionary/string-ID resources in the reviewed main language archive | Language/platform-named members inventoried; variant-specific decoding and writing need separate validation |
| `.oct` | Native scene, model or animation container depending on contents | Reviewed structures, meshes and animation channels have working research parsers; variants remain |
| `.bent` | Animation alias table in inspected character packages | Aliases and referenced clip/blend assets can be followed |
| `.banm` | Blend-animation definitions and references | Useful content inspection; not every blend/runtime mode is established |
| `.animtree`, `.animtreeproject`, `.animtreeoverrides` | Animation graph definitions, projects and overrides | Inspect readable definitions and cross-references; graph execution is a separate problem |
| `.vbuf`, `.ibuf` | Vertex and index buffer payloads | Layout comes from the associated scene/shader metadata; buffers are not self-describing models |
| `.mtb` | Material bundle or texture-reference descriptor, depending on resource type | Reviewed material/sampler/TEXB structures; unresolved shader layouts must be reported |
| `.tbody`, `.tstream` | Texture bodies/streaming payloads | Many PC bodies contain DDS; platform and streaming variants require inspection |
| `.dds`, `.png`, `.jpg` | Image formats | Decoder capabilities still depend on compression/pixel format |
| `.bmx`, `.btx` | Behavior/controller-related resources in reviewed workflows | Structured inspection may be possible; detailed semantics are not universal |
| `.bnk` | Often Wwise audio-bank data; inspect bank/header variant | Bank/event/media routing must be resolved; not a video container |
| `.bk2` | Bink video | Identify by signature; playback is a separate feature |
| `.kb2` | Unconfirmed extension in the supplied description | Inspect a real specimen instead of assuming it is a Bink alias |
| `.ap`, `.mer`, `.mtc` | Companion resources seen in choreography packages | Contents vary; many reviewed AP files are empty placeholders |
| `.chd`, `.dat`, `.bin` | Context-dependent binary resources | Extension alone is insufficient; no general-purpose full decoder is claimed |

## Common corrections

OCT is not just an object configuration file. BENT is not generally the raw keyframe stream. A DNAX can select systems without implementing them. A PC DDS-bodied texture does not establish the Wii U texture layout. Bank registration does not prove audio media exists or plays.

See [[Evidence and Method|Evidence-and-Method]] before adding a new extension description.

See [[XLDB Tables and Localization|XLDB-and-Localization]] for the controls-versus-language distinction and specimen evidence.
