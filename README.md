# SNAP County Panel: the archive

The [SNAP County Panel](https://github.com/nathancrtr/snap-county-panel) is an
independent dataset of SNAP counts below the state level. This archive holds
every file it reads, stored as the publishing agency served it, with a log of
each fetch. The panel's parsers read these files and nothing else, so every number in
the panel can be traced to a file here by its hash.

This repository, `snap-county-panel-sources`, is the panel's `data/raw/`
directory, mounted there as a git submodule. It is large (about half a
gigabyte packed) because it holds PDFs, workbooks and dashboard captures from
38 states and several federal sources. Clone the panel without it unless you
need the files:

```bash
git clone https://github.com/nathancrtr/snap-county-panel            # code, docs, tests
git clone --recurse-submodules https://github.com/nathancrtr/snap-county-panel   # with this archive
```

## Layout

```text
<source_id>/<fetch-date>/<file>    one directory per source and fetch date
fetch_log.jsonl                    one line per fetch
```

`source_id` is the key in the panel's sources registry
(`docs/snap_county_data_inventory.csv` in the panel repository). A file is
written once and never overwritten: a refetch that returns identical bytes
adds a log line and stores nothing, and a refetch that returns different
bytes is a new vintage under its own date.

Each log line has the `url`, the time (`fetched_at`, `fetch_date`), the
HTTP `status`, `content_type`, `etag` and `last_modified`, the `bytes` and
`sha256` of what was served, the `user_agent` sent, the `path` it was
stored at, and `stored`. A refetch that found bytes already here has
`stored: false` and names the copy in `same_as`. A line may carry a `note`.
Every `path` begins `data/raw/`, because the log is written from the
panel's root, where this repository is mounted; drop that prefix to find
the file here.

## Rules

- Append only. Files are added, never changed or removed, and the log only
  grows.
- One exception: a published file that carries record-level data is
  redacted before it is stored. The log line's `note` names the dropped
  sheets, and the file as served is kept off this repository. So far one
  file: North Carolina's weekly application timeliness workbook for the
  week ending 2025-07-13, whose "Detailed Data" sheet listed 16,736
  applications one per row, with county, dates and disposition. Log lines
  1108, 1523 and 2951 record that file's three fetches with the hash of
  the workbook as served (`355fbe32…`); lines 3433 to 3435 record the same
  fetches again with the hash of the redacted copy stored here
  (`1ed187f2…`) and the note. The earlier lines stay, as the log only grows.
- A second exception, not used so far: an agency that objects to its files
  being kept here can write to nathan@snapcountypanel.org, and they are then removed
  from the current tree. Their log lines stay.
- Files reach this directory only through the panel's archiver
  (`src/snap_panel/fetch/archive.py`), which writes the log line.
- The BLS county unemployment file (`bls_laus_county`, 337 MB a vintage) is
  logged with its hash and not stored; `snap-panel fetch laus` fetches it
  again. BLS asks for a contact address in the user agent. In the twelve
  BLS lines from 2026-10-03 and 2026-10-14 (lines 62 to 67 and 1874 to
  1879) that address is the maintainer's personal one, since replaced by
  hi@nthncrtr.com. Those lines stay too.
- The log's `fns_qc` lines record the SNAP Quality Control public-use files,
  which Mathematica prepares for the FNA, fetched for a related study. Those
  files are not kept here.

## Rights

This repository does not have one license. [`LICENSE`](LICENSE) says what
applies to what:

- The fetch log, this README and `LICENSE` are under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Files from agencies of the United States government (the `fns_*`
  directories, the `census_*` directories and
  `bls_laus_county`) are not subject to copyright in the United States
  (17 U.S.C. 105).
- Rights in every other file stay with the state agency that published it.
  This repository grants no license to them. They are kept here as fair
  use (see [Why the state files are here](#why-the-state-files-are-here)).
  Whoever copies a state's files from here takes them on that state's
  terms.

Neither this archive, the panel built from it, nor their maintainer is
endorsed by any state or federal agency. Each
file's source and the date it was copied are in the log.

### Why the state files are here

A state's page moves, a report is replaced in place, a dashboard is
recomputed. The archive keeps every file as the agency published it, so
that a number in the panel can still be checked against its source.

The files are statistical reports: tables of counts by county and month.
The counts are facts, which copyright does not protect (*Feist
Publications v. Rural Telephone Service*, 499 U.S. 340 (1991)).

Keeping the files is fair use under 17 U.S.C. § 107.

## History

This repository was split from the panel's repository on 2026-10-29. Its
history is the history of `data/raw/` there, rewritten with `git filter-repo`
to this root; the one record-level file is absent from every commit.

In December 2026 that history was filtered again to make this repository,
with the `fns_qc/` directory (FNA's Quality Control public-use files, which
the panel does not read) removed from every commit. The repository it was
made from, `snap-county-panel-archive`, stays private. Its three `fns_qc` log
lines are kept in `fetch_log.jsonl`, so the log names three files this
repository does not hold. Every commit message was regenerated from what
the commit adds, so a message lists directories, file counts and log lines
and nothing else. `history/commit-map-2026-12.txt` maps each commit of
the private repository to its commit here, for the panel commits that pin the
old ones.
