# `mime_guess` — Pure Blood Zero-Alloc File Extension ↔ MIME Database & Lookup

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/mime-guess@v0.1.0 --name mime_guess` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Pure **Blood `v0.0.26`** file extension ↔ MIME media-type database and O(1) zero-allocation
lookup library with 100% database and semantic parity against
[`abonander/mime_guess`](https://github.com/abonander/mime_guess) (`mime_guess 2.0.5`, MIT).

## Capabilities & Scope

- **Complete `mime_guess 2.0.5` Database (`ext_data.blood`, `mime_data.blood`, `tables.blood`):**
  - All **1,408** unique file extensions, **954** unique MIME media-type strings (preserving
    exact upstream casing such as `application/PowerShell` and Microsoft Office `macroEnabled.12`
    types), and **1,417** forward and reverse mappings across all **12** top-level types.
  - Preserves exact upstream multi-MIME priority ordering for all 8 multi-type extensions
    (`dcr`, `erf`, `gz`, `md`, `mp2`, `parquet`, `srf`, `ttf`).
  - Backed by compact immutable static tables (`4,096`-slot `EXT_HT`, avg `1.21` probes;
    `2,048`-slot `REV_HT`, avg `1.34` probes; O(1) top-level dispatch) with **zero runtime
    initialization** and **zero heap allocations**.
- **Forward Lookup (`from_ext`, `from_path`, `MimeGuess`, `IterRaw`):**
  - `from_ext(ext)` / `from_ext_bytes(ext)` — ASCII case-insensitive O(1) lookup, stripping
    nothing from the extension.
  - `from_path(path)` / `from_path_bytes(path)` — Rust `Path::extension()` semantics across
    both `/` and `\` separators: ignores leading-dot dotfiles (`.bashrc`, `/home/u/.gitignore`),
    handles dotfiles with extensions (`.config.json`, `..json`), trailing slashes and `/.`
    components (`foo/bar.txt/`, `foo/bar.txt/.`), parent directory references (`..`), multi-dot
    names (`archive.tar.gz` → `gz`), and UTF-8 multibyte paths with zero filesystem access.
  - Compact 2-byte `@derive(Copy)` `MimeGuess` with `first_raw()`, `first_or_octet_stream()`,
    `first_or_text_plain()`, `first_or(fallback)`, `is_empty()`, `len()`, `count()`, `get(idx)`,
    and double-ended exact-size `iter_raw()` (`IterRaw.next` / `next_back`).
- **Reverse Lookup (`get_extensions`, `get_mime_extensions`, `get_mime_extensions_str`, `Extensions`):**
  - Exact `"type/subtype"`, top-level wildcard `"type/*"`, and global wildcard `"*/*"` lookups
    returning zero-allocation `Extensions` slices in exact `mime_guess 2.0.5` (`build.rs`)
    sorted order.
  - `get_mime_extensions_str` trims surrounding ASCII whitespace, strips `;...` media-type
    parameters, and matches case-insensitively without ever trapping on malformed inputs.
  - `Extensions` provides `len()`, `is_empty()`, `get(idx)`, `first()`, double-ended `iter()`
    (`ExtensionsIter`), ASCII case-insensitive `contains(ext)`, `to_vec()`, `Eq`, `Hash`, and
    `Show`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles natively and to freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation hot paths:** 3 `@budget(max_heap_allocs: 0)` proofs verify that
  `from_ext`, `from_path`, `extract_extension`, `first_raw`, `first_or_octet_stream`,
  `first_or_text_plain`, `first_or`, `iter_raw`, `get_extensions`, `get_mime_extensions`,
  `get_mime_extensions_str`, `Extensions.iter`, and `Extensions.contains` perform **0 heap
  allocations** even on >23-byte extensions and media types.
- **Exhaustively verified:** 15 VM tests across `mime_guess_tests.blood` (100% exhaustive
  digest verification over all 1,408 extensions, all 1,417 forward mappings, all 12 `top/*`
  wildcards, `*/*`, and all 954 exact reverse mappings, plus path/dotfile/casing/parameter
  edge cases) and `budget_property_tests.blood` (3 `@budget(max_heap_allocs: 0)` proofs and
  3 `std.Tape` property & zero-trap fuzz suites).

## Installation

Add `mime_guess` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "mime_guess", git: "https://github.com/Blood-Libs/mime-guess", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Guessing MIME Types from Extensions & Paths

```blood
let g1: mime_guess.MimeGuess = mime_guess.from_ext("HTML")
assert g1.first_raw() is .Some(m) && m == "text/html"

