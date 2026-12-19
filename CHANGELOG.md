# Changelog

## 0.6.0 — 2026-09-02

### Added
- PDF optimisation rewrites embedded images in place: downscaled to the panel, greyscale, encoded as the smaller of measured-quality JPEG or JPEG 2000.
- PDF optimisation keeps the text layer, searchability and structure.
- PDF optimisation requires the optional `pikepdf` module; without it PDFs are copied unchanged with a note.
- JPEG 2000 rates are validated visually on 1940s book scans; rate 20 reads identically to the source.

### Changed
- Plain scanned PDFs shrink by 40–76 %; a mixed 15-file corpus averages about −14 %.
- Archive.org MRC files (JBIG2 text mask over JPX background) are left unchanged, as they are already near-optimal.
- Images with masks are never modified, as repainting one MRC layer breaks the page.

## 0.5.1 — 2026-09-02

### Added
- `--only-ext` limits a folder scan to the given extensions.

### Fixed
- Output folders contain every source file: originals that cannot be shrunk are copied in instead of being omitted (previously 110 of 586 books missing).

## 0.5.0 — 2026-09-02

### Added
- `--include-ext` adds extensions that a folder scan skips by default, e.g. `--include-ext txt` for plain-text books.

### Changed
- Output mirrors the source folder structure below the output folder in the CLI and web UI.

### Fixed
- `-o` with `-r` no longer flattens all files into one directory, so same-named files in different sub-folders no longer collide.

## 0.4.6 — 2026-09-02

### Changed
- Folders containing `metadata.db` (Calibre libraries) are skipped with an explanation in the CLI, the web UI and nested scans.
- Books in Calibre libraries are handled by the Calibre plugin or exported first via Save to disk.

## 0.4.5 — 2026-09-02

### Added
- Toolbar button shows the teal EO icon from the web UI instead of bare text.
- Build refuses to package the plugin without the icon.

## 0.4.4 — 2026-09-02

### Added
- Plugin saves the original as `ORIGINAL_EPUB` before replacing a same-format file, restorable from the book's format list.
- Original is saved only on the first run, so a second run cannot overwrite it with an optimised copy.

### Changed
- Plugin is verified in Calibre 9.14: the button runs, the job completes and the summary appears.

## 0.4.3 — 2026-09-02

### Added
- Test that pins the `Dispatcher` wrapping of the completion callback.

### Fixed
- Toolbar button no longer freezes Calibre: the completion callback runs on the GUI thread via Calibre's `Dispatcher`.
- Book list refreshes the changed rows after a run, so the size column updates.

## 0.4.2 — 2026-09-02

### Added
- Device matrix test (`test_devices.py`) covers all 36 device profiles with EPUB, CBZ and AZW3 optimisation, both quality targets and a pinned quality.
- Device matrix test covers the CBZ, CBT and CB7 comic containers.

### Changed
- Calibre plugin is confirmed to load in Calibre 9.14 on Windows.
- Original image is kept when every re-encode is larger, even if it exceeds the panel size; a test asserts this.

## 0.4.1 — 2026-09-02

### Changed
- AZW3 and MOBI conversion passes the matching Calibre output profile per brand (Kindle, Kobo, PocketBook) instead of a generic panel.
- Remaining German comments are translated.

### Fixed
- CB7 comics are recognised by the comic scanner.
- CB7 works out of the box on Windows 10 and later via the bundled bsdtar (`System32\tar.exe`).
- Per-file notes no longer contain one "no gain" line per unchanged image.
- Unknown `--to` formats are rejected up front with a list of available formats.
- Web server no longer keeps finished jobs in memory indefinitely.

### Removed
- Dead code.

## 0.4.0 — 2026-09-02

### Added
- `test_formats.py` generates a file in every Calibre-writable format; 19 input formats produce an optimised EPUB and all 20 output formats behave correctly.
- PDF to EPUB conversion, including PDFs with text and images.
- Web UI shows errors as a banner and warns when the running server is an older version.

