# arrow

Pure-Lin Apache Arrow columnar memory format, IPC stream/file wire codec, and vectorized compute core for **Lin >= 0.22.0-rc.1**.

Zero FFI, zero `unsafe`, zero external dependencies — compiles cleanly across native targets (`aarch64-macos`, `x86_64-linux`, `windows`) and `wasm32-wasi`.

## Features

- **Type System & Schema (`arrow.schema`)**: `DataType` (`Null`, `Boolean`, `Int8/16/32/64`, `UInt8/16/32/64`, `Float32/64`, `Utf8`, `Binary`, `Date32`, `Timestamp(TimeUnit, ?String)`, `List`, `Struct`), `Field` with metadata & nullability, `Schema` lookup, projection, and depth validation.
- **Columnar Buffers & Validity Bitmaps (`arrow.buffer`)**: 64-byte-padded immutable `Buffer` with O(1) zero-copy slicing and little-endian typed readers, `BufferBuilder`, LSB-first `NullBitmap` with 64-bit word popcount, O(1) `NullCount()`, and zero-copy bit-offset slicing.
- **Typed & Nested Column Arrays (`arrow.array`)**: Bit-packed `BoolArray`, fixed-width numeric & temporal arrays, `Utf8Array` (strict RFC 3629 UTF-8 validation), `BinaryArray`, nested `ListArray` and `StructArray`, unified `ArrowArray` enum, typed builders, and `ConcatArrays`.
- **Tabular `RecordBatch` (`arrow.batch`)**: Schema & nullability validation, zero-copy `Slice`, `Project` / `ProjectByNames`, `Empty`, and `Concat`.
- **Arrow IPC Stream & File Codec (`arrow.ipc`)**: 8-byte aligned binary framing (`0xFFFFFFFF` continuation, EOS marker, `"ARROW1"` header/footer magic, indexed RecordBatch block table) with strict fail-closed validation against truncation, corruption, misalignment, invalid UTF-8, and configurable resource limits (`IpcOptions`).
- **Vectorized Compute Kernels (`arrow.compute`)**: `Filter` / `FilterBatch`, `Take` / `TakeBatch`, `Compare` (`Eq`/`Neq`/`Lt`/`Gt`/`Le`/`Ge`) + scalar comparisons, Kleene boolean `And`/`Or`/`Not`, null-aware aggregations (`CountValid`, `CountNull`, overflow-checked `SumInt64`/`SumUInt64`, `SumFloat64`, `MinInt64`/`MaxInt64`, `MinFloat64`/`MaxFloat64`, `Mean`, `MinUtf8`/`MaxUtf8`), and stable O(n log n) `SortIndices` / `SortArray` / `SortBatch`.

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
