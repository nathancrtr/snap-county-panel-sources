# SNAP county panel: the archive

Every file the [SNAP county panel](https://github.com/nathancrtr/snap-county-panel)
reads, stored as the publishing agency served it, with a log of each fetch.
The panel's parsers read these files and nothing else, so every number in
the panel can be traced to a file here by its hash.

This repository is the panel's `data/raw/` directory, mounted there as a
git submodule. It is large (about half a gigabyte packed) because it holds
PDFs, workbooks and dashboard captures from 38 states and several federal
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
- A second exception, not used so far: when an agency objects to its files
  being kept here, they are removed from the current tree (see Rights).
  Their log lines stay.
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
  This repository grants no license to them. They are kept here as fair
  use, on the basis below. Whoever copies a state's files from here takes
  them on that state's terms, set out by source below.

Neither this archive, the panel built from it, nor their maintainer is
endorsed by the State of Texas, the State of Michigan, the State of
Hawaii, any other state, any state agency, or any federal agency. Each
file's source and the date it was copied are in the log.

### Why the state files are here

A state's page moves, a report is replaced in place, a dashboard is
recomputed. The archive keeps every file as the agency published it, so
that a number in the panel can still be checked against its source.

The files are statistical reports: tables of counts by county and month.
The counts are facts, which copyright does not protect (*Feist
Publications v. Rural Telephone Service*, 499 U.S. 340 (1991)), and any
protection in the rest of a report is thin.

Keeping the files is fair use under 17 U.S.C. § 107. On the statute's
four factors:

- **Purpose.** Noncommercial research, and a purpose the original does
  not serve: checking each published number against its source after the
  agency has replaced or removed the file.
- **Nature of the work.** Published, factual tables.
- **Amount.** Whole files, because verification needs the exact bytes a
  number was read from.
- **Market effect.** None. The agencies publish the files free, and no
  copy here substitutes for a sale or a license.

This is the maintainer's reading, not a lawyer's.

### What the states' terms allow

Most states' terms allow reuse or say nothing about it. Where a state's
terms restrict copying, they keep fair use or whatever else the law
allows, and the archive relies on those terms as written (read on
2026-11-03; Massachusetts's on 2026-12-11):

- Massachusetts "forbids any copying or use other than 'fair use' under
  the Copyright Act."
- Virginia: "You may use content under fair use."
- Wisconsin: "The fair use guidelines of the U.S. copyright statutes
  apply to all material"; for use "outside of the fair use provisions of
  copyright law, please seek permission".
- Indiana limits downloads to personal use "Except as may otherwise be
  allowed by law (including but not limited to the Indiana Access to
  Public Records Law)".
- Michigan forbids copying or distributing "unless the law otherwise
  provides or the State gives you prior written permission."

Other states ask for noncommercial use, no alteration, credit to the
source, or no suggestion of endorsement. The archive is free and
noncommercial, the log names each file's source and the date it was
copied, the statement above says that no state endorses it, and no file
is altered but one. The exceptions, North Carolina's one altered file and
the scripted fetches from Michigan and Hawaii, are set out below.

### North Carolina's one altered file

North Carolina's application timeliness workbook for the week ending
2025-07-13 listed individual applications, one per row. It is stored here
with that record-level sheet removed, to protect the people in it (see
Rules). North Carolina permits copying its files for non-commercial use
"provided they are copied and distributed without alteration", so that
one file does not meet the condition. The file as served is kept off git.
Every other North Carolina file here is as served.

### If an agency objects

An agency that objects to a file's being here can write to
hi@nthncrtr.com. Its files are then removed from the archive going
forward: they leave the current tree, and no later commit carries them.
The log keeps each file's address and hash, so a number in the panel can
still be traced to the agency's own copy. This repository's git history
keeps the earlier commits and the files in them; removal does not erase
those.

### Michigan and Hawaii: automated access

Michigan's terms forbid reaching the site "through any automated means
(including, but not limited to, use of scripts, web crawlers or screen
scrapers)", and Hawaii's terms forbid it in the same words. The files
here from both states were fetched by script. The 52 Michigan files came
from `snap-panel fetch mi`, run on 2026-10-13, 2026-10-24, and
2026-12-03. It sent a browser's user agent, because Michigan's content
delivery network refuses the project's own; the log records that agent
on every Michigan line. The 51 Hawaii files came from `snap-panel fetch
hi`, run on 2026-12-04 under the project's own agent. From December
2026, because of those terms, both states' files are saved by hand in a
browser.

Both states' terms also prohibit use "for commercial purposes or in any
manner likely to give the impression of official approval".

### By source

Checked 2026-11-03, and 2026-12-11 for the twelve sources archived since
then (`al`, `ct`, `ga`, `hi`, `ia`, `ks`, `ma`, `md`, `me`, `ok`, `ut`,
and `vt`): live where the site answers us, else in a browser, from a copy
saved by hand, or from the Wayback Machine. "None found" means the pages
named carry no statement about reuse; it is not permission.

| Directory | Files | Page checked | What it says |
|---|---|---|---|
| `fns_*` but `fns_qc` | 116 | [fna.usda.gov](https://www.fna.usda.gov/) | No statement on the FNA's pages; USDA's policy pages refuse us. Federal works, 17 U.S.C. 105. |
| `fns_qc` | 3 | [snapqcdata.net](https://snapqcdata.net/) | "© 2020 Mathematica". No terms page. |
| `census_*` | 9 | [Citation](https://www.census.gov/about/policies/citation.html) | Asks users to "cite the Census Bureau as the source of the original data". |
| `bls_laus_county` | 6 | [Copyright](https://www.bls.gov/opub/copyright-information.htm) | "everything that we publish … is in the public domain"; asks that BLS be cited. |
| `al` | 44 | [Facts and Figures](https://dhr.alabama.gov/facts-and-figures/) and [Alabama.gov's terms of use](https://www.alabama.gov/terms-of-use), the second read in a browser | "Copyright © 2026 Alabama Department of Human Resources All rights reserved." in the page's footer, whose "Statements & Policies" link did not load. Alabama.gov's terms hold a copyright-complaint procedure. None found on reuse. |
| `az` | 46 | [Policies](https://des.az.gov/website-policies-disclaimers-and-privacy), from the Wayback Machine | "© Copyright 2026 DES" and a disclaimer. None found. |
| `ca` | 35 | [Conditions of use](https://www.cdss.ca.gov/conditions-of-use) | "unless otherwise indicated, is considered in the public domain. It may be distributed or copied as permitted by law." |
| `co` | 13 | [General notices](https://www.colorado.gov/general-notices) and [legal notices](https://www.colorado.gov/legal-notices) | A privacy policy and a copyright-claim procedure. None found on reuse. |
| `ct` | 4 | [Dataset metadata](https://data.ct.gov/api/views/g7bd-zbqw.json) and [CT.gov's disclaimer](https://portal.ct.gov/policies/disclaimer) | Both datasets' license is "Public Domain". The disclaimer restricts the state's arms and seal and the CT.gov logo. |
| `fl` | 4 | [myflfamilies.com](https://www.myflfamilies.com/) | None found. |
| `ga` | 5 | [Office of Family Independence](https://dhs.georgia.gov/division-family-children-services-office-family-independence) and [Privacy/Security](https://georgia.gov/privacysecurity) | "© Georgia.gov" in the footer. None found on reuse. Microsoft's terms for Power BI, which serves the table, were not read. |
| `hi` | 51 | [Terms of use](https://portal.ehawaii.gov/page/terms-of-use/) | No use "for commercial purposes or in any manner likely to give the impression of official approval"; no automated access. Saved by hand from December 2026. See above. |
| `ia` | 2 | [Dataset page](https://data.iowa.gov/catalog/dataset/956) | License type "CC BY", linked to CC BY 4.0. |
| `id` | 11 | [Privacy policy](https://idaho.gov/privacy-policy/) | None found. |
| `il` | 156 | [Privacy](https://www.dhs.state.il.us/page.aspx?item=31379) | None found. |
| `in` | 835 | [Terms of use](https://www.in.gov/core/terms_of_use.html) | Personal use only, except as allowed by law. See above. |
| `ks` | 9 | [Economic and Employment Services](https://www.dcf.ks.gov/services/ees/Pages/EESpolicies.aspx) and [Kansas.gov's portal policies](https://portal.kansas.gov/portal-policies/) | "© Kansas DCF" in the footer. Kansas.gov's policies claim "The compilation (meaning the collection, arrangement and assembly) of all content on this site" for the portal's operator and do not speak of DCF's reports. None found on reuse. |
| `ky` | 138 | [Disclaimer](https://kentucky.gov/policies/Pages/disclaimer.aspx) | "© 2022 Commonwealth of Kentucky. All rights reserved." None found on reuse. The dashboard runs on the state's own Tableau server, which Tableau Public's terms (see `ut`) do not cover. |
| `la` | 30 | [Disclaimer](https://ldh.la.gov/page/disclaimer), from the Wayback Machine | "LDH supports public access to the information provided on this website." No grant. |
| `ma` | 46 | [Terms of use](https://www.mass.gov/massgov-terms-of-use), "Public records and copyright" | "Most of the public record posted on Commonwealth websites can be copied and used for any purpose." Where the Commonwealth holds the copyright, fair use only; other use needs permission from Mass.gov. See above. |
| `md` | 6 | [Statistical reports listing](https://dhs.maryland.gov/documents/?dir=Data+and+Reports/FIA/Statistical+Reports) and [Maryland.gov's terms of use](https://www.maryland.gov/terms-use) | None found. Maryland.gov's terms say "Individual state agency websites are separately maintained by the respective agency." |
| `me` | 46 | [Policies](https://www.maine.gov/portal/policies/index.html) and [content disclaimer](https://www.maine.gov/portal/policies/disclaimer.html), read in a browser | A 2017 copyright notice, all rights reserved, on the policies page. The disclaimer covers accuracy and a copyright-complaint procedure. None found on reuse. |
| `mi` | 52 | [Policies](https://www.michigan.gov/som/footer/policies) | No copying unless the law provides; no automated access; no commercial use. Saved by hand from December 2026. See above. |
| `mn` | 7 | [About this website](https://mn.gov/portal/about-minnesota/about-mn-gov.jsp), saved by hand | "State agency authored documents are in the public domain. Copyright and access restrictions apply." |
| `mo` | 43 | [Data policy](https://mo.gov/data-policy) | Covers data.mo.gov's feeds, not these reports. None found for dss.mo.gov. |
| `ms` | 24 | [mdhs.ms.gov](https://www.mdhs.ms.gov/) | "© Copyright 2026 Mississippi Department of Human Services All Rights Reserved". None found on reuse. |
| `mt` | 356 | [Legal resources](https://dphhs.mt.gov/AboutUs/LegalResources/index) and the state's Internet Privacy and Security Policy (2023), saved by hand | None found. The dashboard runs on the state's own Tableau server, which Tableau Public's terms (see `ut`) do not cover. |
| `nc` | 86 | [Terms of use](https://www.nc.gov/disclaimer-terms-use) | Non-commercial use, "without alteration", cited. See above. |
| `nj` | 47 | [Legal statement](https://www.nj.gov/nj/legal.shtml), section F | "anyone may view, copy or distribute State information found here without obligation to the State". |
| `ny` | 5 | [OPEN-NY terms](https://data.ny.gov/download/77gx-ii52/application/pdf) | "You are welcome to freely download and use this Content"; no attribution required. |
| `oh` | 28 | [Ohio.gov policies](https://ohio.gov/privacy) and Job and Family Services' privacy statement, both copied by hand | Ohio.gov's apply to Ohio.gov alone ("jfs.ohio.gov has its own privacy statement"); JFS's covers the information it collects. None found. |
| `ok` | 1 | [Copyright and ownership](https://oklahoma.gov/okdhs/notices/copyright.html) | "all information on the Oklahoma Department of Human Services (OKDHS) Web site is in the public domain, and may be reproduced, published or otherwise used without the permission of OKDHS." The statement names the agency's old address, www.OKDHS.org. |
| `or` | 6 | [Terms](https://www.oregon.gov/pages/terms-and-conditions.aspx) | Trademarks and copyright notices only. The dashboard's [repository](https://github.com/bglass-odhs/SNAP_Dashboard_Page) has no license. |
| `pa` | 6 | [Data policy](https://data.pa.gov/data-policy) | Dataset license "Public Domain"; "offered free and without restriction"; credit asked. |
| `sc` | 26 | [Disclaimer](https://dss.sc.gov/disclaimer/) | "Copyright © 2026 South Carolina Department of Social Services". None found on reuse. |
| `sd` | 236 | [KB0010221](https://www.sd.gov/bit?id=sdrs_kb_article_view&sysparm_article=KB0010221) | "Anyone may view, copy or distribute information found on the State's website for personal or informational use". |
| `tn` | 94 | [SNAP statistics](https://www.tn.gov/humanservices/for-families/supplemental-nutrition-assistance-program-snap/snap-statistical-information.html) | "The Excel spreadsheets are the property of the Tennessee Department of Human Services. It is unlawful for any person or entity knowingly to alter or falsify the data contained herein." |
| `tx` | 58 | [Policies](https://www.hhs.texas.gov/policies-practices-privacy) | Noncommercial and nonprofit use; unaltered; a statement that no state endorses the copy; HHSC named as source with its web address and the date copied. |
| `ut` | 3 | [Tableau's terms of service](https://www.tableau.com/tos), the Department of Workforce Services' [grant notice](https://jobs.utah.gov/wi/resources/etagrantlang.html), and [Utah.gov's terms](https://www.utah.gov/disclaimer.html) | Tableau Public's terms: content on "publicly accessible areas of the Service" is licensed to "all users of the Service" to "use, distribute, reproduce" it. The department's notice for "Workforce products" funded by a U.S. Department of Labor grant: non-commercial internal or personal use; "All other uses require the prior authorization of the copyright owner." Utah.gov's terms: "Anyone may view, copy, or distribute information found within these web pages" for "personal or informational use", if unmodified. Read here as governed by Tableau's license: the department published the workbook to Tableau Public under those terms, and the notice covers the grant-funded products of its Workforce Research and Analysis Division, while the workbook's listed author is "Utah DWS Management Information Systems". |
| `va` | 75 | [Web policy](https://www.dss.virginia.gov/general-info/web-policy/) | "You may use content under fair use. For other uses, email webdev@dss.virginia.gov." |
| `vt` | 20 | [Economic Services data page](https://dcf.vermont.gov/esd/resources/data) and [Vermont.gov's policies](https://www.vermont.gov/policies), read in a browser | None found on reuse. The policies restrict photographs only. |
| `wi` | 18 | [Policies](https://www.wisconsin.gov/Pages/Policies.aspx) | "for the noncommercial use of the general public"; beyond fair use, "seek permission". See above. |

"Files" counts the files in this repository under each directory on
2026-12-11. For `bls_laus_county` those are the LAUS code and series
files; the data file itself is not stored (see Rules).

## History

This repository was split from the panel's repository on 2026-10-29. Its
history is the history of `data/raw/` there, rewritten with `git filter-repo`
to this root; the one record-level file is absent from every commit.
