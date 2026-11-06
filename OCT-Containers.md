# OCT containers

OCT is used for several native asset types. Reviewed character packages contain OCT scene/model resources, while motion directories contain OCT animation resources. Some choreography packages also contain OCT render/effect data.

## Inspect the contents

Start with platform, signature/header, resource sections and references. Do not select a mesh parser solely from the extension. Our research uses Tupperware-style/BinaryTup structures for reviewed specimens, but not every header field or payload variant is established.

A useful OCT tree inspector should expose known sections, counts, references and unknown records with offsets. It should distinguish structural/string inspection from decoded geometry or animation channels.

## Model interpretation

Associated material, vertex/index buffers, shader layout metadata, rig nodes, weights and transforms may be required. Parent transforms and bind-space conventions matter: readable vertex positions alone do not make a correct skinned model.

## Animation interpretation

Native motion resources require clip/channel parsing, bone association, curve decoding, time evaluation and the engine's reference/blend conventions. Runtime pose comparison is needed before calling an animation game-equivalent.

The native viewer research has working examples, but remaining curve variants and character-specific behavior must stay visible as limitations. Playback of a captured pose sequence is not proof of an offline file decoder.

Related: [[Meshes and Skinning|Meshes-and-Skinning]], [[Animation Aliases and Graphs|Animation-Aliases-and-Graphs]].
