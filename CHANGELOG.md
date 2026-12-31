# Changelog

All notable changes to `mime_guess` (`Blood-Libs/mime-guess`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Complete `mime_guess 2.0.5` Database (`ext_data.blood`, `mime_data.blood`, `tables.blood`):**
  - All `1,408` lowercase ASCII extensions, `954` unique exact-case MIME strings, and
    `1,417` forward/reverse mappings across all `12` top-level MIME types.
  - O(1) static open-addressing hash tables (`4,096`-slot `EXT_HT`, avg `1.21` probes;
    `2,048`-slot `REV_HT`, avg `1.34` probes) and O(1) top-level type dispatch with zero
    runtime initialization and zero heap allocations.
- **Forward Lookup & Core Types (`types.blood`, `lookup.blood`):**
  - 2-byte `@derive(Copy, Eq, Hash)` `MimeGuess` (`empty`, `from_ext`, `from_ext_bytes`,
    `from_path`, `from_path_bytes`, `is_empty`, `len`, `count`, `get`, `first_raw`,
    `first_or_octet_stream`, `first_or_text_plain`, `first_or`, `iter_raw`, `Show`).
  - Double-ended exact-size zero-allocation `IterRaw` (`next`, `next_back`, `len`, `is_empty`).
  - `extract_extension` / `extract_extension_bytes` matching Rust `Path::extension()` semantics
    across `/` and `\` separators (dotfiles, trailing slashes, `/.`, `..`, multi-dot names,
    and UTF-8 paths).
- **Reverse Mapping API (`lookup.blood`, `types.blood`):**
  - `get_extensions` / `get_extensions_bytes`, `get_mime_extensions`, and
    `get_mime_extensions_str` / `get_mime_extensions_bytes` supporting exact `type/subtype`,
    `type/*`, and `*/*` wildcards and `;...` parameter stripping in exact `mime_guess 2.0.5`
    `build.rs` ordering.
  - Zero-allocation `Extensions` slice handle (`len`, `is_empty`, `get`, `first`, `iter`,
    `contains`, `to_vec`, `Eq`, `Hash`, `Show`) and double-ended `ExtensionsIter`.
  - Database introspection helpers `extension_at` and `mime_at`.
- **Verification Suite (`mime_guess_tests.blood`, `budget_property_tests.blood`):**
  - 15 VM tests including exhaustive full-database FNV-1a digest verification across all 1,408
    extensions, all 1,417 forward/reverse mappings, all 12 `top/*` wildcards, and all 954
    exact subtypes, plus 3 `@budget(max_heap_allocs: 0)` zero-allocation proofs and 3
    `std.Tape` property & zero-trap fuzz suites.
