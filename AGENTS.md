# AGENTS.md

The archive for the [SNAP county panel](https://github.com/nathancrtr/snap-county-panel):
every file the panel reads, stored as the publishing agency served it, with a log of each
fetch (`fetch_log.jsonl`). It is the panel's `data/raw/` directory, mounted there as a git
submodule, and the panel's parsers read these files and nothing else. There is no code,
build or test suite here.

The archiving rules live in the panel repository's `AGENTS.md` (its `CLAUDE.md` until that
rename merges). Read them there; this file does not restate them.

## Read first

1. `README.md`: layout, the append-only rule, the one redaction, rights, and the split
   from the panel's history on 2026-10-29.
2. The panel's `AGENTS.md`: the fetch commands and the weekly scheduled fetch under
   "Commands", and the bullets on `data/raw/` and `fetch/archive.py` under "Conventions".
3. `fetch_log.jsonl`, by `head`, `tail` or `grep` only (about 3,700 lines, 2.4 MB).

The repository is about 900 MB of PDFs, workbooks and dashboard captures. Inspect the log,
the README and the directory structure; don't open data files wholesale.

## Layout

`<source_id>/<fetch-date>/<file>`, one directory per source and fetch date. `source_id` is
the key in the panel's `docs/snap_county_data_inventory.csv`. Each `path` in the log
begins `data/raw/`, because the log is written from the panel's root; drop that prefix to
find the file here.

## Rules that bite

- Never edit, rewrite, rename or delete a stored file, and never change or remove a log
  line. A refetch with the same bytes adds a log line with `stored: false` and `same_as`;
  different bytes are a new vintage under a new date. Known mistakes in old lines are
  corrected by appending lines, never by editing.
- Files reach this repository only through the panel's archiver
  (`src/snap_panel/fetch/archive.py` in the panel), run by `uv run snap-panel fetch <source>`
  or `uv run snap-panel import <source>` from a panel checkout. Never copy a file in by
  hand or write a log line yourself.
- North Carolina's workbook for the week ending 2025-07-13 is stored redacted, because the
  file as served lists individual applications. The as-served copy lives in the panel's
  evidence store, off git, and was removed from this history. Never commit it.
- The BLS county unemployment file (`bls_laus_county/**/la.data.*`, 337 MB a vintage) is
  gitignored. Its log lines say `stored: true` because the archiver wrote it to disk in the
  panel's checkout; it is not in git. Never force-add it.
- The live mount is `~/repos/snap-county-panel/data/raw`, and it is this repository's main
  worktree. Don't edit, commit or switch branches there; it is the copy the panel's main
  checkout builds from.

## Checks

```bash
git diff --name-status origin/main   # a fetch commit shows only A lines and M fetch_log.jsonl
shasum -a 256 <source_id>/<fetch-date>/<file>   # compare with the log line's sha256
```

## How work lands

Fetched files are committed straight to `main`, with a subject naming the source, the
fetch date and what changed, and a PR in the panel moves its `data/raw` pointer to that
commit. The panel's `scripts/scheduled-fetch.sh` does both every Monday for Indiana, Texas,
Kentucky, Idaho and Virginia, in its own worktree. Changes to the README or other docs go
through a PR.

Open as of 2026-11-07: PR #1 (`rights-terms-2026-11`, "Rights by source, a LICENSE, and
the log's known oddities") adds `LICENSE`, a rights table by directory, and README notes
on the log. It corrects the README's claim that log paths are relative to this directory,
names the log lines that carry the North Carolina workbook's as-served hash (later restated
with the redacted copy's) and the BLS lines with an old contact address, and fixes the
state count to 26. Until it merges, the README on `main` is wrong on those points.
