# Archives and extraction

Disney Infinity files ending `.zip` are not necessarily ordinary ZIP archives. Reviewed proprietary containers use a `PK FF FF` signature after the appropriate transform and contain indexed member data. Archive-level and member-level processing must both match the format variant.

## Current Playbox scope

The public prototype reads ordinary ZIPs and supported standard-key DI encrypted archives. DI methods 0 (stored) and 8 (deflate) are supported in that implementation. DI resources remain read-only; create/add/delete operations apply to ordinary ZIPs.

The local Lua update tests included reads from a Breeze data.zip and a PC core.zip. This is specimen coverage, not certification of every edition, platform, alternate key or compression scheme.

Research in AssetWiiUdio includes additional platform/key handling that has not all been ported to Playbox. In particular, do not describe Playbox as supporting every PSX-key or DCT variant merely because another tool does.

## Extraction evidence

Validate container signature and index bounds, then member headers, decompression, declared size and checksum where available. A tool producing one `.dat` output does not establish successful member extraction.

Hashed console filenames need verified name mappings. `psx_` is an internal content naming pattern; it does not by itself mean an asset came from PlayStation 4. A guessed filename should not override signature evidence.

Outer console-content decryption and inner DI archive decryption are separate layers. Diagnose which layer failed before changing offsets or adding a guessed header.
