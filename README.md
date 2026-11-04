# SNAP county panel: the archive

Every file the [SNAP county panel](https://github.com/nathancrtr/snap-county-panel)
reads, stored as the publishing agency served it, with a log of each fetch.
The panel's parsers read these files and nothing else, so every number in
the panel can be traced to a file here by its hash.

This repository is the panel's `data/raw/` directory, mounted there as a
git submodule. It is large (about half a gigabyte packed) because it holds
PDFs, workbooks and dashboard captures from 26 states and several federal
sources. Clone the panel without it unless you need the files:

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
- Files reach this directory only through the panel's archiver
  (`src/snap_panel/fetch/archive.py`), which writes the log line.
- The BLS county unemployment file (`bls_laus_county`, 337 MB a vintage) is
  logged with its hash and not stored; `snap-panel fetch laus` fetches it
  again. BLS asks for a contact address in the user agent. In the twelve
  BLS lines from 2026-10-03 and 2026-10-14 (lines 62 to 67 and 1874 to
  1879) that address is the maintainer's personal one, since replaced by
  hi@nthncrtr.com. Those lines stay too.

## Rights

This repository does not have one license. [`LICENSE`](LICENSE) says what
applies to what:

- The fetch log, this README and `LICENSE` are under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Files from agencies of the United States government (the `fns_*`
  directories other than `fns_qc`, the `census_*` directories and
  `bls_laus_county`) are not subject to copyright in the United States
  (17 U.S.C. 105).
- `fns_qc` holds the SNAP Quality Control public-use files, which
  Mathematica prepares for the FNA and serves from snapqcdata.net under a
  "© 2020 Mathematica" footer. Rights in them stay with their holders.
- Rights in every other file stay with the state agency that published it.
  This repository grants no license to them. Whoever copies a state's files
  from here takes them on that state's terms, set out below.

Neither this archive nor its maintainer is endorsed by the State of Texas,
the State of Michigan or any other state, any state agency, or any federal
agency. Each file's source and the date it was copied are in the log.

### Why the state files are here

A state's page moves, a report is replaced in place, a dashboard is
recomputed. The archive keeps each file so that a number in the panel can
be checked against the file it came from after that happens. The files are
statistical reports a public agency published for anyone to read: tables
of counts by county and month. The counts are facts, which copyright does
not protect (*Feist Publications v. Rural Telephone Service*, 499 U.S. 340
(1991)). The archive is free and noncommercial, and changes no file but
the one redaction above.

This is the maintainer's reading, not a lawyer's. An agency that reads its
terms differently can write to hi@nthncrtr.com.

### Indiana and Michigan

Both states' site terms forbid redistribution except where the law allows
it. [Indiana's](https://www.in.gov/core/terms_of_use.html) limit downloads
to personal use "Except as may otherwise be allowed by law (including but
not limited to the Indiana Access to Public Records Law)";
[Michigan's](https://www.michigan.gov/som/footer/policies) forbid copying or
distributing "unless the law otherwise provides or the State gives you
prior written permission."

The archive relies on that exception. Indiana's Access to Public Records
Act says "Any person may inspect and copy the public records of any public
agency" (IC 5-14-3-3(a)). The Act limits what a requester may do with what
it receives only for data delivered on disk or tape under an agency's rule
and for lists of names and addresses; a published statistical report is
neither. Indiana's Public Access Counselor has written that "a public
agency may not claim a copyright on a public record which would normally
be a disclosable public record. Such a record is, for all intents and
purpose, the very definition of public domain" (advisory opinion
[15-FC-55](https://www.in.gov/pac/files/advisory/15-FC-55_consolidated.pdf),
2015). Michigan's Freedom of Information Act gives "a person … a right to
inspect, copy, or receive copies of the requested public record of the
public body" (MCL 15.233(1)). The state's own open data portal has carried
Green Book county caseload tables since 2018, marked as official data,
with no license attached
([GB_FAPCaseload](https://data.michigan.gov/d/yafx-ycgb),
[GB_FAPALL](https://data.michigan.gov/d/suhx-pv7r)). The Indiana monthly
management reports and the Michigan Green Books are public records of the
agencies that publish them.

Michigan's terms also forbid reaching the site "through any automated
means (including, but not limited to, use of scripts, web crawlers or
screen scrapers)". The 49 Michigan files here were fetched by a script,
`snap-panel fetch mi`, run twice, on 2026-10-13 and 2026-10-24.
It sends a browser's user agent, because Michigan's content delivery
network refuses the project's own; the log records that agent on every
Michigan line. Michigan's terms also forbid commercial use and use "likely
to give the impression of official approval".

### North Carolina's one altered file

North Carolina permits copying its files for non-commercial use "provided
they are copied and distributed without alteration". The redacted
timeliness workbook described above is altered, so that one file does not
meet the condition. It was altered because the sheet listed individual
applications. Every other North Carolina file here is as served.

### By source

Checked 2026-11-03, live where the site answers us, else from the Wayback
Machine or a copy saved by hand in a browser. "None found" means the pages
named carry no statement about reuse; it is not permission.

| Directory | Files | Page checked | What it says |
|---|---|---|---|
| `fns_*` but `fns_qc` | 109 | [fna.usda.gov](https://www.fna.usda.gov/) | No statement on the FNA's pages; USDA's policy pages refuse us. Federal works, 17 U.S.C. 105. |
| `fns_qc` | 3 | [snapqcdata.net](https://snapqcdata.net/) | "© 2020 Mathematica". No terms page. |
| `census_*` | 8 | [Citation](https://www.census.gov/about/policies/citation.html) | Asks users to "cite the Census Bureau as the source of the original data". |
| `bls_laus_county` | 5 | [Copyright](https://www.bls.gov/opub/copyright-information.htm) | "everything that we publish … is in the public domain"; asks that BLS be cited. |
| `az` | 45 | [Policies](https://des.az.gov/website-policies-disclaimers-and-privacy), from the Wayback Machine | "© Copyright 2026 DES" and a disclaimer. None found. |
| `ca` | 28 | [Conditions of use](https://www.cdss.ca.gov/conditions-of-use) | "unless otherwise indicated, is considered in the public domain. It may be distributed or copied as permitted by law." |
| `co` | 10 | [General notices](https://www.colorado.gov/general-notices) and [legal notices](https://www.colorado.gov/legal-notices) | A privacy policy and a copyright-claim procedure. None found on reuse. |
| `fl` | 3 | [myflfamilies.com](https://www.myflfamilies.com/) | None found. |
| `id` | 4 | [Privacy policy](https://idaho.gov/privacy-policy/) | None found. |
| `il` | 154 | [Privacy](https://www.dhs.state.il.us/page.aspx?item=31379) | None found. |
| `in` | 828 | [Terms of use](https://www.in.gov/core/terms_of_use.html) | Personal use only, except as allowed by law. See above. |
| `ky` | 138 | [Disclaimer](https://kentucky.gov/policies/Pages/disclaimer.aspx) | "© 2022 Commonwealth of Kentucky. All rights reserved." None found on reuse. |
| `la` | 21 | [Disclaimer](https://ldh.la.gov/page/disclaimer), from the Wayback Machine | "LDH supports public access to the information provided on this website." No grant. |
| `mi` | 49 | [Policies](https://www.michigan.gov/som/footer/policies) | No copying unless the law provides; no automated access; no commercial use. See above. |
| `mn` | 7 | [About this website](https://mn.gov/portal/about-minnesota/about-mn-gov.jsp), saved by hand | "State agency authored documents are in the public domain. Copyright and access restrictions apply." |
| `mo` | 43 | [Data policy](https://mo.gov/data-policy) | Covers data.mo.gov's feeds, not these reports. None found for dss.mo.gov. |
| `ms` | 23 | [mdhs.ms.gov](https://www.mdhs.ms.gov/) | "© Copyright 2026 Mississippi Department of Human Services All Rights Reserved". None found on reuse. |
| `mt` | 178 | [Legal resources](https://dphhs.mt.gov/AboutUs/LegalResources/index) and the state's Internet Privacy and Security Policy (2023), saved by hand | None found. |
| `nc` | 76 | [Terms of use](https://www.nc.gov/disclaimer-terms-use) | Non-commercial use, "without alteration", cited. See above. |
| `nj` | 45 | [Legal statement](https://www.nj.gov/nj/legal.shtml), section F | "anyone may view, copy or distribute State information found here without obligation to the State". |
| `ny` | 3 | [OPEN-NY terms](https://data.ny.gov/download/77gx-ii52/application/pdf) | "You are welcome to freely download and use this Content"; no attribution required. |
| `oh` | 24 | [Ohio.gov policies](https://ohio.gov/privacy), copied by hand | Privacy, links and text messages only, and they apply to Ohio.gov alone: "jfs.ohio.gov has its own privacy statement". None found. Job and Family Services' own policies not reached: [jfs.ohio.gov](https://jfs.ohio.gov/public-assistance/public-assistance-monthly-statistics-pams) answers 404 to us and to the Wayback Machine. |
| `or` | 4 | [Terms](https://www.oregon.gov/pages/terms-and-conditions.aspx) | Trademarks and copyright notices only. The dashboard's [repository](https://github.com/bglass-odhs/SNAP_Dashboard_Page) has no license. |
| `pa` | 4 | [Data policy](https://data.pa.gov/data-policy) | Dataset license "Public Domain"; "offered free and without restriction"; credit asked. |
| `sc` | 24 | [Disclaimer](https://dss.sc.gov/disclaimer/) | "Copyright © 2026 South Carolina Department of Social Services". None found on reuse. |
| `sd` | 170 | [KB0010221](https://www.sd.gov/bit?id=sdrs_kb_article_view&sysparm_article=KB0010221) | "Anyone may view, copy or distribute information found on the State's website for personal or informational use". |
| `tn` | 91 | [SNAP statistics](https://www.tn.gov/humanservices/for-families/supplemental-nutrition-assistance-program-snap/snap-statistical-information.html) | "The Excel spreadsheets are the property of the Tennessee Department of Human Services. It is unlawful for any person or entity knowingly to alter or falsify the data contained herein." |
| `tx` | 56 | [Policies](https://www.hhs.texas.gov/policies-practices-privacy) | Noncommercial and nonprofit use; unaltered; a statement that no state endorses the copy; HHSC named as source with its web address and the date copied. |
| `va` | 68 | [Web policy](https://www.dss.virginia.gov/general-info/web-policy/) | "You may use content under fair use. For other uses, email webdev@dss.virginia.gov." |
| `wi` | 14 | [Policies](https://www.wisconsin.gov/Pages/Policies.aspx) | "for the noncommercial use of the general public"; beyond fair use, "seek permission". |

"Files" counts the files in this repository under each directory. For
`bls_laus_county` those are the LAUS code and series files; the data file
itself is not stored (see Rules).

## History

This repository was split from the panel's repository on 2026-10-29. Its
history is the history of `data/raw/` there, rewritten with `git filter-repo`
to this root; the one record-level file is absent from every commit.
