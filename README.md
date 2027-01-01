# `mime_guess` — Pure Blood Zero-Alloc File Extension ↔ MIME Database & Lookup

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mime-guess/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mime-guess/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mime-guess@v0.1.0 --name mime_guess`
> **Docs & Benchmarks:** [blood-libs.github.io/mime-guess/](https://blood-libs.github.io/mime-guess/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.418 ms | 0.970 ms | **Blood 2.32× faster** |
| WASM32 `Oz` gz | 33.6 KiB | 52.6 KiB | -36% |
| Native ELF / RSS | 237.8 KiB / 1916 KiB | 615.3 KiB / 2428 KiB | -61% ELF |
| LLVM Tests | 15/15 passed (0.85s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mime_guess` 2.0.5 using identical fixtures, identical FNV-1a 64-bit output checksums (`1687176158498818213`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 309-mime-guess Benchmark Workload (Forward Path/Extension + Reverse MIME Lookups)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.418 ms/call | 0.970 ms/call | **Blood 2.32× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1916 KiB | 2428 KiB | -21% |
| **Native ELF binary** (stripped release) | 237.8 KiB | 615.3 KiB | -61% |
| **Release build time** (cold) | 1.4s | 2.3s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.541 ms/call | 1.260 ms/call | **Blood 2.33× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 88.4 KiB / **34.4 KiB** | 144.2 KiB / 53.8 KiB | -36% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 84.3 KiB / **33.6 KiB** | 136.0 KiB / 52.6 KiB | -36% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=15 executed=15 passed=15 failed=0 skipped=0 refused=0` (0.85s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.32× faster natively** (`0.418 ms` vs `0.970 ms`) and **Blood is 2.33× faster in WASM32** (-36% `Oz` gz), with `0 unsafe`, `caps: []`, -61% native ELF, and -21% Peak RSS.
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

## License & Credits

Licensed under the [MIT License](LICENSE). Database and semantics derived from
[`abonander/mime_guess`](https://github.com/abonander/mime_guess) (`v2.0.5`, Copyright © 2015
Austin Bonander). See [NOTICE.md](NOTICE.md) for full attribution details.
