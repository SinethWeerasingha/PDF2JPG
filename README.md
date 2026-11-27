# PDF → JPG

A browser-only PDF to JPG converter. Drop in one PDF or a whole pile of them and get one JPG per page — no uploads, no server, no accounts. Everything runs locally in your browser.

**Live:** https://sinethweerasingha.github.io/PDF2JPG/

---

## What it does

- **Single or bulk** — convert one PDF or up to 50 at once (dropped or picked).
- **Per-file progress** — files are converted one after another; a bad or password-protected PDF is marked failed and the rest carry on.
- **Stop after this file** — pause a bulk run mid-way and resume later.
- **Adjustable output** — 72 / 150 / 300 dpi and a JPG quality slider (50–100).
- **Thumbnails** — preview every page inline before downloading.
- **Flexible downloads**
  - individual page JPG
  - per-file ZIP (that PDF's pages)
  - bulk ZIP, with a tick box to choose the layout:
    - **unchecked** — one folder per PDF inside the ZIP
    - **checked** — *Single folder for all*: every JPG flat in the ZIP root, prefixed with the PDF's folder name so nothing collides

Nothing is ever uploaded. Files are read with the File API, rendered on a `<canvas>`, encoded to JPG with `canvas.toBlob`, and packaged client-side with JSZip.

---

## Tech stack

| Layer | What | Why |
|---|---|---|
| **PDF rendering** | [PDF.js](https://mozilla.github.io/pdf.js/) 3.11 (via cdnjs) | Renders each PDF page to a `<canvas>` in the browser. Mozilla's engine, used by Firefox's built-in PDF viewer. |
| **Image encoding** | Native Canvas API — `canvas.toBlob('image/jpeg', q)` | No library needed; the browser already encodes JPEG at any quality. |
| **ZIP packaging** | [JSZip](https://stuk.github.io/jszip/) 3.10 (via cdnjs) | Builds per-file and bulk ZIPs entirely in memory, no server round-trip. |
| **UI** | Vanilla HTML + CSS + JavaScript (single `index.html`) | Zero build step, zero framework. The whole app is one file you can read top to bottom. |
| **Fonts** | Bricolage Grotesque (Google Fonts) | Typography only — page works fine if the font fails to load. |
| **Hosting** | GitHub Pages | Static files only — which is all this app needs. Free, HTTPS, global CDN. |

No backend. No build tools. No dependencies installed locally. The only external requests are the three CDN assets (PDF.js, JSZip, the font).

---

## Project structure
