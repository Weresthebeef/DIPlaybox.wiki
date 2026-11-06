# Materials and textures

## MTB responsibilities

Reviewed MTB resources include material bundles and texture-reference/TEXB descriptors. Their meaning depends on the contained sections. Shader IDs, sampler references and material-to-primitive assignment connect model parts to textures.

Do not assign an arbitrary nearby image as the default merely because it looks plausible. Follow the data's material reference and reviewed sampler layout. Unknown shader layouts should remain unresolved rather than silently choosing a colour slot.

## TBODY, TSTREAM and platform differences

A reviewed PC TBODY sample begins `44 44 53 20` (`DDS `). That confirms that sample's body layout, not a universal rule that every texture is a renamed DDS. Wii U GX2/Gfx2 texture paths can require platform-specific parsing, address layout/deswizzling and format conversion.

Streaming resources may supply additional texture levels/data. A preview that uses only a small resident body can look blurry even when higher-resolution data exists elsewhere. Resolution selection and external-archive lookup should be reported in diagnostics.

## UI textures are a reference chain

```text
progression / presentation image name
  → UI descriptor or material resource
  → texture identifier
  → texture archive/member
  → body / stream payload
  → decoded preview
```

Missing icons, selection portraits, loadout pictures and skill preview images are separate references. Repairing one does not establish that the others are present.

Supported DDS previews still depend on their compression/pixel format. A short descriptor or metadata file should not be advertised as a decoded image merely because its filename ends `.dds` or `.tbody`.
