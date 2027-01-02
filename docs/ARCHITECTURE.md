# arrow Architecture

`lin-community/arrow` (`v0.2.3`, `Lin >= 0.22.0`, Apache-2.0, `[pure]`) is a zero-dependency, zero-`unsafe`, zero-FFI pure-Lin implementation of the Apache Arrow columnar memory format, IPC stream/file wire codec, and vectorized compute kernels targeting both native platforms and `wasm32-wasi`.

## 1. DAG Layering & Dependencies

External dependencies: **none** (0 external crates, 0 FFI, 0 `unsafe`).

Internal acyclic subpackage DAG (`src/`):
1. **`arrow.schema` (`src/schema/`)**: `error.lin` (`ArrowError`), `schema.lin` (`DataType`, `TimeUnit`, `Field`, `Schema`, metadata, projection, schema depth bounds).
2. **`arrow.buffer` (`src/buffer/`)**: `buffer.lin` (64-byte-padded immutable `Buffer` with O(1) zero-copy slicing and little-endian typed accessors, `BufferBuilder` + `FinishInto`), `bitmap.lin` (LSB-first `NullBitmap` with 64-bit word popcount, O(1) `NullCount()`, zero-copy bit-offset slicing).
3. **`arrow.array` (`src/array/`)**: `array.lin` (`ArrowArray` tagged union), `int_arrays.lin`, `uint_arrays.lin`, `float_temporal_arrays.lin`, `varlen_arrays.lin` (strict RFC 3629 `Utf8Array` via `core.simd.U8x16` `IsValidUtf8`, `BinaryArray`), `nested_arrays.lin` (`ListArray`, `StructArray`), `builders.lin`, `builders_extra.lin`, `concat.lin` (`ConcatArrays`).
4. **`arrow.batch` (`src/batch/`)**: `batch.lin` (`RecordBatch` enforcing schema/column length & nullability invariants, zero-copy `Slice`, `Project`, `ProjectByNames`, `Empty`, `Concat`).
5. **`arrow.ipc` (`src/ipc/`)**: `ipc.lin`, `ipc_buffers.lin`, `ipc_codec.lin` (8-byte aligned IPC Stream & File framing with `0xFFFFFFFF` continuation, EOS marker, `"ARROW1"` header/footer magic, indexed RecordBatch block table, and zero-alloc `EncodeStreamInto` / `EncodeFileInto` / `EncodeRecordBatchInto`).
6. **`arrow.compute` (`src/compute/`)**: `compute.lin`, `compare.lin`, `fast_cmp.lin`, `fast_cmp_i64.lin`, `fast_bool.lin`, `agg_sum.lin`, `agg_minmax.lin`, `fast_agg.lin`, `fast_agg_minmax.lin`, `sort.lin`, `fast_sort.lin` (64-bit word `Filter`/`FilterBatch`/`FilterIndicesInto`, `Take`/`TakeBatch`, Kleene boolean `And`/`Or`/`Not`, `core.simd.F64x2` null-aware aggregations, monomorphized stable O(n log n) `SortIndices`/`SortIndicesInto`/`SortBatch`).
7. **Root Facade (`src/arrow.lin`)**: Re-exports public symbols across all 6 subpackages.

## 2. Core Contracts & Invariants

- **64-Byte Buffer Padding & Zero-Copy Views**: `Buffer` pads backing storage to 64-byte alignment; slicing a `Buffer`, `NullBitmap`, `ArrowArray`, or `RecordBatch` adjusts `(offset, len)` in O(1) without copying data bytes.
- **Strict Nullability & Type Safety**: `RecordBatch.New` verifies column count, row length equality, `DataType` match, and non-nullability constraints (`Field.nullable == false` rejects arrays with `NullCount() > 0`).
- **Kleene Three-Valued Logic**: Boolean kernels (`And`, `Or`, `Not`) implement 64-bit bit-parallel Kleene semantics (`false AND null == false`, `true OR null == true`).
- **Overflow-Checked Integer Aggregations**: `SumInt64` and `SumUInt64` detect signed/unsigned overflow instead of silently wrapping.

## 3. Failure Degradation & Security Boundaries

- **Fail-Closed IPC Parsing (`IpcOptions`)**: `ipc_security_test.lin` and `property_boundary_test.lin` verify rejection of truncated headers/footers, bad `"ARROW1"` magic, misaligned buffer offsets, overlapping/out-of-bounds buffer slices, invalid UTF-8 in `Utf8Array`, and resource-limit exhaustion (`IpcOptions` max batches/rows/bytes/nesting depth).
- **Zero `unsafe` & Portable WASI**: Every SIMD path uses safe `core.simd` (`U8x16`, `F64x2`), eliminating memory-safety UB across native and `wasm32-wasi`.

## 4. Explicit Non-Goals

- **Arrow C Data Interface / FFI Import-Export**: `arrow` stays 100% `[pure]` with zero FFI; C Data Interface (`ArrowArray`/`ArrowSchema` C structs) belongs in an isolated FFI bridge crate.
- **Arrow Flight RPC & Parquet Storage**: Flight gRPC transport and Parquet encoding live in separate ecosystem crates (`grpc`, `dataframe`).
- **Compressed IPC Body Buffers**: Optional LZ4/Zstd IPC body compression is currently deferred to keep `arrow` zero-dependency.
