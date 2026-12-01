# ZPL

**[Open the live ZPL editor and preview →](https://codyps.github.io/zpl/)**

Rust tools for parsing Zebra Programming Language (ZPL), rendering labels locally
to PNG, SVG and PDF, and comparing previews from Zebra printers. The workspace also
includes a browser editor and a printer-backed HTTP proxy.

Recover bitmap fonts end to end with the [automatic font CLI](docs/automatic-bitmap-fonts.md),
including cached printer previews, verified JSON and compact Rust font tables.

Run the [Zebra printer simulator](zebra-simulator/README.md) to capture network
print, SGD, and SGD JSON requests in SQLite with a realtime preview log.
The [SGD parser](zebra-sgd-parser/README.md) provides transport-independent request parsing.

Use the [firmware update CLI](docs/firmware-updates.md) to inspect network Zebra
printers and apply local firmware files with model and serial checks.

The parser preserves command bytes, including binary payloads and unknown commands.
The local renderer supports a practical subset of ZPL; unsupported commands return
errors, and approximate font rendering produces warnings. See
[parser coverage](docs/parser-coverage.md), [renderer coverage](docs/local-renderer.md),
and [barcode support](docs/barcodes.md) for the exact boundaries.
[Printer accuracy tests](docs/printer-accuracy.md) pin overpaint, underpaint,
and pixel hashes against checked-in ZD621 previews using the overridable
[ZD621 renderer profile](docs/local-renderer.md#printer-profiles).

The same parser and renderer are available as [libraries](#language-libraries)
for Rust, C/C++, .NET, Elixir, Go, Node.js, Python, and Swift.

## Quick start

Run these commands from the repository root. With Nix and direnv installed, enter
the development environment:

```sh
direnv allow
cargo build --workspace
```

The shell supplies Rust, Cargo, rustfmt, Clippy, Diesel CLI, and SQLite, and sets
`ROOT_PATH` and `DATABASE_URL`. Alternatively, use your own Rust toolchain;
the proxy additionally requires Diesel CLI, SQLite, and a configured database URL.

Render the included sample locally:

```sh
cargo run -p zpl-cmd -- render docs/examples/local-label.zpl /tmp/label.svg
cargo run -p zpl-cmd -- render docs/examples/local-label.zpl /tmp/label.png
cargo run -p zpl-cmd -- render docs/examples/local-label.zpl /tmp/label.pdf
```

`zpl-cmd render` selects PNG, SVG or PDF by the output extension.
PDF includes one page per label; PNG and SVG require a single label. Local
rendering does not contact a printer or external service. Run
`cargo run -p zpl-cmd -- render --help` for profile options. To install the CLI
from this checkout, run `cargo install --locked --path zpl-cmd`, then use
`zpl-cmd render input.zpl output.pdf`.

Inspect command boundaries in a ZPL file:

```sh
cargo run -p zpl --example zpl-parse -- test-data/cc.zpl
```

## Language libraries

Every library wraps the same Rust renderer, renders PNG, SVG, and multipage PDF
locally without a printer or network service, and supports the same renderer
profiles (`zd621`, `specification`, `zq610-plus`, and `gx430t`). All except the Go
package also expose lossless parsing. Each package README covers its full
API, supported platforms, and build-from-source instructions; see
[prebuilt platforms](docs/prebuilt-platforms.md) for the release artifact matrix.

| Language | Package | Install | Documentation |
| --- | --- | --- | --- |
| Rust | `zpl` crate | `cargo add zpl` | [`zpl/`](zpl/README.md) |
| C / C++ | `zpl-c` library | Build with Cargo | [`zpl-c/`](zpl-c/README.md) |
| .NET | `Codyps.Zpl` NuGet package | `dotnet add package Codyps.Zpl` | [`zpl-dotnet/`](zpl-dotnet/README.md) |
| Elixir | `:zpl` Hex package | `{:zpl, "~> 0.2.1"}` in `mix.exs` | [`zpl-elixir/`](zpl-elixir/README.md) |
| Go | `github.com/codyps/zpl/zpl-go` module | `go get github.com/codyps/zpl/zpl-go@v<version>` | [`zpl-go/`](zpl-go/README.md) |
| Node.js | `@codyps/zpl` npm package | `npm install @codyps/zpl` | [`zpl-node/`](zpl-node/README.md) |
| Python | `zplkit` PyPI package | `python -m pip install zplkit` | [`zpl-python/`](zpl-python/README.md) |
| Swift | `ZPL` Swift package | `https://github.com/codyps/zpl-swift` in SwiftPM | [`zpl-swift/`](zpl-swift/README.md) |

The examples below render a label and show how to save the output.

### Rust

Pass an existing output directory to the program, for example with `cargo run -- .`.

```rust
use zpl::{
    output::{Adapter, Pdf, Png, Svg},
    render, Options,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let document = render(
        b"^XA^PW400^LL200^FO20,20^A0N,32,0^FDHello, ZPL!^FS^XZ",
        Options::default(),
    )?;
    for warning in &document.warnings {
        eprintln!("warning: {warning}");
    }
    let out = std::env::args_os().nth(1).map(std::path::PathBuf::from);
    let write = |name: &str, bytes: Vec<u8>| -> std::io::Result<()> {
        if let Some(out) = &out {
            std::fs::write(out.join(name), bytes)?;
        }
        Ok(())
    };
    for (index, scene) in document.labels.iter().enumerate() {
        write(&format!("label-{index}.png"), Png.encode(scene)?)?;
        write(&format!("label-{index}.svg"), Svg.encode(scene)?)?;
    }
    write("labels.pdf", Pdf.encode_pages(&document.labels)?)?;
    Ok(())
}
```

The renderer turns ZPL into a path-based scene shared by the PNG, SVG and PDF adapters.
PDF pages retain physical label dimensions using the scene DPI.
Text uses an embedded bitmap capture of resident font 0; other sizes and rotations
can differ from printer output. See [local rendering](docs/local-renderer.md) for
dimensions, resource limits, font fidelity, and custom output adapters. The other
libraries share these fidelity limits.

### C / C++

A C11/C++ header with shared and static libraries. Build it from this checkout;
consumers of the built artifacts do not need Rust:

```sh
cargo build --locked --release -p zpl-c
```

```c
#include "zpl.h"
#include <stdio.h>

int main(void) {
    const uint8_t source[] = "^XA^PW320^LL160^FO10,10^A0N,24,24^FDHello, C!^FS^XZ";
    ZplDocument *document = NULL;
    ZplScene *scene = NULL;
    ZplBuffer *png = NULL;
    int result = 1;
    if (zpl_render(source, sizeof(source) - 1, NULL, NULL, &document) == ZPL_OK &&
        zpl_document_label(document, 0, &scene) == ZPL_OK &&
        zpl_scene_encode(scene, ZPL_FORMAT_PNG, NULL, &png) == ZPL_OK) {
        ZplBytes bytes = zpl_buffer_bytes(png);
        FILE *file = fopen("label.png", "wb");
        if (file != NULL) {
            result = fwrite(bytes.data, 1, bytes.len, file) == bytes.len ? 0 : 1;
            if (fclose(file) != 0) result = 1;
        }
    }
    zpl_buffer_free(png);
    zpl_scene_free(scene);
    zpl_document_free(document);
    return result;
}
```

See [`examples/render.c`](zpl-c/examples/render.c) for a version that reports
error messages.

### .NET

```sh
dotnet add package Codyps.Zpl
```

```csharp
using Codyps.Zpl;

using var document = Renderer.Render(
    "^XA^FO20,20^A0N,40,40^FDHello, C#!^FS^XZ", RenderOptions.Create(Profile.Zd621));
using var label = document.GetLabel(0);
File.WriteAllBytes("label.png", label.ToPng());
```

### Elixir

<!-- readme-test: skip -->
```elixir
# mix.exs
{:zpl, "~> 0.2.1"}
```

```elixir
document = Zpl.render!("^XA^FO20,20^A0N,32,0^FDHello, ZPL!^FS^XZ", profile: :zd621)
[scene | _] = document.labels
File.write!("label.png", Zpl.Scene.encode!(scene, :png))
```

### Go

```sh
go get github.com/codyps/zpl/zpl-go@v<version>
```

```go
package main

import (
	"context"
	"log"
	"os"

	zpl "github.com/codyps/zpl/zpl-go"
)

func main() {
	ctx := context.Background()
	engine, err := zpl.New(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer engine.Close(context.Background())
	result, err := engine.Render(ctx, zpl.Request{
		Input:   []byte("^XA^FO20,20^A0N,32,0^FDHello, ZPL!^FS^XZ"),
		Format:  zpl.PNG,
		Profile: zpl.ZD621,
		Width:   832,
		Height:  1218,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("label.png", result.Body, 0o644); err != nil {
		log.Fatal(err)
	}
}
```

The default backend is pure Go; build tags select wazero, purego, or cgo backends
with the same API.

### Node.js

```sh
npm install @codyps/zpl
```

```js
import { render } from '@codyps/zpl';
import { writeFileSync } from 'node:fs';

const result = render('^XA^FO20,20^A0N,32,0^FDHello, ZPL!^FS^XZ', {
  format: 'png',
  profile: 'zd621',
});
writeFileSync('label.png', result.data);
```

### Python

```sh
python -m pip install zplkit
```

```python
from pathlib import Path
from zplkit import Options, render

document = render(b"^XA^FO20,20^A0N,32,0^FDHello, ZPL!^FS^XZ", Options(profile="zd621"))
Path("label.png").write_bytes(document.labels[0].png())
```

### Swift

<!-- readme-test: skip -->
```swift
// Package.swift
.package(url: "https://github.com/codyps/zpl-swift", exact: "VERSION")
// target dependency: .product(name: "ZPL", package: "zpl-swift")
```

```swift
import Foundation
import ZPL

let document = try ZPL.render("^XA^FO20,20^A0N,32,0^FDHello, ZPL!^FS^XZ")
let png = try document.label(at: 0).encode(.png)
try png.write(to: URL(fileURLWithPath: "label.png"))
```

Swift releases are distributed from [`codyps/zpl-swift`](https://github.com/codyps/zpl-swift).

## Browser preview

**[Try the browser preview on GitHub Pages](https://codyps.github.io/zpl/).**

The static editor in [`site/`](site/) uses `zpl-wasm` to render in the browser,
with selectable labels and PNG/SVG/PDF downloads. ZPL stays in the browser.

For a local build, use a Rust toolchain with rustup, Node.js 22 or later, and Python 3:

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.128 --locked
bash scripts/build-site.sh
python3 -m http.server 8080 --directory _site
```

Open <http://localhost:8080/>. See [browser preview](docs/web-preview.md) for
browser tests and GitHub Pages deployment.

## Renderer HTTP API

[`zpl-render-api`](zpl-render-api/) runs the local renderer on Cloudflare Workers
with public, rate-limited access. It implements Labelary-style POST URLs for PNG
rendering, including binary uploads and label selection, plus LabelZoom-compatible
ZPL-to-PNG and multipage PDF conversion routes. See the
[API and deployment guide](docs/worker-api.md) for compatibility, limits,
hosting cost comparisons, and local testing.

## Printer-backed previews

To inventory and recapture the saved `zpl` and `zpl-comparison` previews at the
ZQ610 Plus's 384-dot width, see [printer recapture](docs/printer-recapture.md).
The tool saves source/submission bytes, printer identity, timestamps and SHA-256
provenance separately from the existing test baselines.

To request a PNG from a Zebra printer's HTTP preview API, replace `printer.local`
with your printer's address:

```sh
cargo run -p zebra-http-api --example zebra-render -- \
  --host http://printer.local/ docs/examples/local-label.zpl /tmp/printer-label.png
```

For a socket-activated Linux service with TCP or Unix sockets, use the
[NixOS module](docs/nixos.md).

To run the proxy and its browser interface, start in the repository root inside
the development shell:

```sh
mkdir -p _db
cd zpl-proxy-api
cargo run -- --printers printers.json --bind-addr 127.0.0.1:3000
```

Create `printers.json` from the [named-printer configuration example](docs/proxy-cache.md),
then open <http://127.0.0.1:3000/>. Run the proxy from `zpl-proxy-api/` because its
static asset paths are relative to that directory. Outside the development shell,
set `DATABASE_URL` to an absolute SQLite database path. Pending Diesel migrations
are embedded in the executable and applied automatically before requests are served.

The proxy exposes `POST /api/printers/{name}/preview` and stores submitted ZPL, PNG results,
errors, and request history in SQLite. One proxy can manage multiple named printers; each physical printer must have
only one owning proxy instance. See [cache behavior and refresh controls](docs/proxy-cache.md)
and [telemetry](docs/telemetry.md).

## Workspace

| Crate | Purpose |
| --- | --- |
| [`zpl`](zpl/) | Command-stream parser, local renderer, bitmap font types, PNG/SVG/PDF output |
| [`zpl-cmd`](zpl-cmd/) | Local command-line rendering with `zpl-cmd render` |
| [`zpl-wasm`](zpl-wasm/) | WebAssembly bindings for the browser preview |
| [`zpl-c`](zpl-c/), [`zpl-dotnet`](zpl-dotnet/), [`zpl-elixir`](zpl-elixir/), [`zpl-go`](zpl-go/), [`zpl-node`](zpl-node/), [`zpl-python`](zpl-python/), [`zpl-swift`](zpl-swift/) | [Language libraries](#language-libraries) for C/C++, .NET, Elixir, Go, Node.js, Python, and Swift |
| [`zpl-render-api`](zpl-render-api/) | Cloudflare Worker, Labelary/LabelZoom HTTP subsets, compressed PNG and multipage PDF output |
| [`zebra-http-api`](zebra-http-api/) | Printer HTTP client and rendering/comparison examples |
| [`zpl-proxy-api`](zpl-proxy-api/) | Axum proxy, browser interface, SQLite cache and request history |
| [`raster-diff`](raster-diff/) | Raster decoding, pixel comparisons, and the `png-diff` CLI |

Shared fixtures live in [`test-data/`](test-data/). The
[documentation index](docs/README.md) links the bundled ZPL reference, font
extraction and reconstruction studies, rendering comparisons, and release setup.

## Development

Run from the repository root in the development shell:

```sh
cargo test --workspace
cargo test -p zpl --lib
cargo fmt --all -- --check
taplo fmt --check
cargo clippy --workspace --all-targets
```

Use `taplo fmt` to automatically format TOML files and `nix fmt` for Nix files.
CI checks TOML formatting with the same Taplo configuration.

Development and test builds use line-table debug information to keep file/line
backtraces while reducing build artifact size. For full type and variable
information in a debugger, use `cargo build --profile debugging` or
`cargo test --profile debugging`; artifacts are written to `target/debugging/`.
The custom profile also works with Cargo versions before 1.99. It inherits the
development profile, so debugger test builds use its unoptimized settings rather
than the normal test profile's `opt-level = 1`.

CI uploads the Linux (`x86_64-linux`) and Intel macOS (`x86_64-darwin`)
development shells and their dependency closures to `codyps.cachix.org` on
pushes to every branch, pull requests, and manual CI runs when write credentials
are available. All workflows use GitHub-hosted runners: `ubuntu-24.04` for
Linux and `macos-15-intel` for the Intel macOS shell. Benchmarks run only on Linux.
The shell jobs use the checked-in `flake.lock`. Set the repository secret
`CACHIX_AUTH_TOKEN` to a token with write access to the `codyps` cache.
Jobs without the secret (including fork and Dependabot PRs) still build using
public caches, but skip uploads. Cachix uploads completed derivations as they
build; a successful build also pushes the full shell closure, including
substituted dependencies. This follows the
[nix.dev CI guide](https://nix.dev/guides/recipes/continuous-integration-github-actions).
ARM shells are not covered by these runners. Rust tests, Clippy, and the Pages
build use GitHub Actions Cargo caches, with writes restricted to main; they no
longer require private runner networking or Warbler cache credentials.
The flake configures `codyps.cachix.org` and `nix-community.cachix.org` as extra
cache sources with their public signing keys, preserving Nix's default cache.
Accept the flake's cache settings when prompted, or use
`nix develop --accept-flake-config`. CI accepts these settings explicitly.

`test-data/generate.sh` is a separate external-service
check: it sends fixtures to Labelary and writes PDFs under `test-data/_gen/`.
See [AGENTS.md](AGENTS.md) for contribution and testing conventions.

## License

Licensed under the [Open Software License version 3.0](LICENSE).
