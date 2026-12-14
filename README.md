# Notist Official Component Packages

Official Web Component packages for [Notist](https://github.com/AzurIce/notist).

## Packages

| Package | Exports | Description |
| :--- | :--- | :--- |
| [`grammar`](./grammar/README.md) | `graph`, `diagram` | Grammar railroad diagrams compiled from Rust/WASM (offline, zero CDN). |
| [`katex`](./katex/README.md) | `math` | Inline and block LaTeX math rendered with KaTeX. |
| [`mermaid`](./mermaid/README.md) | `diagram` | Mermaid diagrams with HTML/SVG labels and theme synchronization. |
| [`pele`](./pele/README.md) | `diagram` | Themeable SVG Mermaid diagrams via Pele with zoom and native `<dialog>` Lightbox. |
| [`shader`](./shader/README.md) | `canvas` | Interactive ShaderToy-style WebGPU (WGSL) fragment shader canvas. |
| [`typst`](./typst/README.md) | `math`, `svg` | Browser-side Typst math and full Typst markup SVG rendering via WASM. |

## Usage

Add any package from this workspace to your project's `Notist.toml`:

```toml
[package]
name = "my-docs"

[dependencies]
grammar = { git = "https://github.com/AzurIce/notist-components" }
katex   = { git = "https://github.com/AzurIce/notist-components" }
mermaid = { git = "https://github.com/AzurIce/notist-components" }
pele    = { git = "https://github.com/AzurIce/notist-components" }
shader  = { git = "https://github.com/AzurIce/notist-components" }
typst   = { git = "https://github.com/AzurIce/notist-components" }
```

Notist automatically discovers each member package by name from this workspace and pins the commit in `Notist.lock`.

Import and call components in Markdown (`.md`) or `.not` modules:

```markdown
#import "pele" as pele
#import "katex" as katex

#pele.diagram("flowchart LR; Source --> Item")

#katex.math<Block>(r#"\sum_{i=1}^{n} i = \frac{n(n+1)}{2}"#)
```

To replace built-in `$...$` math with KaTeX or Typst, configure `[[extensions]]` in your `Notist.toml`:

```toml
[[extensions]]
kind = "replace"
imports = { katex = "katex" }
from = "notist.math"
to = "katex.math"
```
