# Gameplay configuration layers

## EmuInfo

Per-class EmuInfo files can contain `Params`, `Streams` and `Tables`. A reaction code resolves to a named stream; its command/argument array is interpreted by native game code. These arrays are not ordinary Lua functions or animation keyframes.

Shared `emuinfo_core.lua` data includes class/command/reaction tables. Numeric array keys, class IDs, ordering and cross-references matter when rebuilding it. A per-character file can be correct while a shared registration remains incompatible.

## ToolSetTable

Toolsets can contain inventory slots, tools, actors, charge settings, aiming, munitions and action contexts. Inspect startup items, AutoEquip, CreationKey and ControlContext alongside the referenced resources.

## ProgressionTable

Progression supplies registration, base values, purchases, modifiers, grids and UI names. A purchased node is not proof that its tool/context/native activation route runs.

## PowerUp gadgets

The reviewed Baloo DNA separates animation aliases, blend times, skirt visibility, choreography selection/end cues and FourCC deactivation settings. Treat each as its own control path rather than assuming one universal special-duration timer.

## Status-effect registries

Different files configure base material swaps, skin shader changes, clone trails, hit effects, connected choreographies, state-triggered messages and splashes. These data files do not introduce arbitrary missing native engine implementations.

## Input control tables

The reviewed `controls/controls.zip` contains XLDB databases with input/layer references and condition expressions. These are control-routing data, not localization-only files. See [[XLDB Tables and Localization|XLDB-and-Localization]] for inspected evidence and the separate DCT language resources.

Related: [[Breeze Mod Findings|Breeze-Mod-Findings]].
