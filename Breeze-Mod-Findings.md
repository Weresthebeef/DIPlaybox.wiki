# Breeze 1.2.4: content-based findings

Read-only audit snapshot: **62,468 supplied resource files**, **85 install actions**, **6,350 content-inspected configuration/script/graph/AP resources**, and **50 members** in the replacement data.zip.

Of the inspected configuration/script resources, 4,318 were decoded as Lua 5.1 literal tables. Other resources included source text, constants-only chunks, binary formats not decoded and large resources receiving bounded inspection. The complete inventory must not be described as 62,468 fully decoded formats.

Comparisons against the current PC installation found 1,099 identical, 209 different and 43 unresolved configuration targets. That installation already contains earlier research patches; these are not differences against a pristine retail copy. Different bytes can also reflect compilation, formatting or serialization.

## Baloo reaction routes

Reviewed `emuinfo_av_baloo.lua` uses class ID 83 and includes these mappings:

| Reaction | Stream |
|---|---|
| `pwra` | `groundair-rb-powerupattack` |
| `pwre` | `powerupend` |
| `pwrc` | `powerupattackcancel` |
| `pwrh` | `powerupattackhold` |

The per-character EmuInfo and Baloo toolset were identical to current loose PC copies in this audit. Recopying an identical file alone does not establish a lifecycle repair.

## Authored PowerUp settings

Baloo DNAX contains `ClipParameterName=Powered_Up`, `VisibleNodeAttribute=SkirtVis`, `VisibleNodeControl=Cntrl_Body`, visibility delays of 0.6 seconds on and 1.0 seconds off, and 3.0-second animation alpha-in/out settings.

The choreography reference is `Baloo_Special_Realm`; its G2G end event is `BalooSpecial_End`, with an authored end offset of 3.0 seconds. Deactivation specifies `FourCCOnDeactivate=pwre` and `FourCCOnDeactivateTimer=4.0`.

These are observed configuration values. Their field names do not independently establish when the PC runtime starts each timer or whether it executes the end route.

The toolset starts `ITEM_BALOO`/`POWERUP_BALOO`, uses `ITEM_BALOO_COCONUT` for AutoEquip, and gives the powerup `CONTEXT_POWERUP_ATTACK`. It retains placeholder UI fields `IconName=ITEM_DONALDDUCK` and `UIText=UI_PIXARBALL`.

## Status-effect files

| Registry | Records | Observed content |
|---|---:|---|
| baseskineffects | 4 | Base material replacement pairs |
| bloateffects | 2 | Anakin/Thor bloat and jiggle settings; not an Alice cloth fix |
| cloneeffects | 29 | Clone/afterimage generation and scaling |
| hitcchoeffects | 12 | Connected choreography attachments and ending rules |
| hiteffects | 57 | Hit/status attachments, durations and priority |
| prestomsgeffects | 10 | State-triggered effect messages |
| skineffects | 218 | Shader/material effect rules |
| splasheffects | 43 | Emission, splat and related effect settings |

No Alice/Baloo-named record appeared in the text search of those eight decoded registries. Shared effects may still be used by them.

## Choreography and presentation cautions

The inventory contains 345 empty AP files and one empty DNAX. An empty AP has no sequence payload to decode. Other choreography companions still need format-specific interpretation.

Presentation changes affect roster/grid/menu data, not native animation execution. LFX and non-LFX roster variants target the same destination conditionally. Whole-roster replacement can undo other independently restored entries.

## Install order matters

Breeze extracts selected original archives, copies/replaces loose files, applies setting-dependent variants and deletes many original archives. Later rules can target paths written earlier. This differs from merely dropping a few resources into a loader overlay.

The audit inspected that plan; it did not run the installer or prove every supplied character works. Keep this snapshot and future corrections separate from a release claim by Breeze's authors.
