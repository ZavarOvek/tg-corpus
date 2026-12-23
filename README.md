**English** | [Українська](README.uk.md)

[![CI](https://github.com/ZavarOvek/tg-corpus/actions/workflows/ci.yml/badge.svg)](https://github.com/ZavarOvek/tg-corpus/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

# tg-corpus — Telegram Channel → Clean Text Corpus

A command-line tool that turns a public Telegram channel into a cleaned,
deduplicated text corpus for linguistic research.

## Design

Two separate stages:

1. **fetch** (network) uses Telethon to save raw messages to
   JSONL, preserving metadata (id, date, views, forwards, forward flag).
2. **clean** (offline) does the filtering, text cleaning, deduplication and
   export. You can re-run it with different settings without downloading the
   channel again.

## Features

- Cleaning: emoji and pictographs, URLs, @mentions, zero-width characters,
  whitespace normalization (hashtags are kept by default)
- Sign-off stripping (`--strip-signature`): many channels end every post with
  the same line ("Subscribe", an author credit), which skews word frequencies.
  The line is detected from the channel's own messages; channels without one
  are left as they are
- Filtering: empty/service messages, forwards (optional), minimum word count
- Deduplication: case- and punctuation-insensitive, keeps the first
  (chronologically earliest) occurrence
- Chronological ordering restored from Telegram's newest-first API order
- Export to JSONL (full metadata), CSV (Excel-friendly) and plain text with
  one message per line, which
  [ua-freq-dict](https://github.com/ZavarOvek/ua-freq-dict) can read
- Statistics on what was dropped and why

## Install

```bash
pip install .
```

## Usage

**1. Get API credentials** at https://my.telegram.org, then save them to a
`.env` file in the project directory (it is in `.gitignore`, never commit it):

```
TG_API_ID=12345
TG_API_HASH=abcdef...
```

```bash
tg-corpus fetch @some_channel -o raw.jsonl --limit 5000
```

`.env` is loaded automatically from the current directory or, if it is not there,
from the nearest parent directory. Ordinary environment variables work too, for
example in CI.

On first run Telethon asks for your phone number and login code, then stores
a local `.session` file (also in `.gitignore`, keep it private).

**2. Build the corpus (offline, repeatable):**

```bash
tg-corpus clean raw.jsonl -o corpus/ --min-words 3 --drop-forwards --strip-signature
```

Try it without credentials on the bundled sample:

```bash
tg-corpus clean examples/raw_sample.jsonl -o /tmp/demo --strip-signature
```

```
detected sign-off, stripped: 'Підписуйтесь на «Мовну лабораторію».'
total: 8  kept: 5
dropped: no_text=1, too_short=1, duplicate=1
written: /tmp/demo/corpus.jsonl
written: /tmp/demo/corpus.csv
written: /tmp/demo/corpus.txt
```

![tg-corpus clean output](docs/screenshot.png)

## As a library

```python
from tgcorpus import run_pipeline
from tgcorpus.io import read_jsonl

raw = sorted(read_jsonl("raw.jsonl"), key=lambda r: r["date"])  # oldest first
result = run_pipeline(raw, min_words=3, drop_forwards=True)
print(result.stats)  # Counter with drop reasons
texts = [r["text"] for r in result.records]
```

## Limitations & roadmap

Deduplication is exact (after normalization); near-duplicate detection
(edit-distance / shingles) is planned. Sign-off detection matches an exact
trailing line, so a sign-off whose wording varies between posts stays in the
text. Media captions are collected, media files are not. Respect
Telegram's Terms of Service and collect only from public channels you are
allowed to process.

## Testing

The entire cleaning pipeline is covered by tests on synthetic data that need
no network or credentials:

```bash
pip install -e '.[dev]'
pytest
ruff check .
```

## License

MIT
