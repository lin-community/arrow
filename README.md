# arrow

Pure-Lin Apache Arrow columnar memory format, IPC stream/file wire codec, and vectorized compute core for **Lin >= 0.22.0-rc.1**.

Zero FFI, zero `unsafe`, zero external dependencies — compiles cleanly across native targets (`aarch64-macos`, `x86_64-linux`, `windows`) and `wasm32-wasi`.

## Features

- **Type System & Schema (`arrow.schema`)**: `DataType` (`Null`, `Boolean`, `Int8/16/32/64`, `UInt8/16/32/64`, `Float32/64`, `Utf8`, `Binary`, `Date32`, `Timestamp(TimeUnit, ?String)`, `List`, `Struct`), `Field` with metadata & nullability, `Schema` lookup, projection, and depth validation.
- **Columnar Buffers & Validity Bitmaps (`arrow.buffer`)**: 64-byte-padded immutable `Buffer` with O(1) zero-copy slicing and little-endian typed readers, `BufferBuilder`, LSB-first `NullBitmap` with 64-bit word popcount, O(1) `NullCount()`, and zero-copy bit-offset slicing.
- **Typed & Nested Column Arrays (`arrow.array`)**: Bit-packed `BoolArray`, fixed-width numeric & temporal arrays, `Utf8Array` (strict RFC 3629 UTF-8 validation), `BinaryArray`, nested `ListArray` and `StructArray`, unified `ArrowArray` enum, typed builders, and `ConcatArrays`.
- **Tabular `RecordBatch` (`arrow.batch`)**: Schema & nullability validation, zero-copy `Slice`, `Project` / `ProjectByNames`, `Empty`, and `Concat`.
- **Arrow IPC Stream & File Codec (`arrow.ipc`)**: 8-byte aligned binary framing (`0xFFFFFFFF` continuation, EOS marker, `"ARROW1"` header/footer magic, indexed RecordBatch block table) with strict fail-closed validation against truncation, corruption, misalignment, invalid UTF-8, and configurable resource limits (`IpcOptions`).
- **Vectorized Compute Kernels (`arrow.compute`)**: 64-bit word `Filter` / `FilterBatch` / `FilterIndicesInto`, direct-buffer `Take` / `TakeBatch`, byte-packed `Compare` (`Eq`/`Neq`/`Lt`/`Gt`/`Le`/`Ge`) + scalar comparisons, 64-bit bit-parallel Kleene boolean `And`/`Or`/`Not`, `core.simd.F64x2` & validity-bitmap-skipping null-aware aggregations (`CountValid`, `CountNull`, overflow-checked `SumInt64`/`SumUInt64`, `SumFloat64`, `MinInt64`/`MaxInt64`, `MinFloat64`/`MaxFloat64`, `Mean`, `MinUtf8`/`MaxUtf8`), and monomorphized stable O(n log n) `SortIndices` / `SortIndicesInto` / `SortArray` / `SortBatch`.
- **Zero-Allocation `*Into` APIs**: `EncodeStreamInto`, `EncodeFileInto`, `EncodeRecordBatchInto`, `FilterIndicesInto`, `SortIndicesInto`, and `BufferBuilder.FinishInto` — plus `core.simd.U8x16` 64-byte SIMD ASCII UTF-8 validation (`IsValidUtf8`) and `BytesEqualSimd`, all with **zero `unsafe`** and **zero FFI**.

## Performance Benchmarks (Apple M6, `Lin 0.22.0-rc.1 --opt speed`)

Measured back-to-back on Apple M6 (`aarch64-macos`, `Lin 0.22.0-rc.1 --opt speed`, 100% safe pure Lin, zero `unsafe`):

| Workload | `v0.1.0` (before) | `v0.2.0` (after) | Speedup |
| --- | ---: | ---: | ---: |
| `Kleene Or` (200k rows) | `12.16 ms` | `0.235 ms` | **51.6×** |
| `Kleene And` (200k rows) | `12.24 ms` | `0.239 ms` | **51.3×** |
| `SortIndices Float64` (50k rows) | `350.37 ms` | `8.75 ms` | **40.1×** |
| `SortIndices Int64` (50k rows) | `300.14 ms` | `8.33 ms` | **36.0×** |
| `SumFloat64` (200k rows, 10% nulls) | `14.80 ms` | `0.940 ms` | **15.7×** |
| `IPC EncodeFile` (100k × 3 cols) | `8.40 ms` | `0.629 ms` | **13.4×** |
| `SumFloat64` (200k rows, no nulls) | `11.44 ms` | `0.989 ms` | **11.6×** |
| `Filter Float64` (200k rows, ~50% sel) | `25.26 ms` | `2.252 ms` | **11.2×** |
| `IPC DecodeFile` (100k × 3 cols) | `9.64 ms` | `1.044 ms` | **9.2×** |
| `Take Float64` (200k random gather) | `45.95 ms` | `5.359 ms` | **8.6×** |
| `CompareFloat64Scalar` (200k rows) | `15.88 ms` | `2.158 ms` | **7.4×** |
| `SumInt64` (200k rows, no nulls) | `13.20 ms` | `2.203 ms` | **6.0×** |
| `MinFloat64` (200k rows, no nulls) | `10.65 ms` | `1.911 ms` | **5.6×** |
| `IsValidUtf8` (256 KiB ASCII) | `0.142 ms` | `0.036 ms` | **3.9×** (~7.2 GB/s) |

## Quick Start

```lin
import arrow {
	CompareFloat64Scalar
	DecodeFile
	EncodeFile
	Field
	FilterBatch
	Float64Builder
	Int64Builder
	Mean
	RecordBatch
	Schema
	SortBatchByName
	SortOptions
}

fun Example() -> ?F64 ! arrow.ArrowError {
	let schema = try Schema.New([
		Field.New("id", .Int64, false),
		Field.New("score", .Float64, true),
	])

	var ids = Int64Builder.New()
	ids.Append(1)
	ids.Append(2)
	ids.Append(3)

	var scores = Float64Builder.New()
	scores.Append(42.5)
	scores.AppendNull()
	scores.Append(87.5)

	let batch = try RecordBatch.New(schema, [.Int64(ids.Finish()), .Float64(scores.Finish())])
	let wire = try EncodeFile(schema, [batch].AsSlice())
	let loaded = try DecodeFile(wire.AsSlice())

	let sorted = try SortBatchByName(loaded.batches[0], "score", SortOptions.Descending())
	let scoreCol = match sorted.ColumnByName("score") {
		.Some(c) => c
		.None => return .Ok(.None)
	}
	let mask = match scoreCol.AsFloat64() {
		.Some(fa) => CompareFloat64Scalar(fa, .Ge, 50.0)
		.None => return .Ok(.None)
	}
	let top = try FilterBatch(sorted, mask)
	match top.ColumnByName("score") {
		.Some(c) => Mean(c)
		.None => .Ok(.None)
	}
}
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
