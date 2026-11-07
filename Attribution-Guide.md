# Attribution guide and open questions

For every incorporated source, record:

1. Original author/updater, maintainer and uploader where those roles differ.
2. URL, commit/version, filename and a hash for supplied archives without a stable revision.
3. Specific contribution: reader, algorithm, metadata, asset, test reference or research observation.
4. Relationship: adapted code/data, reference, external tool or supplied input.
5. Local destination and modifications.
6. Applicable original copyright/license notices and unresolved questions.

Do not present a port/renamed file as wholly original. Do not imply an upstream author wrote our new UI or later findings merely because we consulted their work.

## Suggested source-header record

```text
Adapted from: <project and original author/update credits>
Source: <URL>, <commit/version>, <original file>
Used for: <specific component or data>
Local changes: <description>
Notices: <original license/copyright file>
Open questions: <unresolved attribution>
```

For reference-only work, say **Research reference** and explain the observation used. Do not use “independent implementation” or “clean room” as an unsupported substitute for tracing provenance.

## Gaps found in this review

| Record | What still needs to be found |
|---|---|
| Supplied `DI3Archives.cs` | Original author, distribution URL/revision and file-level terms. Current README records the dependency but not enough origin detail. |
| Legacy Blender 2.49 importer | Reliable author/license record. Its inspected entry point has no author header; older BeyondCarl/Eidan Yoson associations do not prove package authorship. |
| Creator shader-layout metadata and legacy tuple tools | Exact source-file notices and revision records for carried-forward data/logic. |
| Breeze-derived trial files | Per-file source, changes and notices, including work Breeze credits to others. |
| Mappings, PS3 tree and Knowledge Explorer | Original creators, revisions and generation provenance. |
| Community files/leads | Preferred public credit names/links, and the difference between supplying a file and creating it. |

These gaps remain visible to avoid implying sole authorship while the record is incomplete. This is not a completed license/permission audit.

## Corrections and distribution

For missing/wrong credit, supply a file/source, author, version and the relationship to correct. Do not publish private transcripts or contact details merely to establish attribution; a permitted public credit name and artifact record are enough to start.

Keep a package-level `THIRD_PARTY_NOTICES.md` and applicable upstream notices when distributing a tool. A wiki acknowledgement does not replace file-level attribution. Game assets, external tools, research text and our implementation can have different origins.

See [[Research Source Ledger|Research-Source-Ledger]] and [[Credits and References|Credits-and-References]].
