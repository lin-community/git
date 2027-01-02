# git

English | [简体中文](README.zh-CN.md)

Pure-Lin Git repository engine with zero external package dependencies.

## Requirements

- Lin `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/git" = "0.1.5"
```

## Features

- **SHA-1 object model & loose objects**: FIPS 180-4 SHA-1 (`Sha1`, `HashObjectBytes`), loose object reading/writing (`.git/objects/xx/yy...`), `blob`/`tree`/`commit`/`tag` encoding and parsing with canonical tree sort order.
- **Self-contained RFC 1950/1951 zlib codec**: exact-prefix `ZlibDecompressPrefix` (stored, fixed Huffman, and dynamic Huffman blocks, Adler-32 verification, incremental anti-bomb `maxOutput` cap) and `ZlibCompress`.
- **Packfile v2 & `.idx` v2**: fanout-guided binary search (`PackIndex.FindOffset`), CRC32/SHA-1 verification, `OFS_DELTA` and `REF_DELTA` chain reconstruction with bounded `maxDeltaDepth`, plus `EncodePackV2`.
- **Index v2/v3 reader & DIRC v2 writer**: `ParseIndex` supports `DIRC` v2/v3 with trailing SHA-1 verification and v3 extended flags; `EncodeIndex` writes deterministic `DIRC` v2 index files.
- **Refs, `rev-parse`, and tree diff**: symbolic `HEAD`, loose refs, `packed-refs`, `HEAD~N`/`HEAD^`/branch/tag/short-SHA resolution, and deterministic `DiffCommits` / `DiffTreeMaps`.
- **Safe working-tree checkout (`src/checkout.lin`)**: `Checkout`, `CheckoutTree`, and `CheckoutTreeWithOptions` (`CheckoutOptions`: `updateIndex`, `rejectSymlinks`, `rejectGitlinks`) materialize blobs safely with path-traversal and symlink guards, returning `CheckoutResult` (`filesWritten`, `dirsCreated`, `indexEntries`).
- **3-way merge (`src/merge.lin`)**: line-based `MergeBlobs` with standard `<<<<<<<` / `>>>>>>>` conflict markers (`MergeConflictLabels`, `MergeBlobResult`) and flat tree merging via `MergeTrees` (`MergedTreeEntry`, `MergeTreeResult`).
- **Smart HTTP `pkt-line` & state machines (`src/pktline.lin`, `src/transport.lin`)**: `EncodePktLine`/`DecodePktLines`, `DemuxSideBand64k`, `ParseUploadPackRefs`, `BuildUploadPackRequest`, `ParseUploadPackResponse`, `ParseReceivePackRefs`, `BuildReceivePackRequest`, `ParseReceivePackReport`, and `SmartHttpClient` (`UploadPackState` / `ReceivePackState`: `DiscoverUploadPackRefs`, `FetchPack`, `DiscoverReceivePackRefs`, `PushPack`) over the pluggable `GitHttpTransport` trait.
- **Path & ref security**: rejects `..`, absolute paths, NUL/control bytes, backslashes, drive colons, `.git` / `GIT~1` segments (case-insensitive), `@{`, and `.lock` ref suffixes.

## Performance Baselines (`0.1.1` → `0.1.2`)

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`):

| Benchmark | `0.1.1` Median (Throughput / Allocs) | `0.1.2` Median (Throughput / Allocs) | Speedup |
| :--- | ---: | ---: | ---: |
| `BenchSha1ObjectHash4KB` | `33.1 us` (`118.1 MB/s`, `0 B / 0`) | **`17.9 us`** (**`218.4 MB/s`**, `0 B / 0`) | **1.85×** |
| `BenchLooseObjectRoundTrip` | `22.0 us` (`44.4 MB/s`, `6.4 KB / 9`) | **`12.1 us`** (**`80.8 MB/s`**, `5.0 KB / 8`) | **1.82×** |
| `BenchPktLineEncodeDecode` | `1.1 us` (`54.4 MB/s`, `447 B / 8`) | **`748.7 ns`** (**`76.4 MB/s`**, `289 B / 6`) | **1.47×** |
| `BenchPackDeltaDecode` | `387.5 ns` (`2.47 GB/s`, `1.3 KB / 2`) | **`358.3 ns`** (**`2.67 GB/s`**, `1.3 KB / 2`) | **1.08×** |
| `BenchPackIdxBinarySearch` | `6.6 us` (`0 B / 0`) | **`6.2 us`** (`0 B / 0`) | **1.06×** |

*Notes*: `0.1.2` adds 5-round unrolled branch-free SHA-1 block compression with hoisted `mem.Uninit` schedule and aligned `*U32` + `SwapBytes32` word loads, 4× unrolled `Adler32` and single-stored-block `ZlibDecompressPrefix` fast path, zero-String loose-object header parsing, single-allocation `EncodePktString` + `.rodata` hex LUT in `DecodePktLines`, and inlined fanout-bucket `PackIndex.FindOffset` / `ApplyDelta`.

## Verification

- Verified bidirectionally against real `git` CLI (`git init`/`commit`/`gc --aggressive` packfiles with `OFS_DELTA`, `.idx` v2, `.git/index`, and `git fsck --full --strict` on pure-Lin written repositories).
- Zero `std.ffi` / `@Extern` / `@Link`; compiles cleanly on native, `x86_64-linux`, and `wasm32-wasi` (`js-none` is unsupported due to `std.fs` repository I/O).

## License

Apache-2.0
