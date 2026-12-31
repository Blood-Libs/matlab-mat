# Changelog

All notable changes to `matlab_mat` (`Blood-Libs/matlab-mat`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Wire Constants & Endian Loaders (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `MatError`, `Endianness` (`Little` `"IM"`, `Big` `"MI"`),
    `MatLimits` (anti-zip-bomb `max_decompressed_bytes`, `max_deflate_blocks`, `max_depth = 32`,
    `max_elements_per_array`, `max_dims`, `max_fields`), all 14 `mi*` `DataType` codes, all 15
    `mx*` `MxClass` codes, `ArrayFlags`, checked `u64` arithmetic, 8-byte alignment helpers, LE/BE
    scalar loaders, and zero-alloc RFC 3629 UTF-8 validation.
- **128-Byte Level 5 Header Codec (`header.blood`):**
  - Zero-alloc `MatHeaderView.parse` + owned `MatHeader.from_view` supporting both Little-Endian
    (`"IM"`) and Big-Endian (`"MI"`), Level 4 non-NUL discrimination, `0x0100` version verification,
    and MATLAB/Octave subsystem data offset handling.
- **Data Element Tagging, SDE & Stream Iterator (`element.blood`):**
  - Exact Normal Data Element (8B tag + 8B alignment padding; 0 padding for `miCOMPRESSED`) and
    Small Data Element (SDE, 4B tag + `1..=4` inline bytes in 8B slot) decoding in both LE and BE,
    plus zero-alloc `MatElementIter`.
- **Pure Blood RFC 1950 ZLIB Codec (`zlib.blood`):**
  - `adler32`, `decompress_zlib`, `decompress_zlib_into`, `decompress_compressed_element`,
    `decompress_compressed_element_into`, `compress_zlib`, `compress_zlib_level`, and
    `compress_zlib_level_into` backed by `std.compress.deflate` with strict `MatLimits` enforcement.
- **Zero-Allocation Numeric Views & Decoders (`numeric.blood`):**
  - `@derive(Copy)` `NumericSliceView` with automatic MATLAB type-downcasting widening across
    `decode_f64_into`..`decode_u8_into`, `decode_logical_into`, random-access `get_*`, zero-copy
    `raw_bytes`, and streaming `@derive(Copy)` iterators `NumF64Iter`..`NumU8Iter`.
- **Complete `miMATRIX` Codec (`matrix.blood`):**
  - Zero-allocation `MatFileView`, `MatMatrixIter`, `MatrixView`, `DimIter`, `CellElemIter`, and
    `StructFieldIter` (`@budget(max_heap_allocs: 0)` proven).
  - Full owned `MatFile.parse` / `MatFile.parse_with_limits` / `MatArray` / `MatData` supporting
    all 10 numeric classes (real & complex + downcasting), `mxLOGICAL`, `mxCHAR` (`miUTF8`,
    `miUTF16` with surrogate pairs, `miUINT16`, `miUTF32`, `miUINT8`, `miINT8`), `mxSPARSE` (CSC
    real & complex with invariant validation), recursive `mxCELL`, `mxSTRUCT`, `mxOBJECT`, and empty
    `miMATRIX` placeholders guarded by `MAX_DEPTH = 32`.
- **Canonical Level 5 Writer (`writer.blood`):**
  - `MatWriter` emitting Little-Endian or Big-Endian `.mat` Level 5 files with automatic SDE,
    optional RFC 1950 ZLIB `miCOMPRESSED` encoding, and full coverage of numeric, complex,
    downcast, logical, char, sparse CSC, cell, struct, and object arrays.
- **Verification Suite (`header_element_tests.blood`, `matrix_writer_tests.blood`, `property_tests.blood`):**
  - 30 BIR VM tests including 8 real MATLAB & GNU Octave upstream `.mat` fixtures, LE/BE & ZLIB
    round-trips, `@budget(max_heap_allocs: 0)` proofs, anti-zip-bomb & depth DoS guards, `std.Tape`
    property tests, and zero-trap fuzzing.
