# Animation aliases, blending and graphs

## BENT: selecting the referenced motion

In inspected character BENT resources, an alias identifies an action and references a motion/blend asset. The referenced OCT/BANM supplies the relevant payload or further dependencies. BENT should not be documented as containing all movement keyframes or the physics implementation.

An alias viewer can list alias name, filename and reviewed metadata, then offer dependency navigation. Missing targets should be reported separately from unsupported target formats.

## BANM: blending dependencies

Blend definitions may reference several clips and parameters. Reading the definition does not establish every blend mode, reference pose, per-bone mask, clock or parent-time rule.

## Animation graphs

Projects, graph definitions, overrides and the SX program work together. A DNAX can select shared Biped routing with a character override. An animation browser must distinguish the character's own motion from shared class motions.

Suggested inspection flow:

```text
DNAX AnimTree selection
  → project / graph / overrides / SX references
  → requested animation alias
  → BENT referenced asset
  → BANM dependencies or OCT clip
  → evaluated local transforms
  → reference/blend/controller layers
  → hierarchy and skin deformation
```

## Verification

Compare the same clip/time/actor state against the game or a trustworthy reference. Check root motion, limb motion, hands, secondary controls and end transitions separately. A passing run animation is evidence for shared decoding paths, not certification of every animation or rig family.

Unity/Blender export comes after this decoding/evaluation stage. Editing and writing back require their own format constraints and round-trip checks.
