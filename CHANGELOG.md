# Changelog

## Unreleased

## 1.3.5

- Update non-major dependencies (#33)
- Update dependency typescript-eslint to v8.76.0 (#32)
- Updated dependencies: dompurify 3.5.1 → 3.5.2, katex 0.19.1 → 0.19.2

## 1.3.4

- Update non-major dependencies (#27)
- Update pnpm to v12.29.0 (#30)
- Update dependency typescript-eslint to v8.75.0 (#29)
- Update pnpm to v12.26.0 (#28)
- Update pnpm to v12.23.0 (#26)
- Update dependency typescript-eslint to v8.74.0 (#24)
- Updated dependencies: @asciidoctor/core 4.3.0 → 4.4.0, dompurify 3.5.0 → 3.5.1, highlight.js 11.12.0 → 11.13.0, mermaid 12.4.0 → 12.4.1

## 1.3.3

- Update non-major dependencies (#23)
- Updated dependencies: brotli 2.1.0 → 2.2.0, mermaid 12.3.0 → 12.4.0

## 1.3.2

- Release notes now list the updated libraries (Mermaid, PlantUML, DOMPurify and others) by version
- Updates of these libraries, security fixes above all, are released right away instead of with the next weekly release
- Updated dependencies: dompurify 3.4.18 → 3.5.0

## 1.3.1

- Each release now carries the plugin bundle with a signed build provenance, so you can check that it was built by this repository's release workflow

## 1.3.0

- Zoom into a diagram: the new toolbar on each diagram (or a double click) shows it full-size, with wheel or pinch zoom and drag to pan
- Copy a diagram's source or its SVG from the same toolbar
- Diagram titles are numbered like images (*Figure 1.*), following `:figure-caption:`, and a cross reference such as `<<context>>` now jumps to the diagram
- Diagrams accept `width=`, `height=`, `align=` and `role=`, as images do
- `plantuml::file.puml[]` and the other diagram block macros show a placeholder naming the file, instead of the raw line

## 1.2.2

- New cover and screenshots on the plugin page: the cover shows the complete C4 diagram, the screenshots show a sequence and a state diagram, and Graphviz, code and math in the dark theme

## 1.2.1

- Editing no longer makes the preview jump: when you change a diagram above where you are reading, the page keeps its position while the diagram re-renders
- Links inside diagrams (PlantUML `[[url]]`, Graphviz `URL=`) can no longer navigate the preview away; like other external links, they show their target as a tooltip
- Math is rendered only when the document sets `:stem:`, as in Asciidoctor. Text such as `\(x\)` in documents without `:stem:` stays as written
- More robust live updates: a slow or failing render no longer overwrites a newer one, and memory use stays flat during long editing sessions

## 1.2.0

- Requires Orca 1.4.246 or newer. The plugin page in the Orca directory no longer shows a note about the manifest

## 1.1.4

- Updated PlantUML libraries: ArchiMate, C4 and DomainStory
- The README links to the plugin's page in the Orca directory

## 1.1.3

- New name: **AsciiDoc Preview – PlantUML, Mermaid & Graphviz**. The plugin id is unchanged, so existing installs update normally
- Smaller install (about 3 MiB less): the PlantUML library sources are no longer part of the plugin. The preview itself is unchanged
- Meets the Orca plugin directory's rules: no archive files in the plugin

## 1.1.2

- About 1 MiB smaller (5.97 MiB instead of 6.96 MiB): the embedded libraries use a more compact text encoding
- The README shows a copyable Git URL for the newest release

## 1.1.1

- New name: **AsciiDoc Preview – Diagrams, Code & Math**. The plugin id is unchanged, so existing installs update normally
- The cover lists all formats: PlantUML, Mermaid, Graphviz, code and math
- Internal: a developer harness (formatting, linting, unit tests and agent guide) and more reliable release automation

## 1.1.0

- Graphviz: `[graphviz]` blocks, with `layout=` (dot, neato, circo, …)
- Syntax highlighting for source blocks (highlight.js, light and dark themes)
- Math with `:stem:`: latexmath and asciimath, inline and as blocks (KaTeX)
- Custom PlantUML stdlib selection for your own builds: `PLANTUML_STDLIB=c4,awslib14`
- Development setup with mise: `mise run setup`, `mise run test`
- The demo document and screenshots show the new formats

## 1.0.0

First release.

- Preview for `.adoc`, `.asciidoc` and `.asc` files, with live updates
- PlantUML via the official JS engine (Smetana layout), with bundled stdlib libraries: C4, ArchiMate, tupadr3, logos, office, azure, kubernetes, k8s, eip and DomainStory
- Mermaid 12
- Light and dark theme, fit-to-width diagrams, error boxes for broken diagrams
- TOC (including a `toc: left/right` sidebar) and in-document links
- Placeholders for `include::` and images the sandbox cannot load
- Sanitized output
