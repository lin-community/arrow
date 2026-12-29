# arrow

纯 Lin 实现的 Apache Arrow 列式内存格式、IPC 流/文件二进制编解码器与向量化计算内核，面向 **Lin >= 0.22.0-rc.1**。

零 FFI、零 `unsafe`、零外部依赖，完整支持原生平台（`aarch64-macos`、`x86_64-linux`、`windows`）与 `wasm32-wasi`。

## 核心特性

- **类型系统与 Schema（`arrow.schema`）**：完整支持 `DataType`（`Null`、`Boolean`、`Int8/16/32/64`、`UInt8/16/32/64`、`Float32/64`、`Utf8`、`Binary`、`Date32`、`Timestamp(TimeUnit, ?String)`、`List`、`Struct`）、带元数据与可空标记的 `Field`、以及支持字段查找、投影与嵌套深度校验的 `Schema`。
- **列式缓冲区与空值位图（`arrow.buffer`）**：64 字节对齐填充的不可变 `Buffer`（O(1) 零拷贝切片与小端类型读取）、`BufferBuilder`、LSB-first `NullBitmap`（64 位字级 popcount、O(1) `NullCount()` 及任意位偏移零拷贝切片）。
- **强类型与嵌套列数组（`arrow.array`）**：位压缩 `BoolArray`、定长数值与时间数组、严格 RFC 3629 校验的 `Utf8Array`、`BinaryArray`、嵌套 `ListArray` 与 `StructArray`、统一 `ArrowArray` 枚举、全套 Builder 及 `ConcatArrays`。
- **二维批次 `RecordBatch`（`arrow.batch`）**：强校验 Schema 与非空约束，支持零拷贝 `Slice`、`Project` / `ProjectByNames`、`Empty` 与 `Concat`。
- **Arrow IPC 流与文件编解码（`arrow.ipc`）**：8 字节对齐二进制帧格式（`0xFFFFFFFF` 续帧标记、EOS 结束符、`"ARROW1"` 文件头尾魔数及块索引表），对截断、损坏、非对齐、非法 UTF-8 与超限输入严格 Fail-Closed。
- **向量化计算内核（`arrow.compute`）**：`Filter` / `FilterBatch`、`Take` / `TakeBatch`、`Compare`（`Eq`/`Neq`/`Lt`/`Gt`/`Le`/`Ge`）与标量比较、Kleene 三值逻辑 `And`/`Or`/`Not`、空值感知聚合（`CountValid`、`CountNull`、带溢出检测的 `SumInt64`/`SumUInt64`、`SumFloat64`、`MinInt64`/`MaxInt64`、`MinFloat64`/`MaxFloat64`、`Mean`、`MinUtf8`/`MaxUtf8`）以及稳定 O(n log n) `SortIndices` / `SortArray` / `SortBatch`。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
