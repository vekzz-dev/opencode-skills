---
name: typst
description: "Trigger: Typst, typst, .typ, documento académico, artículo, tesis, apuntes, guías, ensayos. Create compile-safe Typst academic documents."
license: MIT
metadata:
  author: "vekzz-dev"
  version: "1.0"
---
# Skill: Typst Academic Documents

## Activation Contract

Load when creating, editing, or fixing `.typ` files for academic documents (articles, theses, essays, notes, guides) or when diagnosing `typst compile` errors.

## Hard Rules

1. **Set Spanish explicitly**: `#set text(lang: "es")` at the top of the document. Language drives hyphenation, smart quotes, accessibility, and label conventions.
2. **Global styling uses `#set` and `#show` rules** placed before the content they affect; there is no preamble or package order.
3. **Separate paragraphs with blank lines** — never with `\`. A trailing `\` is a manual line break, and `\\` is not a paragraph separator.
4. **Use straight `"text"` for quotes.** Typst produces language-aware smart quotes automatically via `smartquote`; disable per document with `#set smartquote(enabled: false)` only when literal quotes are required.
5. **Always pass file paths relative to the Typst project root WITH their extension** for images (`#image("figures/plot.png")`); the Typst project root is the folder containing `main.typ`. Typst does not resolve omitted extensions.
6. **Always provide a working compilation command**: `typst compile typst-<name>/main.typ <name>.pdf` (run from the project root).
7. **Default fonts are Lora (serif) + Lato (sans)**: `#set text(font: "Lora")` for body text and `#show heading: set text(font: "Lato")` (or `#text(font: "Lato")[...]`) for sans elements. Typst does not embed these fonts; verify with `typst fonts`. If they are missing, add the font directory with `--font-path fonts/` (or `TYPST_FONT_PATHS`), or fall back to `Libertinus Serif` (embedded in the Typst CLI; an unknown family warns with `warning: unknown font family` and falls back instead of failing).
8. **Pin community packages**: `#import "@preview/name:version": *`. Never import `@preview` packages without a version.
9. **Prefer `#let` and `#show` over command redefinition.** Define custom helpers with `#let`, restyle elements with `#show`, and use `#(...)` for expression blocks.
10. **Math uses `$...$`**. Inline math has no inner spaces (`$x^2$`); display math has spaces (`$ x^2 $`).
11. **Ask the output name before creating files.** If the request does not already specify it, ask the user how the generated files should be named (`<name>`) before writing anything, offering a default name related to the project (derived from the document title or project folder). If the user accepts the default or gives no preference, use that default. Put the compiled PDF at the project root as `<name>.pdf` and every Typst source or asset file inside `typst-<name>/`.

## File Layout

The compiled PDF lives at the project root; all Typst sources and assets live in the `typst-<name>/` folder:

```text
<project-root>/
├── <name>.pdf
└── typst-<name>/
    ├── main.typ
    ├── refs.bib
    └── figures/...
```

Image and include paths inside `main.typ` stay relative to `typst-<name>/` (for example `#image("figures/plot.png")` with the file at `typst-<name>/figures/plot.png`).

## Decision Gates

Typst has no document classes; select the setup via `#set` rules and structure.

| Document type | Setup | Structure |
|---|---|---|
| Article, essay, apuntes | `#set page(paper: "us-letter", margin: 2.5cm)` + `#set par(justify: true)` | Single `main.typ`; `= Section` headings |
| Large article, report, guía | Same + `#set heading(numbering: "1.")` + `#outline()` | `main.typ` skeleton + `#include "sections/intro.typ"` |
| Thesis (tesis) | Same + `#set document(title: ..., author: ...)` + numbered headings + `#outline()` | `main.typ` + `#include` per chapter |
| Presentation | Community slides package (`@preview/polylux:<version>` or `@preview/touying:<version>`); check Typst Universe for current version + `#set text(font: "Lato")` (sans-default) | Template file + slide markup |

## Execution Steps

