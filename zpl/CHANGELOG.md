# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0](https://github.com/codyps/zpl/compare/zpl-v0.3.2...zpl-v0.4.0) - 2026-12-01

<!-- binding-release-notes -->
### Bindings

- test(readme): isolate output and honor adjacent C skip markers ([65ba626](https://github.com/codyps/zpl/commit/65ba626db180bfb5b9002275718c681a0278d55b))
- fix(zpl-go): close retired shared engines after cancellation ([dcdd502](https://github.com/codyps/zpl/commit/dcdd5023148fe1b6b9fba7a44a3a40a4cf2f6598))
- test: run the workspace README examples in every binding ([8e3282e](https://github.com/codyps/zpl/commit/8e3282eb3bd769b8373af7860a0587a194fab8fd))
- feat(zpl-c): install the C library with cargo-c ([e6f6b56](https://github.com/codyps/zpl/commit/e6f6b5629f8bd440a7e55993d11930ae13deaaa4))
- test: run README code examples in every language ([bd9898e](https://github.com/codyps/zpl/commit/bd9898ea94a87d0e17d562319457cd5ce303b640))
- feat(zpl-go): add lazily initialized package-level Render (#95) ([a56d9c3](https://github.com/codyps/zpl/commit/a56d9c3b9235d2bc0ba7c0a238b26e79a83f49b4))
- feat(bindings): add musl and cross-platform Swift prebuilts (#91) ([9d002fd](https://github.com/codyps/zpl/commit/9d002fdde8c7257a86d02d8e176c08e93d266e01))
- feat(render)!: add calibrated GX430t 300-DPI previews ([de65084](https://github.com/codyps/zpl/commit/de65084f8ca279349ff23e404aa83563877e5361))
- feat(dotnet): support .NET Standard and .NET Framework (#89) ([8cc2552](https://github.com/codyps/zpl/commit/8cc2552cd7fed80fe7ddd4af5b43b6a3b986ec45))
- feat(swift): add SwiftPM bindings and XCFramework releases ([ed01a56](https://github.com/codyps/zpl/commit/ed01a5673cdaa661ca021177f0f1ab2477e097a0))
<!-- /binding-release-notes -->

### Added

- *(render)* [**breaking**] add calibrated GX430t 300-DPI previews

### Fixed

- *(ci)* restore CI on Rust 1.100 and Intel macOS ([#97](https://github.com/codyps/zpl/pull/97))

## [0.3.2](https://github.com/codyps/zpl/compare/zpl-v0.3.1...zpl-v0.3.2) - 2026-10-18

<!-- binding-release-notes -->
### Bindings

- fix(dotnet): add relevant NuGet discovery tags (#85) ([c93d85f](https://github.com/codyps/zpl/commit/c93d85fb351ea1108acc14fb16d5a9b045fda6b8))
<!-- /binding-release-notes -->

## [0.3.1](https://github.com/codyps/zpl/compare/zpl-v0.3.0...zpl-v0.3.1) - 2026-10-18

<!-- binding-release-notes -->
### Bindings

- feat(dotnet): add C# bindings and trusted NuGet releases (#84) ([3fdef96](https://github.com/codyps/zpl/commit/3fdef963bb5cbebab1cb65b2c5ed1e172169dd71))
- fix(elixir): build and publish HexDocs for bindings (#81) ([ad721e5](https://github.com/codyps/zpl/commit/ad721e575064b7b0740161e50a6009c0b6094dcf))
<!-- /binding-release-notes -->

## [0.3.0](https://github.com/codyps/zpl/compare/zpl-v0.2.1...zpl-v0.3.0) - 2026-10-17

<!-- binding-release-notes -->
### Bindings

- perf(render): cache resident glyph geometry and streamline Go memory access ([0a9cfa8](https://github.com/codyps/zpl/commit/0a9cfa8c24a0cdf02925ebfa2e4321d187217177))
- fix(render)!: preserve resident fonts for automatic barcode captions ([3633551](https://github.com/codyps/zpl/commit/363355100fb7d0d0c33fa122362360e48a296161))
- fix(release): register Go modules with renderer releases (#72) ([9a3be06](https://github.com/codyps/zpl/commit/9a3be061a002a95c76e447e6b34c63e3cb62a1db))
- feat(go): add interchangeable bindings with wasm2go default (#70) ([350a268](https://github.com/codyps/zpl/commit/350a268096d24f3c24a80ce949b30d77c6572438))
- feat(elixir): distribute checksum-verified prebuilt NIFs (#67) ([756cfb3](https://github.com/codyps/zpl/commit/756cfb3a502371093e7310dad4c6418386e06839))
<!-- /binding-release-notes -->

### Fixed

- *(render)* [**breaking**] preserve resident fonts for automatic barcode captions
- *(render)* [**breaking**] match ZD621 TrueType output ([#71](https://github.com/codyps/zpl/pull/71))

### Other

- *(render)* cache resident glyph geometry and streamline Go memory access
- *(packages)* focus READMEs on registry consumers ([#75](https://github.com/codyps/zpl/pull/75))

## [0.2.1](https://github.com/codyps/zpl/compare/zpl-v0.2.0...zpl-v0.2.1) - 2026-10-09

### Added

- C bindings for parsing, rendering, output adapters, and external fonts ([#63](https://github.com/codyps/zpl/pull/63)).
- Node parsing and external font APIs ([#62](https://github.com/codyps/zpl/pull/62)).
- Elixir bindings and automated Hex releases ([#64](https://github.com/codyps/zpl/pull/64)).

### Fixed

- Automatically prepare release PRs for binding-only changes and synchronize
  C, Wasm/Node, Python, and Elixir versions with the renderer.

### Changed

- Align the C, Wasm/Node, Python, and Elixir package versions with renderer 0.2.1.
  This explicit renderer bump releases binding-only changes through the existing
  npm, PyPI, and Hex workflows. Python retains its existing API. C is distributed
  as source in the renderer release; its ABI version remains 1.

## [0.2.0](https://github.com/codyps/zpl/compare/zpl-v0.1.1...zpl-v0.2.0) - 2026-10-09

### Added

- *(python)* add zplkit bindings and automated PyPI releases ([#61](https://github.com/codyps/zpl/pull/61))
- *(fonts)* resolve ROM paths and support custom font resolvers ([#56](https://github.com/codyps/zpl/pull/56))
- *(fonts)* [**breaking**] support format-independent bitmap providers ([#57](https://github.com/codyps/zpl/pull/57))
- *(fonts)* [**breaking**] unify automatic glyph and encoding recovery
- *(render)* [**breaking**] support caller-supplied and ZPL-downloaded fonts ([#52](https://github.com/codyps/zpl/pull/52))
- *(fonts)* recover and render with shared bitmap fonts ([#51](https://github.com/codyps/zpl/pull/51))
- *(render)* add calibrated TrueType rendering and separate font research

### Fixed

- *(fonts)* match supplied bitmap metrics to printer output
- *(render)* correct supplied TrueType field baselines
- *(render)* match ZD621 QR segmentation and label caption ([#48](https://github.com/codyps/zpl/pull/48))
- *(render)* accept public ZPL printer preview tolerances
- *(render)* match ZD621 PDF417 layout and punctuation encoding
- *(privacy)* remove printer identifiers from docs and capture defaults ([#40](https://github.com/codyps/zpl/pull/40))

### Other

- *(fonts)* normalize captured glyph storage and lookup

### Changed

- **Breaking:** remove ZBF1/ZBF2 decoding (`bitmap_font::unpack`) and the
  `Fonts::insert_zbf`/`insert_named_zbf` methods. Register a format-independent
  `fonts::BitmapFont` provider with `insert_bitmap_font`/`insert_named_bitmap_font`,
  or use `insert_bitmap`/`insert_named_bitmap` with decoded glyphs. Bundled fonts
  continue using compact shared tables; historical capture hash checks remain.

## [0.1.1](https://github.com/codyps/zpl/compare/zpl-v0.1.0...zpl-v0.1.1) - 2026-09-30

### Added

- *(site)* improve previews, downloads, and print history
- *(render)* support request-local formats and retail text encodings

### Fixed

- *(render)* decode legacy text before block layout

### Other

- *(render)* accelerate PNG checksums and glyph layout ([#23](https://github.com/codyps/zpl/pull/23))

## [0.1.0](https://github.com/codyps/zpl/releases/tag/zpl-v0.1.0) - 2026-09-29

### Added

- *(render)* add ZQ610 Plus preview profile and native regressions

### Fixed

- *(render)* match the SurePost printer preview
- add a description
- *(render)* preserve barcode origins around interpretation text
- *(pdf417)* match standalone numeric compaction transitions
- *(render)* quantize Code 39 wide elements before placement
- *(render)* match ZD621 ellipse scan conversion exactly

### Other

- *(release)* add repository and documentation metadata
- *(tests)* skip unused barcode report hashes
- *(tests)* accelerate raster accuracy checks
- *(barcodes)* complete model-specific preview accuracy audit
- specific publish registry in Cargo.toml causes release-plz to choke, just use default
- separate crate API docs from README doctests
- add tested crate quick-start READMEs
- *(release)* restrict published crates
- *(zpl)* exclude asset provenance from crate
- *(zpl)* update sanitized capture hash
- *(zpl)* narrow the published crate
- Update dependencies and CI tools to current compatible releases
- match encoding-specific printer ESC and DEL behavior
- reproduce native tab stops and block spacing
- gate the complete native conformance corpus
- preserve unstable native empty QR evidence
- cap native bitmap fonts and oversized barcode captions
- capture native shipping and typography font sizes
- preserve QR magnification in subsequent barcode width
- reproduce printer automatic QR mask selection
- recognize supported resident fonts in fallback checks
- match layout-specific text control processing
- match retail-caption placement at label edges
- match Code 93 control-substitute captions
- match native text-field NUL processing
- implement legacy character-image remapping
- decode documented Windows code pages
- match native Unicode composition and formatting
- separate resident S from graphic symbols
- add native resident fonts T U and V
- scan active edges and render long text fields accurately
- pin aligned-width barcode printer captures
- capture native font 0 dimension strikes
- honor scalable font minimum and whole-dot FO baseline
- capture font zero defaults and field override sizes
- match blank rows caused by oversized field-block spaces
- preserve repeated spaces in printer field blocks
- supply missing 28x14 automatic-hyphenation glyphs
- fix common text sizes and field-block paragraph layout
- make font-0 anchor controls pixel exact at 40x22
- add native Q and R preset fonts
- add native preset P font and rotated origin compatibility
- match ZD621 unavailable resident font fallback
- concatenate numbered fields and extract substrings
- support serialization masks on the initial label
- resolve inline numbered fields before drawing
- support advanced text properties and bidi layout
- add Unicode font strikes and advanced-text defaults
- support initial serial-number fields
- normalize retail barcode data before encoding
- support bounded text blocks with ZD621 compatibility
- support field direction inside text blocks
- implement field direction and measured ZD621 anchors
- support page mirroring with an independent preview option
- match ZD621 extended QR Model 1 versions
- support QR structured append and mixed manual segments
- support QR manual Kanji encoding
- match printer field-block limits and overflow placement
- implement field-block soft-hyphen markers
- match native backslash glyphs and block alignment
- add captured cent glyphs to resident font strikes
- decode literal field-block backslash escapes
- match printer text origins and edge clamping
- quantize centered block lines before rotation
- reproduce narrow field-block fallback
- match graphic origins and nominal dimensions
- honor graphic box minimum and default dimensions
- implement automatic field-block word hyphenation
- match printer rounding of justified word positions
- reproduce ZD621 graphic symbols and field transitions
- sample the graphic-symbol face with visible probes
- support the complete resident H font
- support the complete resident G font
- support the complete resident E font
- support field-block overflow and explicit line endings
- add resident F and correct explicit bitmap captions
- Support resident fonts B/C and match bitmap text placement
- Preserve short-glyph padding at rotated barcode edges
- Match rotated barcode height at nonpositive label edges
- Match printer barcode ink at negative label edges
- Support Code 93 checksum interpretation and printer formatting
- Match linear barcode captions and Code 11 element widths
- Use the captured FT boundary across linear barcodes
- Match ZD621 retail barcode captions and FT boundaries
- Match ZD621 Code 39 interpretation and baseline placement
- *(qr)* pin printer mask invariance across position and scale
- make printer QR mask analysis reproducible
- *(render)* add printer QR byte-mode selection controls
- *(render)* isolate QR encoding from printer mask selection
- *(render)* pin 200 additional printer ellipse sizes
- Improve ZD621 unequal-axis ellipse scan conversion
- Pin independent ellipse and QR printer accuracy controls
- Use the printer circle curve for equal-axis ellipses
- Match ZD621 circle scan conversion
- Match ZD621 rounded box raster curves
- Honor barcode power-up defaults and omitted BY operands
- Match TLC39 additional-field sizing and numeric transitions
- Match TLC39 short numeric compaction
- Match ZD621 rounded-box inner geometry
- Match ZD621 DataBar finder separator departures
- Mirror DataBar Expanded separators with their data rows
- Optimize QR automatic data across encoding segments
- Match ZD621 DataBar long-weight preview encoding
- Match TLC39 compaction and printer component geometry
- Preserve printer curve controls and document remaining accuracy gaps
- Match MaxiCode compaction and explicit ZD621 preview behavior
- Implement DataBar Expanded AI compression
- Implement Data Matrix compaction and printer escape handling
- Implement Aztec text compaction and correct symbol sizing
- Correct DataBar retail dimensions and UPC-E input handling
- Match composite barcode dimensions to the ZD621 preview
- Match resident fonts, barcode captions and justified text to the printer
- Correct CODABLOCK rows and printer preview text layout
- Support remaining barcode modes and validation commands
- Add an explicit specification profile and default to ZD621
- Make printer preview departures selectable through a ZD621 profile
- Pin printer accuracy and correct shape and barcode rendering
- enforce consistent TOML formatting with Taplo
- Add RasterOutput destination trait and rasterize_into
- Fix workspace Clippy warnings and Rust formatting
- Update workspace dependencies and remove unused parser crates
- simplify rendering exports and group raster APIs
- Extract font sampling into zpl-font-extract crate
- Remove obsolete ZPL prototypes and fix macro warning
- License workspace crates under OSL-3.0
- Rename generic image comparison crate to raster-diff
- Add original local barcode encoders and decoder tests
- Add path-based rendering, captured font extraction, and PNG comparison
- Implement lossless ZPL command-stream parsing with reference coverage
- move things around, start zpl api
