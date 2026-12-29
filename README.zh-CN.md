# arrow

纯 Lin 实现的 Apache Arrow 列式内存格式、IPC 流/文件二进制编解码器与向量化计算内核，面向 **Lin >= 0.22.0-rc.1**。

零 FFI、零 `unsafe`、零外部依赖，完整支持原生平台（`aarch64-macos`、`x86_64-linux`、`windows`）与 `wasm32-wasi`。

## 核心特性

- **类型系统与 Schema（`arrow.schema`）**：完整支持 `DataType`（`Null`、`Boolean`、`Int8/16/32/64`、`UInt8/16/32/64`、`Float32/64`、`Utf8`、`Binary`、`Date32`、`Timestamp(TimeUnit, ?String)`、`List`、`Struct`）、带元数据与可空标记的 `Field`、以及支持字段查找、投影与嵌套深度校验的 `Schema`。
- **列式缓冲区与空值位图（`arrow.buffer`）**：64 字节对齐填充的不可变 `Buffer`（O(1) 零拷贝切片与小端类型读取）、`BufferBuilder`、LSB-first `NullBitmap`（64 位字级 popcount、O(1) `NullCount()` 及任意位偏移零拷贝切片）。
- **强类型与嵌套列数组（`arrow.array`）**：位压缩 `BoolArray`、定长数值与时间数组、严格 RFC 3629 校验的 `Utf8Array`、`BinaryArray`、嵌套 `ListArray` 与 `StructArray`、统一 `ArrowArray` 枚举、全套 Builder 及 `ConcatArrays`。
- **二维批次 `RecordBatch`（`arrow.batch`）**：强校验 Schema 与非空约束，支持零拷贝 `Slice`、`Project` / `ProjectByNames`、`Empty` 与 `Concat`。
- **Arrow IPC 流与文件编解码（`arrow.ipc`）**：8 字节对齐二进制帧格式（`0xFFFFFFFF` 续帧标记、EOS 结束符、`"ARROW1"` 文件头尾魔数及块索引表），对截断、损坏、非对齐、非法 UTF-8 与超限输入严格 Fail-Closed。
- **向量化计算内核（`arrow.compute`）**：64 位字级 `Filter` / `FilterBatch` / `FilterIndicesInto`、直读缓冲区 `Take` / `TakeBatch`、字节打包 `Compare`（`Eq`/`Neq`/`Lt`/`Gt`/`Le`/`Ge`）与标量比较、64 位位并行 Kleene 三值逻辑 `And`/`Or`/`Not`、基于 `core.simd.F64x2` 与位图跳过的空值感知聚合（`CountValid`、`CountNull`、带溢出检测的 `SumInt64`/`SumUInt64`、`SumFloat64`、`MinInt64`/`MaxInt64`、`MinFloat64`/`MaxFloat64`、`Mean`、`MinUtf8`/`MaxUtf8`）以及单态化稳定 O(n log n) `SortIndices` / `SortIndicesInto` / `SortArray` / `SortBatch`。
- **零分配 `*Into` 接口与安全 SIMD**：新增 `EncodeStreamInto`、`EncodeFileInto`、`EncodeRecordBatchInto`、`FilterIndicesInto`、`SortIndicesInto`、`BufferBuilder.FinishInto`，以及基于 `core.simd.U8x16` 的 64 字节 SIMD UTF-8 校验（`IsValidUtf8`）与 `BytesEqualSimd`，全程 **0 `unsafe`、0 FFI**。

## 性能基准（Apple M6，`Lin 0.22.0-rc.1 --opt speed`）

于 Apple M6（`aarch64-macos`，`Lin 0.22.0-rc.1 --opt speed`，100% 纯安全 Lin、零 `unsafe`）同机前后对比实测：

| 测试项 | `v0.1.0`（优化前） | `v0.2.0`（优化后） | 加速比 |
| --- | ---: | ---: | ---: |
| `Kleene Or`（20 万行） | `12.16 ms` | `0.235 ms` | **51.6×** |
| `Kleene And`（20 万行） | `12.24 ms` | `0.239 ms` | **51.3×** |
| `SortIndices Float64`（5 万行） | `350.37 ms` | `8.75 ms` | **40.1×** |
| `SortIndices Int64`（5 万行） | `300.14 ms` | `8.33 ms` | **36.0×** |
| `SumFloat64`（20 万行，10% 空值） | `14.80 ms` | `0.940 ms` | **15.7×** |
| `IPC EncodeFile`（10 万行 × 3 列） | `8.40 ms` | `0.629 ms` | **13.4×** |
| `SumFloat64`（20 万行，无空值） | `11.44 ms` | `0.989 ms` | **11.6×** |
| `Filter Float64`（20 万行，~50% 选择率） | `25.26 ms` | `2.252 ms` | **11.2×** |
| `IPC DecodeFile`（10 万行 × 3 列） | `9.64 ms` | `1.044 ms` | **9.2×** |
| `Take Float64`（20 万行随机 Gather） | `45.95 ms` | `5.359 ms` | **8.6×** |
| `CompareFloat64Scalar`（20 万行） | `15.88 ms` | `2.158 ms` | **7.4×** |
| `SumInt64`（20 万行，无空值） | `13.20 ms` | `2.203 ms` | **6.0×** |
| `MinFloat64`（20 万行，无空值） | `10.65 ms` | `1.911 ms` | **5.6×** |
| `IsValidUtf8`（256 KiB ASCII） | `0.142 ms` | `0.036 ms` | **3.9×**（~7.2 GB/s） |

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