1. **Ask the output name**: if the user did not specify it, ask how the generated files should be named (`<name>`), offering a default related to the project (document title or project folder). If the user accepts the default or does not choose, use it. Create `typst-<name>/` for sources and assets, and write the final PDF at the project root as `<name>.pdf`.
2. **Identify document type** from the request, then select setup via the Decision Gates.
3. **Build the top of `typst-<name>/main.typ` in this order**: `#set document(...)` → `#set page(...)` → `#set text(lang: "es", font: "Lora", size: 12pt)` → `#show heading: set text(font: "Lato")` → `#set par(justify: true)` → `#set heading(numbering: "1.")` → `#set math.equation(numbering: "(1)")` → remaining `#show` rules → content.
4. **Fonts**: run `typst fonts` and confirm `Lora` and `Lato` appear. If they are not installed system-wide, pass `--font-path typst-<name>/fonts/` to the compile command (or set `TYPST_FONT_PATHS`) with the `.ttf`/`.otf` files in that directory. If the fonts are unavailable entirely, replace `#set text(font: "Lora")` with `#set text(font: "Libertinus Serif")` and remove the Lato `#show` rule — the document compiles without other changes.
5. **Structure**: `typst-<name>/main.typ` is a skeleton. Use `#include "sections/intro.typ"` for sections. Define reusable helpers with `#let` and restyle elements with `#show heading: set text(...)` instead of redefining commands.
6. **Citations**: `#bibliography("refs.bib", style: "apa")` at the end (accepts BibTeX `.bib` or Hayagriva `.yml`). Cite in text with `@key`.
7. **Labels and references**: attach labels after the element (`= Introduction <sec:intro>`) and reference them with `@sec:intro`.
8. **Figures and tables**: `#figure(image("figures/plot.png"), caption: [Caption]) <fig:plot>`; `#table(columns: 3, [...] , [...], [...])`. Use `table.hline()` for rules instead of `booktabs`.
9. **Compilation command** (run from the project root): `typst compile typst-<name>/main.typ <name>.pdf` (add `--font-path typst-<name>/fonts/` if custom fonts are used). Use `typst watch typst-<name>/main.typ <name>.pdf` for live preview. Typst resolves references and bibliography automatically in a single pass.
10. **Existing projects**: read existing `.typ` files, `typst.toml`, templates, and `#import` lines first — match their conventions instead of overriding them.

## Common Errors & Diagnosis

| Error | Likely cause | Fix |
|---|---|---|
| `error: unknown variable: foo` | Typo, missing `#let`, or missing `#` before a function call | Define with `#let` or prefix the call with `#` |
| `warning: unknown font family: X` (e.g. `lora`, `lato`) | Font not installed or not passed to the compiler; Typst falls back to a default | Run `typst fonts`; add `--font-path <dir>` or explicitly use Libertinus Serif |
| `error: file not found (searched at ...)` | Wrong path, or image path omitted its extension | Use a path relative to `typst-<name>/` with extension: `figures/plot.png` |
| `error: label \`<x>\` does not exist in the document` | Missing `<x>` or typo in `@x` | Attach `<x>` after the target element (e.g. after a heading) |
| `error: label \`<x>\` occurs multiple times in the document` | Duplicate `<x>` (reported when referenced) | Rename one label |
| `error: expected ...` / `unexpected argument` | Wrong function signature or extra positional content | Check the function reference; pass named arguments where defined |
| `error: package not found (searched for @preview/name:version)` | Wrong package name or version | Use `#import "@preview/name:version": *` with a version from Typst Universe |
| **PDF not produced, no `.log` file** | Typst reports diagnostics on stderr instead of a `.log` file | Read the stderr output directly; run `typst compile typst-<name>/main.typ <name>.pdf` to see full diagnostics |

## Output Contract

Return: the `<name>.pdf` path at the project root, created/modified files inside `typst-<name>/`, the compilation command, and key structural decisions. If fixing errors, include the root cause from stderr diagnostics and which fix was applied.

## Resources

- [Typst documentation](https://typst.app/docs/)
- [Typst Universe (packages and templates)](https://typst.app/universe/)
- [Typst CLI reference](https://typst.app/docs/reference/cli/)
