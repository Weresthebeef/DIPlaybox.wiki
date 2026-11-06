# Evidence and research method

Use these labels consistently:

| Label | Minimum evidence |
|---|---|
| Observed | Signature, field, value or reference read from an identified specimen |
| Decoded | A bounded parser interprets a specified structure with relevant validation |
| Inferred | A plausible role suggested by names, placement or related data; not yet established |
| Runtime-verified | A controlled game/viewer test links the data to actual behavior |
| Unsupported | The tool reports what is missing instead of silently substituting a guess |

## Record the specimen

Include platform/edition, update/build when known, logical member name, archive/mapping provenance, byte size and SHA-256. Record whether the PC baseline already contains loose patches or mods.

Protect originals. Decode copies, do not execute unknown Lua, and retain raw bytes for fields whose type/endian interpretation is uncertain. Preserve numeric table keys and ordering when those affect native readers.

## Separate the stages

Archive extraction, payload parsing, semantic interpretation, pose evaluation, export and reimport are separate checkpoints. A valid checksum is not a complete animation decoder; a visual correction is not automatically a format fix; a decompiled text file is not a round-trip guarantee.

## Verification examples

- Known byte-order/layout fixtures and malformed/truncated inputs.
- Real files from more than one platform/build where available.
- Cross-reference closure: a named asset and its actual resolved source.
- Equivalent clip/time comparisons and controlled runtime captures.
- Exact before/after change scope with a reversible installation/rollback record.

Never label unsupported curve variants or unresolved archive lookups as proven game bugs without separate evidence.
