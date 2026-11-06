# Meshes, buffers and skinning

VBUF and IBUF files store vertex and index data. The associated scene/layout metadata tells the reader how to interpret stride, attributes, formats, indices and primitive ranges. Platform byte order and shader vertex declarations must be considered.

## A correct mesh preview needs more than positions

- Primitive/index topology and offsets.
- Vertex attribute layout and normalized/packed formats.
- Original normals and tangents where decoded.
- Local/parent transforms and scene placement.
- Rig hierarchy, bind transforms, bone indices and skin weights.
- Material assignment, UV sets and texture references.

Replacing normals with a convenient guess can hide a layout error. A skeleton overlay is useful evidence, but does not prove skin deformation is correct.

## When a character deforms

Check whether the original bind pose is already wrong, whether the animation was made for the same rig, and whether local/world transforms, bind matrices and bone remaps are being interpreted consistently. An application-side pose correction is not automatically a decoder correction.

Comparing PC and Wii U meshes can establish equal geometry/weights for a specimen without proving that the two runtimes evaluate every animation or secondary system identically.

Related: [[Materials and Textures|Materials-and-Textures]], [[OCT Containers|OCT-Containers]].
