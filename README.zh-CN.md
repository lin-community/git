# git

[English](README.md) | 简体中文

零外部依赖的纯 Lin Git 核心引擎。

## 环境要求

- Lin `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/git" = "0.1.5"
```

## 核心能力

- **SHA-1 对象模型与松散对象**：FIPS 180-4 SHA-1（`Sha1`、`HashObjectBytes`），读写 `.git/objects/xx/yy...`，完整支持 `blob`/`tree`/`commit`/`tag` 编解码与规范树排序。
- **内置 RFC 1950/1951 zlib 编解码器**：`ZlibDecompressPrefix`（支持 stored、fixed/dynamic Huffman 块、Adler-32 校验、渐进式防炸弹上限 `maxOutput` 与精确已消费字节数返回）及 `ZlibCompress`。
- **Packfile v2 与 `.idx` v2**：256 桶 fanout 二分查找、CRC32/SHA-1 校验、支持有界深度的 `OFS_DELTA` 与 `REF_DELTA` 链式还原及 `EncodePackV2`。
- **Index v2/v3 读取与 DIRC v2 写入**：`ParseIndex` 支持 `DIRC` v2/v3 解析、末尾 SHA-1 校验与 v3 扩展标志；`EncodeIndex` 生成规范 `DIRC` v2 索引文件。
- **引用、`rev-parse` 与树差异对比**：符号 `HEAD`、松散引用、`packed-refs`、`HEAD~N`/`HEAD^`/分支/标签/短 SHA 解析及确定性 `DiffCommits` / `DiffTreeMaps`。
- **安全工作区检出（`src/checkout.lin`）**：`Checkout`、`CheckoutTree` 与 `CheckoutTreeWithOptions`（`CheckoutOptions`：`updateIndex`、`rejectSymlinks`、`rejectGitlinks`）带路径穿越与符号链接防护，返回 `CheckoutResult`（`filesWritten`、`dirsCreated`、`indexEntries`）。
- **三方合并（`src/merge.lin`）**：行级 `MergeBlobs` 生成标准 `<<<<<<<` / `>>>>>>>` 冲突标记（`MergeConflictLabels`、`MergeBlobResult`），以及扁平树三方合并 `MergeTrees`（`MergedTreeEntry`、`MergeTreeResult`）。
- **Smart HTTP `pkt-line` 与协议状态机（`src/pktline.lin`、`src/transport.lin`）**：`EncodePktLine`/`DecodePktLines`、`DemuxSideBand64k`、`ParseUploadPackRefs`、`BuildUploadPackRequest`、`ParseUploadPackResponse`、`ParseReceivePackRefs`、`BuildReceivePackRequest`、`ParseReceivePackReport`，以及基于可插拔 `GitHttpTransport` trait 的 `SmartHttpClient`（`UploadPackState`/`ReceivePackState`：`DiscoverUploadPackRefs`、`FetchPack`、`DiscoverReceivePackRefs`、`PushPack`）。
- **路径与引用安全防卫**：严格拒绝 `..`、绝对路径、NUL/控制字节、反斜杠、冒号、`.git`/`GIT~1`（大小写不敏感）、`@{` 与 `.lock` 后缀。

## 性能基线（`0.1.1` → `0.1.2`）

在 `Lin 0.22.0-rc.1`（`aarch64-macos`）下执行 `lin bench --opt speed --samples 5 --time 200ms .` 实测：

| 基准测试 | `0.1.1` 中位数（吞吐量 / 分配） | `0.1.2` 中位数（吞吐量 / 分配） | 提速比 |
| :--- | ---: | ---: | ---: |
| `BenchSha1ObjectHash4KB` | `33.1 us`（`118.1 MB/s`，`0 B / 0`） | **`17.9 us`**（**`218.4 MB/s`**，`0 B / 0`） | **1.85×** |
| `BenchLooseObjectRoundTrip` | `22.0 us`（`44.4 MB/s`，`6.4 KB / 9`） | **`12.1 us`**（**`80.8 MB/s`**，`5.0 KB / 8`） | **1.82×** |
| `BenchPktLineEncodeDecode` | `1.1 us`（`54.4 MB/s`，`447 B / 8`） | **`748.7 ns`**（**`76.4 MB/s`**，`289 B / 6`） | **1.47×** |
| `BenchPackDeltaDecode` | `387.5 ns`（`2.47 GB/s`，`1.3 KB / 2`） | **`358.3 ns`**（**`2.67 GB/s`**，`1.3 KB / 2`） | **1.08×** |
| `BenchPackIdxBinarySearch` | `6.6 us`（`0 B / 0`） | **`6.2 us`**（`0 B / 0`） | **1.06×** |

*说明*：`0.1.2` 引入 5 轮展开无分支 SHA-1 块压缩（外提 `mem.Uninit` 消息表 + 对齐 `*U32`/`SwapBytes32` 读取）、4 路展开 `Adler32` 与单存储块 `ZlibDecompressPrefix` 快路径、零 `String` 分配松散对象头解析、单次分配 `EncodePktString` + `.rodata` 十六进制查找表 `DecodePktLines`，以及内联 `PackIndex.FindOffset` / `ApplyDelta`。

## 验证与兼容性

- 已通过本机真实 `git` CLI 双向互操作对拍（解析真实 `git gc --aggressive` 生成的 `OFS_DELTA` Packfile v2、`.idx` v2、`.git/index`；本库写入的仓库与 Packfile 通过 `git fsck --full --strict` 与 `git cat-file -p`）。
- 零 `std.ffi` / `@Extern` / `@Link`，兼容 native、`x86_64-linux` 与 `wasm32-wasi`（因仓库 I/O 依赖 `std.fs`，不支持 `js-none`）。

## 许可证

Apache-2.0
