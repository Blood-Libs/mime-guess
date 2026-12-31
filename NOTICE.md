# NOTICE

`mime_guess` (`Blood-Libs/mime-guess`) is an independent pure Blood implementation
of a zero-allocation file extension <-> MIME media-type database and lookup library
with 100% semantic and data parity against `mime_guess 2.0.5`.

## Upstream Reference & Database Studied

- **Rust Reference Crate:** `mime_guess` `2.0.5`
  - **Repository:** <https://github.com/abonander/mime_guess>
  - **Crates.io `mime_guess 2.0.5` VCS SHA-1 (`.cargo_vcs_info.json`):** `805964fb54871f0154ee155bf21729b77ffd4a1c`
  - **Original License:** MIT License
  - **Original Author / Copyright:** Austin Bonander (`Copyright (c) 2015 Austin Bonander`)
- **Database Parity (`src/mime_types.rs` & `build.rs`):**
  - All `1,408` lowercase ASCII file extensions, all `954` unique MIME media-type strings
    (preserving exact original casing such as `application/PowerShell` and
    `application/vnd.ms-excel.sheet.macroEnabled.12`), and all `1,417` forward and reverse
    mappings in exact priority and `build.rs` sorted order across all `12` top-level types.

## Implementation Notes

- **Static O(1) Lookup Tables (`tables.blood`, `ext_data.blood`, `mime_data.blood`):**
  - Precomputed static open-addressing hash tables (`4,096`-slot `EXT_HT`, average `1.21`
    probes, max `5`; `2,048`-slot `REV_HT`, average `1.34` probes, max `6`), O(1) top-level
    dispatch across all `12` top-level types, and chunked static `view str` string tables
    requiring zero runtime initialization and zero heap allocations.
- **Core API (`types.blood`, `lookup.blood`):**
  - 2-byte `@derive(Copy)` `MimeGuess`, double-ended `IterRaw`, zero-allocation `Extensions`
    slice handle and double-ended `ExtensionsIter`, `from_ext` / `from_ext_bytes`,
    `from_path` / `from_path_bytes` (Rust `Path::extension()` semantics across `/` and `\`),
    `extract_extension` / `extract_extension_bytes`, `get_extensions`, `get_mime_extensions`,
    and `get_mime_extensions_str` / `get_mime_extensions_bytes` (including `type/*` and `*/*`
    wildcards and `;...` parameter stripping).

Licensed under the MIT License (see [`LICENSE`](LICENSE)).