### Changed
- Each image is encoded several times and keeps the lowest quality that looks unchanged on the panel (measured range 45–85).
- Two quality targets replace the presets: *Looks the same* and *Clearly smaller*; `--quality N` still pins a fixed value.
- Size savings: colour comic −94.4 % (was −92.8 %), watercolour plates −58.7 % (was −31.8 %), halftone photo book −21.4 % (was −15.5 %).
- Output is about 7 % smaller than with fixed quality 80, at about 45 % more processing time.
- CBZ output is refused for books with a readable reason.
- TXT, TCR, PDB and TXTZ output reports that all images are discarded instead of a 100 % saving.

### Fixed
- Choose folder and Choose files open the system dialog; a stale server from an earlier version previously returned 404.

### Removed
- The four compression presets.

## 0.3.2 — 2026-09-02

### Added
- Choose folder and Choose files buttons open the operating system's file dialog.

### Changed
- Button next to the path field is renamed from "Open" to "Show".

### Fixed
- "Open folder" after a run reports a missing folder instead of reporting success.

## 0.3.1 — 2026-09-02

### Fixed
- Recursive runs skip output folders, including one set with `--out-dir`, so earlier results are not optimised again.

## 0.3.0 — 2026-09-02

### Added
- 36 device profiles across 8 brands: Kindle, Kobo, PocketBook, Onyx Boox, Tolino, Nook, reMarkable and generic 6", 7", 8" and 10.3" fallbacks.
- Compression presets Maximum quality, Balanced, Small and Smallest, based on measurements, each stating its cost; manual control remains.
- `--list-devices` and `--list-presets` print available options with measured numbers.
- Four-step web UI: input, device, compression, output format, then one Go button.

### Changed
- Interface, CLI, messages and source code are in English.
- Web UI uses a light theme by default and follows the system dark mode.
- Quality above 85 grows files with no visible gain on e-ink; below 60 fine halftone artwork degrades first.
- `--device` replaces `--profile`; `--profile` still works.
- Output folder is named `optimized` instead of `optimiert`.

## 0.2.0 — 2026-09-02

### Added
- Format conversion via Calibre: 20 output formats (including EPUB, KEPUB, AZW3, MOBI, PDF, FB2, DOCX) from 49 input formats.
- EPUB, KEPUB and CBZ optimisation works without Calibre.
- KEPUB output uses Kobo spans and is written as `.kepub.epub`.
- Local web UI at `http://127.0.0.1:8756` for folders or files, device and format choice, with per-file progress; starts via `python -m ebook_optimizer.web` or `start-web.bat`.
- Webtoon long strips are constrained by width only, so an 800×3403 strip keeps its proportions.
- CLI and web UI report whether Calibre is found and which formats work without it.
- `test_calibre_stub.py` runs the plugin against stand-in Calibre APIs with real EPUB and CBZ files.

### Changed
- Comics are optimised before Calibre conversion, so Calibre no longer shrinks pages to screen height.
- Processing is about four times faster: reduced-size JPEG decoding, probe-gated PNG encoding, multi-core page processing.
- A 54 MB, 24-page comic takes 0.97 s instead of 4.04 s, with 5.8 % smaller output.
- Progressive JPEG is the default (about 6 % smaller); `--no-progressive` restores baseline JPEG for old devices.
- Folder scans skip plain text, HTML and Markdown files.
- `--in-place` numbers backups instead of overwriting an existing `.bak`.
- `verify.py` no longer requires `lxml`.

### Fixed
- Files are never written larger than the source, including when the image format changes.
- Images whose file name occurs in several folders are optimised but not renamed, keeping references intact.
- Growing files are reported with a correct sign instead of `--0.1%`.

## 0.1.0 — 2026-09-02

### Added
- EPUB and comic archive optimisation for e-ink readers.
- Images are downscaled to the target panel, never upscaled; landscape double-page spreads fit along their long edge.
- Greyscale conversion with optional quantisation to 16 grey levels.
- Removal of embedded fonts, their `@font-face` rules and matching OPF manifest entries.
- PNG, GIF and WebP conversion to JPEG with references updated across OPF, XHTML and CSS.
- CBZ, CBR and CBT input, written as CBZ with natural page order, preserved `ComicInfo.xml` and optional right-to-left reading.
- Transparent images, animated GIFs and corrupt images are skipped unchanged.
- Device profiles for PocketBook Verse Pro and Verse, Kobo Clara BW and Clara Colour, and a generic 6-inch 300 ppi panel.
- Calibre plugin and standalone CLI.
