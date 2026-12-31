# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Changed
- Refreshed the dependency lockfile (transitive patch/minor updates) and
  upgraded the TUI stack to **ratatui 0.30** / **crossterm 0.29**.
- Upgraded the DOCX engine to **rdocx 0.19 / oxml-layout 0.17.1**: upstream
  landed the continuous-column band behaviour our vendored patch 0009 provided
  (in a refined `begin_continuous_column_band` form), so the patch is retired,
  the vendored `crates/rdocx-layout` copy is replaced by the 0.19.0 package
  (patch 0010 re-applied for the monorepo-only test dependency), and the
  `GlyphRun.horizontal_scale` (`w:rPr/w:w`) field is threaded through the
  bridge. The mid-page column-balance and column-break gaps remain open
  upstream and stay `#[ignore]`d with updated reasons.
- Rebranded the project to **Office Terminal** (`ot` / `office-terminal`). Legacy
  `kitty-pptx` config paths, filenames and environment variables are still accepted
  as fallbacks.
- Raised the declared MSRV to Rust 1.93, matching the DOCX engine
  (`rdocx-layout` 0.17).
- Replaced the uncleared upstream `sample-1` parity deck and its reference PNGs
  with the synthetic `synthetic-1` fixture. The old assets were purged from git
  history.
- Marked the XLSX track as a proposal; the loader rejects `.xlsx` input.

### Added
- `THIRD_PARTY_NOTICES.md`, the full OFL 1.1 text for the bundled fonts, and
  license/notice files in release archives.
- `CODE_OF_CONDUCT.md`, `SECURITY.md`, and screenshot provenance notes.
- MSRV and first-party `cargo fmt` checks in CI.

### Fixed
- Vendoring integrity: patch 0008 now carries its full `metafile-core` /
  `metafile-emf` / `metafile-wmf` hunks (previously only the `metafile-emfplus`
  side was captured, so a re-vendor could not reproduce the tree), and new
  patch 0014 captures the `metafile-dib` / `metafile-emfplus` manifest deltas
  (`publish = false`, exact intra-family pins) that were carried undocumented.
  Dropped inert crates.io packaging artifacts (`.cargo-ok`, `.cargo_vcs_info.json`,
  per-crate `Cargo.lock`) from the vendored metafile crates and `rdocx-layout`,
  normalized the `metafile-dib` / `metafile-emfplus` LICENSE files to the
  published packages, and corrected `crates/VENDORED.md` (baseline = the
  published `1.0.1` packages, `Cargo.toml.orig` dropped everywhere). The full
  0001–0014 patch sequence now reproduces every vendored directory
  byte-identically from pristine upstream sources.
- `ot export --dpi` values are now clamped to the documented 50–600 range with
  a warning instead of being passed through unvalidated.
- Release workflow: current macOS runners, portable checksum generation, and
  `contents: write` permission for release uploads.
- `cargo run -p office-terminal-cli` now selects the `ot` binary by default.
- Release archives now include the changelog, third-party notices, font license,
  and vendoring provenance.

### Docs
- PRD 04/05/09/15/16 reconciled with the implementation: `--svg-text-mode`
  flag name and its `paths|selectable|text` values, the real keymap (`p`
  presenter, `Tab`/`s` sorter, `m` media), root flags (`--mode`, `--metafile`,
  `--generate-completions`) and `--width`; config sections other than
  `[display]` / `[export]` and the presenter stopwatch features are now
  explicitly marked planned instead of documented as live; removed the
  nonexistent `present` subcommand and `--pages` flag from examples.

## [0.1.0] - 2026-11-22

### Added
- **Core Presentation Engine**: High-fidelity OOXML PowerPoint (`.pptx`) parser and resolution-independent vector display list (`VectorSlide`).
- **PDF Document Support**: Direct PDF presentation and document reading with automatic slide-vs-document aspect detection.
- **Word Document Input**: `.docx` / `.dotx` / `.docm` pagination through the vendored `rdocx` layout engine, rendered in Reader Mode with headings outline, full-text search, and PNG/SVG export parity.
- **Kitty Graphics Protocol Driver**: Native PNG transmission, direct cell placement, and terminal dimension probing with no terminal fallback.
- **Dual-Mode Interactive TUI Presenter**:
  - Full-bleed normal view with aspect ratio compensation.
  - Split-pane presenter view with current slide, next slide preview thumbnail, speaker notes, and presentation timer.
  - Interactive 2D slide sorter grid (`Tab` or `s`) with instant slide navigation.
  - Multi-page document reader mode with continuous scroll and side-by-side spread.
  - Interactive table of contents / fuzzy search navigation overlay.
- **Headless Vector & Raster Export**:
  - Batch SVG export with selectable text or converted glyph outlines.
  - High-resolution PNG export at custom DPI or explicit pixel widths.
- **Document Inspection**: CLI commands for extracting presentation structure, slide dimensions, speaker notes, and comments (`dump` and `info`).
- **Shell Completions**: Shell script generation for Bash, Zsh, Fish, Elvish, and PowerShell.