let g2: mime_guess.MimeGuess = mime_guess.from_path("/var/www/assets/archive.tar.gz")
assert g2.len() == 2u64
assert g2.first_or_octet_stream() == "application/gzip"

let it: mime_guess.IterRaw = g2.iter_raw()
while it.next() is .Some(mt) {
    // Yields "application/gzip", then "application/x-gzip" (0 heap allocations)
    let _ = mt
}

// Dotfiles and unknown extensions cleanly return empty guesses
assert mime_guess.from_path("/home/user/.bashrc").is_empty()
assert mime_guess.from_ext("unknown").first_or_octet_stream() == "application/octet-stream"
assert mime_guess.from_ext("unknown").first_or_text_plain() == "text/plain"
```

### Reverse Lookups (Exact & Wildcard)

```blood
if mime_guess.get_mime_extensions_str("text/plain; charset=utf-8") is .Some(exts) {
    assert exts.contains("txt")
    assert exts.contains("log")
}

if mime_guess.get_mime_extensions_str("image/*") is .Some(img_exts) {
    assert img_exts.len() == 102u64
    let it: mime_guess.ExtensionsIter = img_exts.iter()
    while it.next() is .Some(ext) {
        let _ = ext
    }
}

if mime_guess.get_extensions("video", "x-matroska") is .Some(mkv) {
    // Yields "mk3d", "mks", "mkv"
    assert mkv.len() == 3u64
}
```

## Parity Matrix vs `mime_guess 2.0.5`

| Feature / API | `mime_guess 2.0.5` (Rust) | `mime_guess 0.1.0` (Blood) | Notes |
|---|---|---|---|
| Extension → MIME database | 1,408 exts / 954 MIMEs / 1,417 refs | **1,408 / 954 / 1,417** | 100% bit-identical digest verified |
| `from_ext` (ASCII case-insensitive) | `O(log N)` binary search | **O(1) static hash (1.21 avg probes)** | Zero heap allocations |
| `from_path` (`Path::extension()` rules) | OS-native separator | **Both `/` and `\`** | Dotfiles, trailing `/`, `/.`, `..`, UTF-8 |
| `MimeGuess` (`first_raw`, `first_or_*`, `count`, `is_empty`, `iter_raw`) | `Copy` slice wrapper | **2-byte `Copy` handle + `IterRaw`** | Forward & reverse (`next_back`) |
| `get_extensions(top, sub)` / `get_mime_extensions(top, sub)` | `rev-mappings` binary search | **O(1) top dispatch + hash (1.34 avg probes)** | Exact `build.rs` ordering |
| `get_mime_extensions_str(s)` | Trim, strip `;...`, split `/` | **100% parity (zero-alloc)** | Supports `type/*` and `*/*` wildcards |
| `Mime` parsed struct (`mime` crate) | `first() -> Option<Mime>` | Raw `view str` (`first_raw`) | Zero external deps; pair with `mediatype` if structured parsing is needed |

## Limitations

- Returns raw media-type `view str` strings rather than a separate parsed `Mime` struct (keep
  zero external dependencies; callers needing RFC 6838 structured parameter parsing can pass
  the returned string to a media-type parser).
- `get_mime_extensions_str` trims ASCII whitespace (`' '`, `'\t'`, `'\n'`, `'\r'`, `'\x0B'`,
  `'\x0C'`) rather than full Unicode whitespace.
- As with upstream `mime_guess`, guessing inspects only the filename extension and performs
  no filesystem I/O or file-content sniffing.

## License & Credits

Licensed under the [MIT License](LICENSE). Database and semantics derived from
[`abonander/mime_guess`](https://github.com/abonander/mime_guess) (`v2.0.5`, Copyright © 2015
Austin Bonander). See [NOTICE.md](NOTICE.md) for full attribution details.
