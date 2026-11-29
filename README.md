# srt-cleaner (`srtclean`)

[![CI](https://github.com/AHMADYAZIDALFARISI/srt-cleaner/actions/workflows/ci.yml/badge.svg)](https://github.com/AHMADYAZIDALFARISI/srt-cleaner/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

A **zero-dependency, offline Python CLI** to clean messy `.srt` subtitle files — stripping HTML/ASS tags, non-dialogue cues (`[MUSIC]`, `(sighs)`), uppercase speaker labels, consecutive duplicates, empty cues, and overlapping timestamps in one command.

## Problem Statement

Downloaded SRT subtitles frequently mix formatting tags (`<i>`, `<font>`, `{...}`), sound-effect annotations, uppercase speaker prefixes, duplicate lines, and broken or overlapping timecodes. Cleaning these manually is tedious and error-prone, and many existing tools only fix a single issue or require uploading files to web apps.

`srtclean` handles the entire cleanup pipeline deterministically and offline using only the Python standard library.

## Installation

Requires **Python 3.9+** (zero external dependencies).

```bash
git clone https://github.com/AHMADYAZIDALFARISI/srt-cleaner.git
cd srt-cleaner
pip install .
```

Or run directly from the repository root without installing:

```bash
python -m srtclean sample/messy.srt --dry-run
```

## Usage

```bash
# Write cleaned output to video.clean.srt and print a summary to stderr
srtclean video.srt

# Specify output path and emit detailed JSON statistics to stdout
srtclean video.srt -o clean.srt --report

# Overwrite input file in place
srtclean video.srt --in-place

# Preview cleanup statistics without writing any file
srtclean video.srt --dry-run
```

## Cleaning Rules & Flags

Each transformation can be selectively disabled:

| Step | Default Behavior | Disable Flag |
|---|---|---|
| **Markup tags** | Strips HTML tags (`<i>`, `<font ...>`), ASS style tags (`{...}`), and unescapes HTML entities (`&amp;`). | `--keep-tags` |
| **Non-dialogue cues** | Removes `[bracketed]` descriptions and full lines wrapped in `(parentheses)` while preserving inline parentheses inside dialogue. | `--keep-brackets` |
| **Speaker labels** | Removes uppercase/numeric prefixes of 2+ chars (`BUDI: Hello`) while preserving normal dialogue colons (`Hello: how are you`). | `--keep-labels` |
| **Deduplication** | Drops empty cues and merges identical consecutive cues (extending the end timestamp). | `--no-dedup` |
| **Timing repair** | Sorts cues, extends zero/negative durations to `1000 ms`, trims overlapping end times, and renumbers cues sequentially as UTF-8. | `--no-timing` |

- **Input encodings supported:** UTF-8 with BOM (`utf-8-sig`), UTF-8, and `cp1252` fallback.
- **Exit codes:** `0` on success · `2` on invalid arguments (`--in-place` with `-o`), I/O error, or malformed SRT blocks.

## Example

The repository includes an intentionally messy fixture at `sample/messy.srt`:

```bash
srtclean sample/messy.srt --dry-run
```

Sample output:

```text
Cue: 5 -> 3 (kosong dibuang: 1, digabung: 1, waktu diperbaiki: 1, tag HTML: 2, deskripsi [...]: 2, baris (...): 1, label pembicara: 2)
```

## Testing

```bash
python -m unittest discover -s tests -v
```

## Known Limitations

- Does **not** translate, spell-check, or alter dialogue wording — only removes non-dialogue noise and repairs structure/timings.
- Cannot fix OCR typos or audio desynchronization.
- If a subtitle intentionally uses brackets/parentheses for spoken dialogue, pass `--keep-brackets`.

## License

MIT — see [`LICENSE`](./LICENSE).

---

### Ringkasan (Bahasa Indonesia)

`srt-cleaner` (`srtclean`) adalah CLI Python offline tanpa dependensi untuk membersihkan berkas subtitle `.srt` secara otomatis: membuang tag HTML/ASS, deskripsi non-dialog (`[MUSIK]`, baris `(...)`), label pembicara huruf kapital, cue kosong/duplikat, serta memperbaiki urutan dan waktu yang tumpang tindih.
