# git

Pure-Lin Git repository engine with zero external package dependencies.

## Features

- **SHA-1 object model & loose objects**: FIPS 180-4 SHA-1 (`Sha1`, `HashObjectBytes`), loose object reading/writing (`.git/objects/xx/yy...`), `blob`/`tree`/`commit`/`tag` encoding and parsing with canonical tree sort order.
- **Self-contained RFC 1950/1951 zlib codec**: exact-prefix `ZlibDecompressPrefix` (stored, fixed Huffman, and dynamic Huffman blocks, Adler-32 verification, incremental anti-bomb `maxOutput` cap) and `ZlibCompress`.
- **Packfile v2 & `.idx` v2**: fanout-guided binary search (`PackIndex.FindOffset`), CRC32/SHA-1 verification, `OFS_DELTA` and `REF_DELTA` chain reconstruction with bounded `maxDeltaDepth`, plus `EncodePackV2`.
- **Index v2/v3**: `DIRC` v2/v3 parser with trailing SHA-1 verification and v3 extended flags support.
- **Refs, `rev-parse`, and tree diff**: symbolic `HEAD`, loose refs, `packed-refs`, `HEAD~N`/`HEAD^`/branch/tag/short-SHA resolution, and deterministic `DiffCommits` / `DiffTreeMaps`.
- **Smart HTTP `pkt-line` protocol**: `EncodePktLine`/`DecodePktLines`, `ParseUploadPackRefs`, and `BuildUploadPackRequest` (`want`/`have`/`done`).
- **Path & ref security**: rejects `..`, absolute paths, NUL/control bytes, backslashes, drive colons, `.git` / `GIT~1` segments (case-insensitive), `@{`, and `.lock` ref suffixes.

## Verification

- Verified bidirectionally against real `git` CLI (`git init`/`commit`/`gc --aggressive` packfiles with `OFS_DELTA`, `.idx` v2, `.git/index`, and `git fsck --full --strict` on pure-Lin written repositories).
- Zero `std.ffi` / `@Extern` / `@Link`; compiles cleanly on native, `x86_64-linux`, and `wasm32-wasi` (`js-none` is unsupported due to `std.fs` repository I/O).

## License

Apache-2.0
