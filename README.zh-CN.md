# git

零外部依赖的纯 Lin Git 核心引擎。

## 核心能力

- **SHA-1 对象模型与松散对象**：FIPS 180-4 SHA-1（`Sha1`、`HashObjectBytes`），读写 `.git/objects/xx/yy...`，完整支持 `blob`/`tree`/`commit`/`tag` 编解码与规范树排序。
- **内置 RFC 1950/1951 zlib 编解码器**：`ZlibDecompressPrefix`（支持 stored、fixed/dynamic Huffman 块、Adler-32 校验、渐进式防炸弹上限 `maxOutput` 与精确已消费字节数返回）及 `ZlibCompress`。
- **Packfile v2 与 `.idx` v2**：256 桶 fanout 二分查找、CRC32/SHA-1 校验、支持有界深度的 `OFS_DELTA` 与 `REF_DELTA` 链式还原及 `EncodePackV2`。
- **Index v2/v3**：`DIRC` v2/v3 解析、末尾 SHA-1 校验与 v3 扩展标志支持。
- **引用、`rev-parse` 与树差异对比**：符号 `HEAD`、松散引用、`packed-refs`、`HEAD~N`/`HEAD^`/分支/标签/短 SHA 解析及确定性 `DiffCommits` / `DiffTreeMaps`。
- **Smart HTTP `pkt-line` 协议**：`EncodePktLine`/`DecodePktLines`、`ParseUploadPackRefs` 与 `BuildUploadPackRequest`（`want`/`have`/`done`）。
- **路径与引用安全防卫**：严格拒绝 `..`、绝对路径、NUL/控制字节、反斜杠、冒号、`.git`/`GIT~1`（大小写不敏感）、`@{` 与 `.lock` 后缀。

## 验证与兼容性

- 已通过本机真实 `git` CLI 双向互操作对拍（解析真实 `git gc --aggressive` 生成的 `OFS_DELTA` Packfile v2、`.idx` v2、`.git/index`；本库写入的仓库与 Packfile 通过 `git fsck --full --strict` 与 `git cat-file -p`）。
- 零 `std.ffi` / `@Extern` / `@Link`，兼容 native、`x86_64-linux` 与 `wasm32-wasi`（因仓库 I/O 依赖 `std.fs`，不支持 `js-none`）。

## 许可证

Apache-2.0
