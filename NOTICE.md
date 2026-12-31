# NOTICE

`matlab_mat` (`Blood-Libs/matlab-mat`) is an independent, clean-room pure Blood implementation
of the MathWorks MATLAB Level 5 (`.mat`) scientific N-D array binary format codec, featuring
zero-allocation streaming views, RFC 1950 ZLIB `miCOMPRESSED` support, full `miMATRIX` coverage
(numeric real/complex with MATLAB type downcasting, logical, char, sparse CSC, cell, struct,
object), and a canonical Level 5 writer.

## Upstream Reference Studied

- **Project:** `dthul/matfile` (crate `matfile` `0.5.0`)
  - **Repository:** <https://github.com/dthul/matfile>
  - **Commit SHA studied:** `712232b0205ed5cc8baed58bdd370795850ff08b` (`0.5.0`)
  - **Original Author:** Daniel Thul (`daniel.thul@gmail.com`)
  - **Original License:** `MIT`

## Specification Implemented

- **MathWorks MAT-File Format Level 5 (Version `0x0100`):**
  - 128-byte Level 5 header (`116`-byte descriptive text with non-NUL Level 4 discrimination,
    `8`-byte subsystem data offset, `0x0100` version, `"IM"` Little-Endian and `"MI"` Big-Endian
    endianness indicators).
  - All 14 `mi*` data element types (`miINT8 = 1` through `miUTF32 = 18`), Normal 8-byte tags
    with 8-byte alignment padding, Small Data Elements (SDE, 4-byte tag + `1..=4` inline bytes
    within an 8-byte slot), and unpadded RFC 1950 ZLIB `miCOMPRESSED = 15` elements.
  - Complete `miMATRIX = 14` (`mxArray`) subelements across all 15 `mxClass` values (`mxCELL = 1`,
    `mxSTRUCT = 2`, `mxOBJECT = 3`, `mxCHAR = 4`, `mxSPARSE = 5`, `mxDOUBLE = 6`, `mxSINGLE = 7`,
    `mxINT8 = 8`, `mxUINT8 = 9`, `mxINT16 = 10`, `mxUINT16 = 11`, `mxINT32 = 12`, `mxUINT32 = 13`,
    `mxINT64 = 14`, `mxUINT64 = 15`), `COMPLEX`/`GLOBAL`/`LOGICAL` flags, `nzmax`, column-major
    N-D dimensions, automatic MATLAB numeric type downcasting, CSC sparse arrays (`ir`/`jc`/`pr`/`pi`),
    and bounded recursive cell/struct/object containers (`MAX_DEPTH = 32`).

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
