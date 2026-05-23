# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Standalone, single-file web app (`index.html`) for **AUBO Servicios** that generates printable/PDF compliance reports for the IMSS-Bienestar 2026 gardening contract **AM-IB-CSG-0188-2026**. UI is in Spanish. No build system, no package manager, no server — open `index.html` directly in a browser.

The three `.docx` files in the root (`AUBO JARDINERIA-PORTADA-ENTREGA.docx`, `…-PORTADA-FOTOS-233.docx`, `…-REPORTE ACTIVIDADES2026.docx`) are the original Word templates the app reproduces. They are reference artifacts only — code does not read them.

## Running / testing

- Open `index.html` in any modern browser (Chrome/Edge/Firefox/Safari). Requires `DecompressionStream` (Chromium 80+, Firefox 113+, Safari 16.4+).
- No tests, no lint, no CI.
- To verify a change: refresh the page, pick an Entidad + Unidad + Mes from the top bar, click through the four tabs, and exercise the PDF buttons (`PDF Portada`, `PDF Calendario`, `PDF Fotos`, `PDF Completo`).

## Architecture

Everything lives in [index.html](index.html) and is structured into four concatenated regions:

| Lines | Content |
|---|---|
| 7–385 | Inlined **jsPDF 2.5.1** (`window.jspdf`) — do not edit |
| 386–409 | Inlined **html2canvas 1.4.1** (`window.html2canvas`) — do not edit |
| 410–898 | `<style>` block — design tokens at `:root` (`--orange`, `--teal`, `--dark`), slide rules sized in `vw`/`%` against fixed `279×216mm` (landscape) or `216×279mm` (portrait) slides |
| 900–1156 | `<body>` markup: topbar selects, tabs, and the four `.pane` regions (`pane-portada`, `pane-calendario`, `pane-fotos`, `pane-catalogo`) |
| 1157–1639 | Application `<script>` |

### Data flow

- Two **base64 + gzip** payloads are embedded as string constants in the script:
  - `_DB` — array of records `{ E: entidad, C: CLUES, U: unidad médica, P: partida }`
  - `_CAL` — per-CLUES per-month object `{ [CLUES]: { [MES]: { m2, d: [días programados] } } }`
- `decomp(b64)` inflates them via the browser's `DecompressionStream('gzip')`. `init()` runs both decompressions in parallel, then populates the entity select.
- The top-bar selects drive a single `refresh()` that re-renders Slide 1, Slide 2, the calendar table, and the photo pages. There is no framework — DOM is updated by `innerHTML` assignment and a few `st(id, txt)` helpers.

### State / persistence

- **Photos** (`fotosArr.antes / .durante / .despues`): in-memory only, stored as data URLs from `FileReader.readAsDataURL`. Lost on reload.
- **Calendar edits** (`calEdits`): in-memory only, keyed by `CLUES__MES_dDAY`. Lost on reload. `resetCal()` clears them for the current selection.
- **Catálogo de firmantes** (`getCat`/`saveCat`): persisted to `localStorage` under key `aubo_cat`. The only persistent state.

### PDF generation pattern

`pdfPortada`, `pdfCal`, `pdfFotos`, and `pdfAll` follow the same recipe: select the on-screen slide DOM → `html2canvas(el, { scale: 2 })` → `toDataURL('image/jpeg', 0.92)` → `jsPDF.addImage(...)` at the slide's exact mm dimensions. Page formats:

- Portada slides: landscape `279 × 216 mm`
- Calendario: landscape A4 `297 × 210 mm` (with letterboxing to preserve aspect)
- Fotos: portrait `216 × 279 mm`

`pdfAll` concatenates all three into one document, switching page formats with `pdf.addPage([w, h], orientation)`.

### Print path

`printPanes(paneIds)` temporarily adds a `.print-active` class and injects a `@media print` style override so only the selected panes print, then calls `window.print()` and tears the override back down. The buttons that trigger printing carry the `no-print` class so they don't appear on paper.

## Editing conventions

- **Do not reformat the two inlined libraries** (jsPDF, html2canvas). They are minified; editing them by hand is a trap.
- Slide layouts use absolute positioning with `vw`-based font sizes so they scale with the on-screen `.slide` element, which is itself sized in `mm`. When changing layout, verify both the on-screen rendering and the PDF output — html2canvas rasterizes the live DOM, so what you see is what the PDF gets.
- When adding fields that should appear in the report, wire them through `refresh()` and add an `id="…"`-targeted span (use `st(id, txt)` to update). Default placeholder is `'—'`.
- Months are hard-coded uppercase Spanish keys (`MAYO`…`DICIEMBRE`) in `ND` and `periodoFromMes`. The data and the select options must agree on this spelling.
