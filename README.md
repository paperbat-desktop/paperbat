<p align="center"><img src="docs/logo.png" alt="Paperbat" width="104"></p>

<h1 align="center">Paperbat</h1>

<p align="center"><b>Your PDFs, on your machine. Nothing leaves it.</b><br>A free, offline PDF editor, 46-command CLI, and 44-tool MCP server built in pure Rust.</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#see-it">See it</a> ·
  <a href="#whats-inside">What's inside</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#security-and-privacy">Security</a> ·
  <a href="#cli-and-mcp">CLI &amp; MCP</a>
</p>

<p align="center">
  <img src="docs/images/paperbat-home.png" alt="Paperbat home screen showing pinned tools, offline templates, and recent PDFs" width="100%">
</p>

> [!WARNING]
> Your documents stay strictly on your machine with no accounts, no uploads, and no telemetry. Windows binaries are currently unsigned while SignPath Foundation open-source code signing is under review (see [SmartScreen and antivirus warnings](#smartscreen-and-antivirus-warnings)).

<details>
<summary><b>Table of contents</b></summary>

- [Why Paperbat](#why-paperbat)
- [See it](#see-it)
- [Install](#install)
- [SmartScreen and antivirus warnings](#smartscreen-and-antivirus-warnings)
- [What's inside](#whats-inside)
- [CLI and MCP](#cli-and-mcp)
- [Benchmarks](#benchmarks)
- [Security and privacy](#security-and-privacy)
- [License](#license)

</details>

## Why Paperbat

<p align="center"><b>7.23 MB</b> Windows installer · <b>38</b> desktop tools · <b>46</b> CLI commands · <b>44</b> MCP tools · <b>21</b> languages · <b>0</b> telemetry</p>

<table>
<tr>
<td width="33%" valign="top"><b>Real editing</b><br>Click existing text or images to change wording, font, weight, color, size, or position inside the real PDF content stream. Full Undo/Redo, Find &amp; Replace, and <code>Ctrl+V</code> image paste.</td>
<td width="33%" valign="top"><b>100% offline</b><br>Local OCR, PKCS#12 <code>.p12</code>/<code>.pfx</code> signing, AES-256 encryption with configurable permissions, true content-stream redaction, and Word/Markdown/HTML exports with no cloud uploads.</td>
<td width="33%" valign="top"><b>Offline OCR &amp; Arabic script</b><br>Compact Glyphless Type0 searchable text layer powered by Tesseract, Windows OCR, built-in <code>ocrs</code>/<code>rten</code>, and an optional in-app SHA-256-verified Arabic-script PP-OCRv5 model pack.</td>
</tr>
<tr>
<td width="33%" valign="top"><b>Tiny &amp; fast</b><br><code>#![forbid(unsafe_code)]</code> Tauri 2 + Leptos WASM desktop app with a sliding render window for large PDFs. No Electron, no Node.js, no TypeScript, and no PDFium DLLs.</td>
<td width="33%" valign="top"><b>21 languages &amp; full RTL</b><br>Arabic, Persian, Kurdish Sorani, and Kurmanji with pure-Rust OpenType <code>GSUB</code> shaping, mirrored RTL layouts, and all 8 built-in templates localized.</td>
<td width="33%" valign="top"><b>Built for scripts &amp; AI agents</b><br>A 46-command CLI and a 44-tool stdio MCP server sharing the exact same Rust core, with <code>--read-root</code>, <code>--write-root</code>, and <code>--read-only</code> sandboxing.</td>
</tr>
</table>

## See it

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/paperbat-studio.png" alt="Paperbat document studio with a rendered PDF page and live print preflight panel"><br><sub><b>Document Studio</b> · Continuous scrolling, comments panel, quick actions, and live print preflight.</sub></td>
<td width="50%" valign="top"><img src="docs/images/paperbat-organize.png" alt="Organize Pages grid with multi-selected pages and bulk actions"><br><sub><b>Organize Pages</b> · Pointer drag reorder, 15-item right-click menu, multi-select, and bulk actions.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/paperbat-alltools-light.png" alt="Light theme showing the searchable All Tools directory with pin toggles"><br><sub><b>All Tools (Light theme)</b> · Searchable 38-tool directory with pin buttons for Home.</sub></td>
<td width="50%" valign="top"><img src="docs/images/paperbat-settings.png" alt="Paperbat 4-tab settings modal showing theme, tray, and language options"><br><sub><b>Settings</b> · System/Dark/Light themes, system tray toggles, viewer/print defaults, and 21 languages.</sub></td>
</tr>
</table>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Paperbat-x64.7z](../../releases) | Run installer → launch Paperbat |
| **Linux x64** | [Paperbat-Linux-x64.run](../../releases) | `chmod +x` → run installer |

## SmartScreen and antivirus warnings

Because Paperbat Windows executables are not code-signed yet (our application to the SignPath Foundation for free open-source code signing is under review), Windows SmartScreen or strict heuristic scanners may occasionally show an "Unknown publisher" warning on new releases.

To confirm a download is genuine:

- Check its SHA-256 hash against the matching `SHA256SUMS.txt` on the GitHub Releases page.
- All source code and build configuration live openly in this repository under the MIT license.

## What's inside

### 38 desktop tools

| Group | Included tools |
| :--- | :--- |
| Editing and markup | Edit PDF text and images in place, Find &amp; Replace, Add Text, Sticky Notes, Highlights, Freehand Draw, Stamps, Diagonal Watermarks, Insert Image (plus `Ctrl+V` paste) |
| Create and convert | Export to Word (`.docx`), Markdown (`.md`), HTML (`.html`), PNG/JPEG, Plain Text, Images to PDF, Scan to PDF (Windows WIA / Linux SANE), Offline OCR (with in-app Arabic-script PP-OCRv5 download), 8 localized built-in templates |
| Organize pages | Organize Pages Grid (pointer drag reorder, 15-item right-click menu, Reverse All/Selected, Move Selected to Page, range selection, rotate, duplicate, delete, extract), Combine/Merge (preserving outlines, forms, named destinations, and metadata), Split, Split by Bookmarks, Burst, Compress (`light`, `balanced`, `extreme`), Crop margins, Insert blank page, Multi-file Insert pages from PDF/Word/image, Headers/Footers/Bates numbering |
| Sign and protect | Draw/Type Signature Studio (`/SMask`), Photo signature cutout, PKCS#12 `.p12`/`.pfx` certificate signing and verification, AcroForm filler, AES-256 protect (with configurable permissions), Unlock, true content-stream Redaction, Sanitize metadata |
| Review and inspect | Visual Compare (pixel diff + text diff), Print Preflight (`0` to `100` score), Print Studio (Current View vector crop, 400/600 DPI), Bookmarks viewer, Comments review panel, PDF Spaces cross-file search, Quick extractive summary |

<details>
<summary><b>Keyboard shortcuts and languages</b></summary>

Paperbat stays close to standard Acrobat shortcuts so your muscle memory carries straight over.

| Shortcut | Action | Shortcut | Action |
| :--- | :--- | :--- | :--- |
| `Ctrl+K` | Command palette | `Ctrl+,` / `Cmd+,` | Open Settings |
| `Ctrl+O` | Open PDF | `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / Save As | `Ctrl+F` | Search document |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom in / out / Fit | `Ctrl+Shift+Plus` / `Minus` | Rotate CW / CCW |
| `V` / `H` | Select / Hand pan | `T` / `U` / `S` / `D` | Text / Highlight / Note / Draw |
| `←` / `→` or `PgUp` / `PgDn` | Previous / Next page | `Home` / `End` | First / Last page |
| `Ctrl+V` / `Cmd+V` | Paste image onto page | `Ctrl+W` / `?` | Close tab / Shortcuts sheet |

The interface runs in **21 languages** (`en`, `fr`, `es`, `de`, `id`, `pt`, `it`, `nl`, `pl`, `ru`, `uk`, `tr`, `vi`, `ja`, `ko`, `zh`, `hi`, `ar`, `fa`, `ckb`, `kmr`) loaded lazily from flat JSON packs, with full RTL layout for Arabic, Persian, and Kurdish Sorani plus custom `.json` pack import.

</details>

## CLI and MCP

<details>
<summary><b>46 CLI subcommands and PDF encryption permissions</b></summary>

```sh
paperbat sample -o demo.pdf --pages 10
paperbat inspect demo.pdf --json
paperbat text demo.pdf --pages "1-3, 5"
paperbat search demo.pdf "invoice"
paperbat preflight demo.pdf --json
paperbat summary demo.pdf --max-points 5
paperbat ocr scan.pdf -o searchable.pdf --lang auto --dpi 300
paperbat ocr --status
paperbat export-docx demo.pdf -o demo.docx
paperbat export-md demo.pdf -o demo.md
paperbat export-html demo.pdf -o demo.html
paperbat to-images demo.pdf -o ./pages --dpi 150
paperbat from-images -o album.pdf a.png b.jpg
paperbat merge -o combined.pdf a.pdf b.pdf
paperbat split demo.pdf --pages "1-2, 5" -o subset.pdf
paperbat split-bookmarks demo.pdf -o ./chapters --max-depth 1
paperbat burst demo.pdf --pages-per-chunk 2 -o ./chunks
paperbat rotate demo.pdf --degrees 90 -o rotated.pdf
paperbat compress heavy.pdf -o small.pdf --preset balanced
paperbat crop demo.pdf --top 0.05 --bottom 0.05 -o cropped.pdf
paperbat bates demo.pdf --prefix "EXH-" --page-numbers -o bates.pdf
paperbat watermark demo.pdf -t "CONFIDENTIAL" -o marked.pdf
paperbat sign demo.pdf --signature sig.png -o signed.pdf
paperbat cut-signature photo.jpg -o sig.png
paperbat create-id --name "Alex Rivera" -o id.p12 -p pass
paperbat sign-cert demo.pdf --id id.p12 -p pass -o cert-signed.pdf
paperbat signatures cert-signed.pdf --json
paperbat insert-blank demo.pdf --after 1 -o plus.pdf
paperbat insert-file demo.pdf --file add.docx --after 1 -o merged.pdf
paperbat insert-image demo.pdf --image logo.png -o img.pdf
paperbat protect input.pdf --password "secret" -o protected.pdf --no-print --no-copy
paperbat unlock locked.pdf -p secret -o unlocked.pdf
paperbat sanitize demo.pdf -o clean.pdf
paperbat compare v1.pdf v2.pdf --page 1 --diff-output diff.png
paperbat bookmarks demo.pdf --json
paperbat forms demo.pdf --json
paperbat fill-forms form.pdf --field Name=Alice -o filled.pdf
paperbat word-to-pdf report.docx -o report.pdf
paperbat template --kind invoice --lang ar -o invoice.pdf
paperbat redact demo.pdf --page 1 --rect 0.1,0.1,0.3,0.05 -o redacted.pdf
paperbat stamp demo.pdf --label APPROVED -o stamped.pdf
paperbat reverse-pages demo.pdf -o reversed.pdf
paperbat move-pages demo.pdf --pages 5 --to 1 -o moved.pdf
paperbat comment demo.pdf --text "Check this" -o commented.pdf
paperbat highlight demo.pdf --rect 0.1,0.2,0.5,0.03 -o highlighted.pdf
paperbat add-text demo.pdf --text "Reviewed" -o annotated.pdf
paperbat mcp
```

The `protect` command accepts `--no-print`, `--no-copy`, `--no-modify`, `--no-annotate`, `--no-fill-forms`, `--no-assemble`, and `--no-high-quality-print`. Omitting these flags keeps the permissive defaults. PDF permission flags are advisory and depend on viewer enforcement; they are not DRM.

</details>

<details>
<summary><b>44 MCP tools and AI agent setup</b></summary>

The MCP server is opt-in, opens no network ports, and talks only over stdin/stdout while your agent is running.

| Group | Tools |
| :--- | :--- |
| Read and inspect | `pdf_inspect` `pdf_extract_text` `pdf_render_page` `pdf_bookmarks` `pdf_summary` `pdf_preflight` `pdf_compare` `pdf_signatures` `pdf_search` |
| Organize and edit | `pdf_merge` `pdf_split` `pdf_split_bookmarks` `pdf_burst` `pdf_compress` `pdf_crop` `pdf_bates` `pdf_insert_blank` `pdf_insert_image` `pdf_insert_file` `pdf_rotate` `pdf_reverse_pages` `pdf_move_pages` |
| Annotate | `pdf_comment` `pdf_highlight` `pdf_add_text` `pdf_stamp` `pdf_watermark` `pdf_redact` |
| Sign and secure | `pdf_sign` `pdf_cut_signature` `pdf_sign_cert` `pdf_protect` `pdf_unlock` |
| Forms, OCR, privacy | `pdf_list_forms` `pdf_fill_forms` `pdf_sanitize` `pdf_ocr` |
| Create and export | `pdf_from_images` `pdf_word_to_pdf` `pdf_template` `pdf_export_docx` `pdf_export_md` `pdf_export_html` `pdf_to_images` |

Claude Code:

```sh
claude mcp add --scope user paperbat -- /path/to/paperbat-cli.exe mcp --read-root /path/to/pdfs --write-root /path/to/pdfs/out
```

Claude Desktop, Cursor, Codex, or other stdio MCP clients:

```json
{
  "mcpServers": {
    "paperbat": {
      "command": "/path/to/paperbat-cli.exe",
      "args": ["mcp", "--read-root", "/path/to/pdfs", "--write-root", "/path/to/pdfs/out"]
    }
  }
}
```

| Flag | Default | What it does |
| :--- | :---: | :--- |
| `--read-root <DIR>` | optional, repeatable | Locks every input read inside allowed folders (blocks `..` and symlink escapes) |
| `--write-root <DIR>` | optional, repeatable | Locks every output write inside allowed folders |
| `--read-only` | `false` | Hides and blocks mutating tools (allows inspection and text-only OCR) |
| `--max-file-mb <N>` | `100` | Rejects oversized input files before loading them into memory |

</details>

## Benchmarks

<p align="center">
  <img src="docs/speed.gif" width="760" alt="Benchmark chart of Paperbat CLI operations">
</p>

End-to-end CLI runs (process startup, PDF parse, and writing output), median of 3 runs after warm-up on Windows 11 x64.

| Operation | Median time | Details |
| :--- | :---: | :--- |
| Extractive summary (10 pages) | 14.6 ms | Local TF scoring, no API keys |
| Export 10 pages to Markdown | 15.9 ms | Clean page-headed `.md` output |
| Inspect and preflight (10 pages) | 16.5 ms | Checks fonts, image DPI, encryption, 0 to 100 score |
| Export 10 pages to Word (`.docx`) | 17.3 ms | Pure-Rust OOXML zip builder |
| Render page to 150 DPI PNG | 34.6 ms | Pure-Rust `hayro` CPU rasterizer |

<details>
<summary><b>All benchmark rows and package sizes</b></summary>

| Item | Size or time | Details |
| :--- | :---: | :--- |
| Windows NSIS installer | 7.23 MB | Includes `.pdf` association, tray, 21 languages, opt-in updater |
| Windows MSI installer | 9.38 MB | Standard Windows Installer package |
| Windows portable desktop | 17.88 MB | Single `.exe`, runs from any folder or USB drive |
| Windows CLI + MCP server | 12.37 MB | Includes optional pure-Rust `ocrs`/`rten` OCR engine |
| Linux AppImage (Ubuntu 22.04+) | 86.32 MB | `GLIBC 2.35` compatible, `.zsync` delta updates, on AppImageHub |
| Linux `.deb` package | 10.18 MB | Debian and Ubuntu package |
| Linux CLI + MCP server | 6.23 MB | Standalone `x86_64` tarball with offline OCR |
| Compress / AES-256 encrypt (10 pages) | 18.4 / 20.6 ms | Image downsampling and PDF 2.0 AES-256 |
| Merge 15 pages (10 + 5 PDFs) | 22.1 ms | Keeps page tree, outlines, forms, and metadata intact |

</details>

## Security and privacy

People open tax returns, contracts, IDs, and medical forms in PDF editors, so Paperbat keeps everything local by default.

- **Memory safety:** `crates/pdf-core`, `apps/cli`, and `apps/desktop/src-tauri` all compile with `#![forbid(unsafe_code)]`, with zero C/C++ PDFium or Poppler libraries.
- **Hardened builds and loading:** Release builds enable `overflow-checks`, fat LTO, stripping, `panic = "abort"`, and `--remap-path-prefix`. Shared PDF reads are capped at `512 MiB` so malformed oversized files fail cleanly.
- **Offline CSP and safe saves:** The WebView enforces `connect-src 'self' ipc: http://ipc.localhost`. Saves are atomic (temp file then rename), session temp folders clear on exit, and the opt-in updater checks `SHA256SUMS.txt` strictly against `github.com/TargetZero1/paperbat`.

## License

MIT. See LICENSE. Not affiliated with Adobe Inc. Adobe and Acrobat are registered trademarks of Adobe Inc.
