# EBOOK-OPTIMIZER

E-book and comic optimizer for e-ink readers. Image compression, conversion to 20 formats via Calibre, web UI, CLI and Calibre plugin. Offline. GPL-3.0.

Version 0.6.0 · Windows, Linux, macOS (Python) · GPL-3.0 · active

## Download

https://github.com/eVersor-HN/EBOOK-OPTIMIZER/releases/download/v0.6.0/EBOOK-OPTIMIZER-0.6.0.zip

1. Download the ZIP.
2. Verify the hash (see Verify).
3. Unpack it anywhere.
4. Install Pillow: `pip install pillow`.

From source: `git clone https://github.com/eVersor-HN/EBOOK-OPTIMIZER.git`, then `pip install pillow`.

Updating: unpack the new release over the old folder, or `git pull`. CLI and web UI keep no state; plugin settings live in the Calibre configuration.

## Verify

```
EBOOK-OPTIMIZER-0.6.0.zip
fc17d5237897d7d9de3ee20ecee37d589cdcadd52f1b056973e1e5240a6bf82a
```

```
Windows: Get-FileHash .\EBOOK-OPTIMIZER-0.6.0.zip -Algorithm SHA256
Linux:   sha256sum EBOOK-OPTIMIZER-0.6.0.zip
macOS:   shasum -a 256 EBOOK-OPTIMIZER-0.6.0.zip
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

## Features

### Results

| File | Before | After | Change |
|---|---|---|---|
| Colour comic, 35 pages | 83.0 MB | 4.7 MB | −94.4 % |
| Same volume, greyscale scan | 49.2 MB | 4.7 MB | −90.5 % |
| Illustrated novel, 164 images | 23.7 MB | 19.1 MB | −19.5 % |
| Webtoon long strips | 3.7 MB | 2.1 MB | −43.8 % |
| Illustrated book, 29 colour plates | 1.4 MB | 608 KB | −58.7 % |
| Halftone photo book, 59 images | 1.2 MB | 978 KB | −21.4 % |
| Novel with a cover and no other images | 183 KB | 157 KB | −14.3 % |

Measured on Windows 11, Python 3.13, Pillow 12.2, 8 workers, with public-domain and Creative Commons files. A file that cannot be made smaller is returned unchanged.

### Quality by measurement
- No fixed quality: each image is encoded several times and keeps the lowest quality that meets the target. Required quality ranges from 45 to 85 depending on the image.
- Targets: `identical` (default, budget 0.10 %) — indistinguishable on the device; `smaller` (budget 0.75 %) — slightly softer, much smaller.
- Budget: share of pixels allowed to differ by two or more grey levels after reduction to the 16 levels of an e-ink panel.
- Cost: about three extra JPEG encodes per image (35-page comic: 2.3 s instead of 1.6 s); result about 7 % smaller than fixed quality 80.
- `--quality N` sets a fixed quality and turns the measurement off.

### Image pipeline
- Images fitted to the panel of the target device (1072×1448 on PocketBook Verse Pro), never upscaled. Double-page spreads are fitted along their long edge.
- Long strips (taller than twice the screen ratio) are constrained by width only.
- Greyscale and quantisation to 16 grey levels on monochrome panels; colour panels (Kaleido, Gallery) keep colour.
- Format by measurement: JPEG first, PNG probe at `compress_level=1`, full PNG encode only if it can win.
- If the result is larger than the input, the original bytes are kept.

### Containers
- EPUB: embedded fonts removed with `@font-face` rules and OPF entries; PNG, GIF and WebP rewritten to JPEG including all references in OPF, XHTML and CSS; `mimetype` stays the first, uncompressed entry.
- Comics: CBZ, CBR, CBT, CB7 in, CBZ out. Natural page order, `ComicInfo.xml` kept, optional right-to-left, written with `ZIP_STORED`.
- Transparency, animated GIFs and corrupt images are skipped, not changed. `__MACOSX`, `.DS_Store`, `Thumbs.db` are removed.
- PDF kept as PDF: images rewritten in place, text layer and search stay. Plain scans shrink by 40–76 %; archive.org MRC scans (JBIG2 over JPX) are left unchanged. Requires `pikepdf`.

### Formats and conversion
- 19 input formats produce an optimised EPUB: AZW3, DOCX, EPUB, FB2, HTMLZ, KEPUB, LIT, LRF, MOBI, PDB, PDF, PMLZ, RB, RTF, SNB, TCR, TXT, TXTZ, ZIP, plus CBZ, CBR, CBT, CB7 as comics.
- 20 output formats (EPUB, KEPUB, AZW3, MOBI, PDF, FB2, DOCX, RTF, TXT and others) from 49 input formats via Calibre `ebook-convert`.
- Order of operations:

| Source → target | Order | Reason |
|---|---|---|
| Comic → any | optimise, then convert | Calibre comic input fits pages to screen height and breaks long strips; it is called with `--no-process`. |
| Any → EPUB, KEPUB | convert, then optimise | These containers can be reopened. |
| Any → AZW3, MOBI, PDF | optimise, then convert | These containers cannot be reopened. |

### Speed
- `Image.draft()` scales during JPEG decoding: 3.6× faster.
- Pages are distributed across CPU cores, with serial fallback where no process pool can start.
- 54 MB, 24-page comic: 4.04 s in 0.1.0, 0.97 s in 0.2.0, output 5.8 % smaller.

### Interfaces
- Web UI on `127.0.0.1:8756`: folder or files, device, target, output format, then start. Live progress and per-file results. Light and dark mode.
- Command line with dry run.
- Calibre plugin with toolbar button; replaced originals are kept as `ORIGINAL_EPUB` or `ORIGINAL_CBZ`.

## Requirements

- Python 3.8 or newer, Windows, macOS or Linux.
- Pillow (`pip install pillow`) — the only required dependency.
- Calibre — only for format conversion. Optimising EPUB, KEPUB and CBZ works without it. Found through `PATH` and usual install locations.
- CBR input: `rarfile` module, or `unrar`, `7z` or `bsdtar` on `PATH`.
- CB7 input: `7z` or `bsdtar`; Windows 10 and newer include bsdtar as `tar.exe`.
- PDF shrinking: `pikepdf` (`pip install pikepdf`).

## Privacy

- Network: none. The web UI binds to 127.0.0.1 only.
- Storage: output written to `optimiert` beside the source, to `-o`, or in place with `--in-place`.
- No account, no telemetry.

## Limitations

- Progressive JPEG is on by default (about 6 % smaller). Very old e-ink devices may fail to decode it; use `--no-progressive`.
- Calibre libraries are refused by the folder scan, because rewriting files desynchronises `metadata.db`. Use the plugin, or export with Save to disk.
- `--in-place` keeps numbered `.bak` files and never overwrites one; it is not a backup.
- The Calibre plugin is verified on Calibre 9.14 (Windows). The toolbar action is tested against stand-in Calibre APIs.
- `@font-face` detection uses a regular expression; nested blocks are not detected.
- The Qt image backend is untested; it is used only if Calibre ships without Pillow.
- CBZ output is refused for books.
- TXT, TCR, PDB and TXTZ store text only; converting into them removes all images.
- PDF conversion quality depends on the PDF.
- Text-only novels save almost nothing.

## Usage

Web UI:

```bash
python -m ebook_optimizer.web      # Windows: start-web.bat
```

Command line:

```bash
python -m ebook_optimizer.cli ~/Books -r -n                                 # dry run
python -m ebook_optimizer.cli ~/Books -r                                    # optimise, keep formats
python -m ebook_optimizer.cli ~/Books -r --target smaller                    # smaller files
python -m ebook_optimizer.cli manga.cbr --device kindle_pw_12 --to azw3     # convert for Kindle
python -m ebook_optimizer.cli book.epub --device kobo_libra_2 --to kepub    # Kobo .kepub.epub
python -m ebook_optimizer.cli --list-devices
python -m ebook_optimizer.cli --list-targets
python -m ebook_optimizer.cli --list-formats
```

Calibre plugin: `python build_plugin.py`, then in Calibre Preferences → Plugins → Load plugin from file → `dist/EBOOK-OPTIMIZER-calibre-plugin.zip`, restart.

## Devices

36 profiles with native resolution and colour capability. Select with `--device` or in the web UI; `--list-devices` prints the keys.

| Brand | Models |
|---|---|
| Kindle | 11th gen, Paperwhite 10th/11th/12th gen, Oasis 3, Colorsoft, Scribe |
| Kobo | Nia, Clara HD/2E, Clara BW, Clara Colour, Libra 2, Libra Colour, Sage, Elipsa 2E |
| PocketBook | Verse, Verse Pro, Touch HD 3, Era, InkPad 4, InkPad Color 3 |
| Boox | Palma, Page, Note Air series, Tab Ultra series |
| Tolino | Page 2, Shine 5, Vision 6 |
| Nook | GlowLight 4, GlowLight 4e |
| reMarkable | 2, Paper Pro |
| Generic | 6", 7", 8", 10.3" |

## Options

| Option | Effect |
|---|---|
| `-d, --device` | Target device (default `pb_verse_pro`); `-p, --profile` also works |
| `-c, --target` | `identical` (default) or `smaller` |
| `-t, --to` | Output format: `epub`, `kepub`, `azw3`, `mobi`, `pdf`, `cbz`, … |
| `-q, --quality` | Fixed JPEG quality, measurement off |
| `-r, --recursive` | Include sub-folders; with `-o` the output mirrors the source tree |
| `--only-ext` | Limit a folder scan to these extensions, e.g. `--only-ext epub` |
| `--include-ext` | Also scan extensions skipped by default, e.g. `--include-ext txt` |
| `-o, --out-dir` | Output folder (default `optimiert` beside the source) |
| `-j, --jobs` | Parallel workers (default: core count, at most 8) |
| `--in-place` | Replace originals, keep numbered `.bak` backups |
| `--fonts strip\|keep` | Remove embedded fonts (default) or keep them |
| `--png-mode keep\|auto\|jpeg` | Keep format, smaller result wins (default), always JPEG |
| `--keep-color` | No greyscale conversion |
| `--no-quantize` | No reduction of PNGs to 16 grey levels |
| `--manga` | Comics: right-to-left |
| `--no-progressive` | Baseline instead of progressive JPEG |
| `-n, --dry-run` | Calculate only, write nothing |
| `--list-devices` | Print device profiles and exit |
| `--list-targets` | Explain quality targets and exit |
| `--list-formats` | Print available output formats and exit |

## Build

```bash
python build_plugin.py                           # Calibre plugin zip
python make_testdata.py                          # synthetic fixtures
python test_edge.py                              # edge cases
python test_calibre_stub.py                      # plugin against stand-in Calibre APIs
python test_formats.py                           # all input and output formats (needs Calibre)
python test_devices.py                           # 36 devices x optimisation, conversion, quality modes
python verify.py out/book.epub out/comic.cbz 8   # structural integrity of written files
```

- `test_edge.py`: alpha, animated GIFs, corrupt images, CMYK, 1-bit, no upscaling, double-page spreads, page order, CBT, CBR without unpacker, size guard, ambiguous file names.
- `verify.py`: ZIP integrity, `mimetype` position and compression, OPF, manifest completeness, media types, dangling references, font removal, image size and mode, comic page order, `ComicInfo.xml`.

Contributions: CONTRIBUTING.md.

## Architecture

- `ebook_optimizer/cli.py` — command line.
- `ebook_optimizer/ui.py` — Calibre plugin action.
- `ebook_optimizer/web/` — local web server and static UI.
- `ebook_optimizer/core/`:
  - `pipeline.py`, `pool.py` — file pipeline, process pool
  - `imaging.py` — downscaling, greyscale, quality measurement
  - `epub.py`, `cbz.py`, `pdf.py` — containers
  - `convert.py` — Calibre `ebook-convert`
  - `profiles.py` — device profiles
- `build_plugin.py` — builds the Calibre plugin.

## License

GPL-3.0. See LICENSE. Third-party components: THIRD_PARTY_NOTICES.md.

GPL-3.0 is required because the Calibre plugin uses Calibre's GPL-3 APIs.

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
