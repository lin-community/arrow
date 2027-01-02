# arrow Roadmap

Tracks the planned evolution of `lin-community/arrow` (currently `v0.2.3`, `Lin >= 0.22.0`).

## Stage 1 — Current Baseline (`v0.2.x`, Completed)

- Zero-dependency, zero-`unsafe`, zero-FFI pure-Lin Arrow memory format (`schema`, `buffer`, `array`, `batch`, `ipc`, `compute`), targeting native platforms and `wasm32-wasi`.
- Vectorized 64-bit Kleene boolean ops (`51x` speedup), monomorphized O(n log n) sort (`36x–40x`), `core.simd.F64x2` null-aware aggregations, `core.simd.U8x16` UTF-8 validation (`~7.2 GB/s`), and zero-alloc `*Into` IPC/filter/sort APIs.

## Stage 2 — Dictionary & Extended Logical Types (`v0.3.x`)

- **Dictionary-Encoded Arrays (`DictionaryArray`)**: First-class dictionary encoding/decoding in `arrow.array` and IPC `DictionaryBatch` framing.
- **Fixed-Size & Decimal Types**: `Decimal128`, `FixedSizeBinary`, `FixedSizeList`, and `MapArray` support for financial and Parquet/DataFrame interop.
- **DataFrame Zero-Copy Interop**: Companion bridge with `lin-community/dataframe` (`>=0.3.2`) sharing columnar buffers without serialization.

## Stage 3 — Ecosystem Wire Interop & S-Tier Stress (`v0.4.x`)

- **Cross-Implementation IPC Golden Vectors**: Automated byte-level round-trip validation against Apache Arrow (`pyarrow` / `arrow-rs`) IPC Stream and File fixtures.
- **IPC Body Compression Extension**: Optional codec trait hooks allowing callers to plug `lz4` / `zstd-pure` without adding mandatory dependencies to `arrow`.
- **S-Tier Stress & Soak**: Dedicated `>=60s` multi-worker `--opt speed` IPC fuzzing and compute concurrency verification.

## Quality Tier Exit Criteria (Honest Status)

| Tier | Criteria | Current Status |
| :--- | :--- | :--- |
| **B / A** | Zero `unsafe`, zero FFI, zero external deps, `fmt`/`check`/`test` (def/opt/`--race`) + `wasm32-wasi`, `ipc_security_test` & `property_boundary_test`, `Lin 0.22.0` benchmarks | **Met (`0.2.3`)** |
| **S** | Cross-implementation golden IPC test matrix + `>=60s` multi-worker stress/fuzz harness + Linux soak | **Planned (Stage 3)** |
