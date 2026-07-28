# Flashdown ⚡ — PDF to Markdown Converter

**Convert PDF, DOCX & TXT to clean Markdown (.md) instantly in your browser. No upload, no signup, private by design.**

Flashdown runs entirely client-side using JavaScript. Your files never leave your machine — there is no server, no upload, and no data retention. Works offline after the page loads.

## Features

- **PDF to Markdown** — extracts text layer via PDF.js, preserves headings, lists, layout
- **DOCX to Markdown** — reads Word XML structure via Mammoth.js, preserves formatting
- **TXT to .md** — cleans spacing and line breaks into proper Markdown
- **100% browser-based** — no backend, no upload, no privacy trade-offs
- **Works offline** — once loaded, disconnect from the internet and keep converting
- **Free, no limits** — no signup, no conversion caps, no watermarks

## Usage

1. Open https://flashdown.co.in
2. Drop a PDF, DOCX, or TXT file (or click to browse)
3. Copy the Markdown output or download the .md file

## Technical Stack

- [PDF.js](https://mozilla.github.io/pdf.js/) — PDF text layer extraction
- [Mammoth.js](https://github.com/mwilliamson/mammoth.js/) — DOCX parsing
- [Turndown](https://github.com/mixmark-io/turndown) — HTML to Markdown conversion
- [Marked](https://marked.js.org/) — Markdown preview rendering
- Vanilla JavaScript, no framework

## Limitations

- Scanned/image-only PDFs (no text layer) not supported yet — OCR is planned
- Complex multi-column layouts may produce imperfect results
- First load requires ~3MB PDF.js download; subsequent loads are cached

## License

MIT
