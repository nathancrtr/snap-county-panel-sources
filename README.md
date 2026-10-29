# SNAP county panel: the archive

Every file the [SNAP county panel](https://github.com/nathancrtr/snap-county-panel)
reads, stored as the publishing agency served it, with a log of each fetch.
The panel's parsers read these files and nothing else, so every number in
the panel can be traced to a file here by its hash.

This repository is the panel's `data/raw/` directory, mounted there as a
git submodule. It is large (about half a gigabyte packed) because it holds
PDFs, workbooks and dashboard captures from 23 states and several federal
sources. Clone the panel without it unless you need the files:

```bash
git clone https://github.com/nathancrtr/snap-county-panel            # code, docs, tests
git clone --recurse-submodules https://github.com/nathancrtr/snap-county-panel   # with this archive
```

## Layout

```text
<source_id>/<fetch-date>/<file>    one directory per source and fetch date
fetch_log.jsonl                    one line per fetch: url, fetch_date, sha256, path, status, headers, agent
```

`source_id` is the key in the panel's sources registry
(`docs/snap_county_data_inventory.csv` in the panel repository). A file is
written once and never overwritten: a refetch that returns identical bytes
adds a log line and stores nothing, and a refetch that returns different
bytes is a new vintage under its own date. Every path in the log is
relative to this directory.

## Rules

- Append only. Files are added, never changed or removed, and the log only
  grows. The one exception is a published file that carries record-level
  data, which is redacted before it is stored: the log line's `note` names
  the dropped sheets, and the file as served is kept off this repository.
  So far one file: North Carolina's weekly application timeliness workbook
  for the week ending 2025-07-13, whose "Detailed Data" sheet was dropped
  (decided 2026-10-28).
- Files reach this directory only through the panel's archiver
  (`src/snap_panel/fetch/archive.py`), which writes the log line.
- The BLS county unemployment file (`bls_laus_county`, 337 MB a vintage) is
  logged with its hash and not stored; `snap-panel fetch laus` fetches it
  again.

## Rights

The files are redistributed as the agencies published them. Federal files
(USDA Food and Nutrition Administration, the Census Bureau, the Bureau of
Labor Statistics) are works of the United States government and in the
public domain. Rights in the state files stay with the agencies that
published them; they are reproduced here so that the panel's sources can
be checked after the originals move or disappear. The fetch log and this
README are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## History

This repository was split from the panel's repository on 2026-10-29. Its
history is the history of `data/raw/` there, rewritten with `git filter-repo`
to this root; the one record-level file is absent from every commit.
