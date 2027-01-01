# `matlab_mat` — Pure Blood Zero-Alloc MathWorks MATLAB Level 5 (`.mat`) Scientific N-D Array Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/matlab-mat/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/matlab-mat/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/matlab-mat@v0.1.0 --name matlab_mat`
> **Docs & Benchmarks:** [blood-libs.github.io/matlab-mat/](https://blood-libs.github.io/matlab-mat/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.054 ms | 0.120 ms | **Blood 2.21× faster** |
| WASM32 `Oz` gz | 6.4 KiB | 37.2 KiB | -83% |
| Native ELF / RSS | 160.6 KiB / 2108 KiB | 367.8 KiB / 2772 KiB | -56% ELF |
| LLVM Tests | 30/30 passed (1.13s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for **MathWorks MATLAB Level 5 (`.mat`, version `0x0100`)**
scientific N-D array datasets in pure **Blood `v0.0.26`**, inspired by `dthul/matfile` (`matfile 0.5.0`)
and implementing the full MathWorks MAT-File Format Level 5 specification.

## Supported Format Features

- **128-Byte Level 5 Header & Endianness (`header.blood`):**
  - Descriptive ASCII text (`116` bytes, enforcing the Level 5 non-NUL 4-byte discrimination rule),
    `8`-byte subsystem data offset (including both MATLAB NUL-padded and GNU Octave space-padded
    absent offsets), version `0x0100`, and **full Little-Endian (`"IM"`) and Big-Endian (`"MI"`)**
    decoding and encoding.
- **Data Element Tagging, Small Data Elements (SDE) & Pure ZLIB (`element.blood`, `zlib.blood`):**
  - All 14 official `mi*` data types (`miINT8 = 1` through `miUTF32 = 18`, rejecting reserved `8, 10, 11`).
  - Exact **Normal Data Elements** (8-byte tag + 8-byte alignment padding) and **Small Data Elements
    (SDE)** (4-byte tag with `upper_u16 != 0` + `1..=4` inline bytes in an 8-byte slot) in both LE and BE.
  - Pure Blood **RFC 1950 ZLIB / RFC 1951 DEFLATE / Adler-32** (`miCOMPRESSED = 15`, zero trailing
    padding between consecutive compressed elements) backed by `std.compress.deflate` with strict
    anti-zip-bomb `MatLimits` (`max_decompressed_bytes`, `max_deflate_blocks`).
- **Complete `miMATRIX` (`mxArray`) N-D Codec (`numeric.blood`, `matrix.blood`):**
  - All 15 `mxClass` codes (`mxCELL = 1` .. `mxUINT64 = 15`), `COMPLEX` (`0x08`), `GLOBAL` (`0x04`),
    `LOGICAL` (`0x02`) flags, `nzmax`, column-major Fortran N-D dimensions, and Normal/SDE names.
  - **All 10 dense numeric types** (`Double`, `Single`, `Int8`, `UInt8`, `Int16`, `UInt16`, `Int32`,
    `UInt32`, `Int64`, `UInt64`) — **real and complex**, including **automatic MATLAB numeric type
    downcasting widening** (e.g., `mxDOUBLE` stored as `miUINT8`/`miINT16`/`miINT32`, mixed `pr`/`pi`
    storage types).
  - **`mxLOGICAL`**, **`mxCHAR`** (`miUTF8`, `miUTF16` with surrogate pairs, `miUINT16`, `miUTF32`,
    `miUINT8`, `miINT8`), **`mxSPARSE`** (CSC `ir`/`jc`/`pr`/`pi`, real & complex, validated invariants),
    recursive **`mxCELL`**, **`mxSTRUCT`**, **`mxOBJECT`**, and empty `miMATRIX` (`byte_size == 0`)
    placeholders bounded by `MAX_DEPTH = 32`.
  - **Proven Zero-Allocation Fast Views (`@budget(max_heap_allocs: 0)`):** `MatFileView`,
    `MatElementIter`, `MatMatrixIter`, `MatrixView`, `DimIter`, `NumericSliceView`, `NumF64Iter`..
    `NumU8Iter`, `decode_*_into`, `CellElemIter`, and `StructFieldIter` perform **0 heap allocations**
    over uncompressed `miMATRIX` streams and caller-provided scratch buffers for `miCOMPRESSED`.
- **Canonical Level 5 `.mat` Writer (`writer.blood`):**
  - `MatWriter` writing Little-Endian (`"IM"`) or Big-Endian (`"MI"`), uncompressed `miMATRIX` or
    RFC 1950 ZLIB `miCOMPRESSED`, automatic SDE (`1..=4` byte subelements), all 10 numeric types
    (real & complex + downcast helpers), logical, char (UTF-8 / UTF-16), sparse CSC, and recursive
    cell/struct/object trees — readable by MATLAB, GNU Octave, SciPy, and `matfile 0.5.0`.

## Parity Coverage vs Upstream (`dthul/matfile 0.5.0`)

| Capability | `matfile 0.5.0` (Rust) | `matlab_mat 0.1.0` (Blood) |
|---|---|---|
| Level 5 128B header (LE `"IM"` & BE `"MI"`) | Yes | **Yes** |
| Normal Data Elements + Small Data Elements (SDE) | Yes | **Yes** |
| `miCOMPRESSED` (RFC 1950 ZLIB) + anti-zip-bomb limits | Yes (unbounded inflate) | **Yes (`MatLimits` bounded)** |
| Dense numeric real & complex (`f64`..`u64`) + downcasting | Yes (note: `mxINT32`/`miINT32` bug in `0.5.0`) | **Yes (all 10 classes + bug fixed)** |
| `mxLOGICAL` arrays | Ignored | **Full read & write** |
| `mxCHAR` (`miUTF8`/`miUTF16`/`miUINT16`/`miUTF32`) | Ignored | **Full read & write** |
| `mxSPARSE` (CSC real & complex) | Internal only (skipped in `MatFile`) | **Full public read & write** |
| `mxCELL` recursive arrays (`MAX_DEPTH = 32`) | Ignored | **Full read & write** |
| `mxSTRUCT` & `mxOBJECT` recursive arrays | Ignored | **Full read & write** |
| Zero-allocation streaming views (`@budget(max_heap_allocs: 0)`) | No (`read_to_end` + per-array `Vec`) | **Yes (`MatFileView` / `MatrixView`)** |
| Level 5 `.mat` Writer (`MatWriter`) | Not implemented | **Full LE/BE + ZLIB + SDE writer** |
| Purity & freestanding WASM32 | Pure Rust | **`caps: []`, `0 unsafe`, `0` host imports** |

> **Scope note:** Legacy Level 4 (`.mat` v4) and HDF5-based Level 7.3 (`.mat -v7.3`) formats are
> outside the Level 5 specification and are cleanly rejected by `MatHeaderView.parse`.

## Installation

Add `matlab_mat` to your `package.blood`:

```blood
Package {
    name: "my_scientific_app"
    src: "."
    deps: [
        Dep { name: "matlab_mat", git: "https://github.com/Blood-Libs/matlab-mat", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming View (Uncompressed `.mat`, 0 Heap Allocations)

```blood
let fv: matlab_mat.MatFileView = matlab_mat.MatFileView.parse(mat_bytes)?
if fv.find_matrix("A")? is .Some(m) {
    let it: matlab_mat.NumF64Iter = m.real_view()?.iter_f64()?
    loop {
        let .Some(val) = it.next() else { break }
        let _ = val
    }
}
```

### Full Owned Parsing (Uncompressed + ZLIB `miCOMPRESSED`, All `mxClass` Types)

```blood
let mf: matlab_mat.MatFile = matlab_mat.MatFile.parse(mat_bytes)?
if mf.find_by_name("S1") is .Some(arr) {
    match arr.data {
        .Sparse { data } => { let _ = (data.ir, data.jc, data.real) }
        _ => {}
    }
}
```

### Canonical Level 5 `.mat` Writer

```blood
let w: matlab_mat.MatWriter = matlab_mat.MatWriter.new()
w.set_compress(true)
w.write_f64_complex("psi", [2i32, 2i32], [1.0f64, 2.0f64, 3.0f64, 4.0f64], [0.5f64, -0.5f64, 0.25f64, -0.25f64])?
w.write_char("label", "quantum-state")?
w.write_sparse_f64("K", 4i32, 4i32, [0i32, 3i32], [0i32, 1i32, 1i32, 1i32, 2i32], [10.0f64, 20.0f64])?
let mat_bytes: Vec<u8> = w.finish()
```

## Verification & Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `30/30` passing (`failed=0, refused=0`), including 8 real MATLAB &
  GNU Octave upstream `.mat` byte vectors, `@budget(max_heap_allocs: 0)` proofs across LE/BE and
  scratch-inflated buffers, `MatLimits` anti-zip-bomb/depth/DoS guards, `std.Tape` property tests,
  and zero-trap fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `matfile` 0.5.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`12822437939475375640`), ABBA interleaving, and `5×` liveness gates. Full harness and all 212 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 208-matlab-mat Benchmark Workload (MathWorks MATLAB Level 5 `.mat` Scientific N-D Array Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.054 ms/call | 0.120 ms/call | **Blood 2.21× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2108 KiB | 2772 KiB | -24% |
| **Native ELF binary** (stripped release) | 160.6 KiB | 367.8 KiB | -56% |
| **Release build time** (cold) | 2.2s | 5.7s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.058 ms/call | 0.234 ms/call | **Blood 4.02× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 22.8 KiB / **7.7 KiB** | 113.7 KiB / 40.3 KiB | -81% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.8 KiB / **6.4 KiB** | 93.9 KiB / 37.2 KiB | -83% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (1.13s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.21× faster natively** (`0.054 ms` vs `0.120 ms`) and **Blood is 4.02× faster in WASM32** (-83% `Oz` gz), with `0 unsafe`, `caps: []`, -56% native ELF, and -24% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Inspired by [`dthul/matfile`](https://github.com/dthul/matfile) (`0.5.0`, MIT License, Daniel Thul)
and the MathWorks MAT-File Format Level 5 specification. Independent pure Blood implementation
licensed under the MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
