# Review Record: Wiki against QC-WIKI-001

## Metadata
| Key | Value |
| --- | --- |
| ID | RC-026 |
| CrossReference | [WIKI], [QC-WIKI-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial review record; verdict Go (autonomous, not independent) | [3510e8a] |

---

## Artifact Under Review

- Instance reviewed: [WIKI]
- Checklist used: [QC-WIKI-001]
- Scope: full review
- Language and domain: en, da, ms / education (a wiki is not an artifact with Language and Domain rows)
- Language reviewer: none (the stand-in reads English and knows the education domain)
- Mode: autonomous, not independent (AI as stand-in for S01)

## Checklist Results

| # | Criterion | Status | Evidence/Notes |
| --- | --- | --- | --- |
| 1 | The wiki has a `_Sidebar.md`, because the host lists subpages only through it | Pass | docs/wiki/_Sidebar.md exists. |
| 2 | The sidebar starts with the wiki's title in bold, then one list of the pages in the primary language (English), `Home` first | Pass | The sidebar starts with the wiki title in bold (Blog Capstone Part 4 (Day 69)), then one list of the seven English pages with Home first. |
| 3 | The page list holds a link to every English page of the wiki, and no link points to a page that does not exist | Pass | The list links Home and Step-1 to Step-6; each of these files exists in docs/wiki/, no other English page exists, a script found no broken link between pages, and the published wiki has the same pages (read back from the host). |
| 4 | A `**Related**` section follows the page list only when the wiki has related wikis (for example the checklists wiki for a framework wiki); each entry is a link to that wiki's Home. A wiki with nothing related has no such section | Pass | The wiki has no related wiki, so the sidebar has no Related section. |
| 5 | A `**Languages**` section is the last section of the sidebar. It has one line per language, the language written in that language, linking to that language's `Home` page | Pass | The Languages section is the last section of the sidebar and has one line each for English, Dansk and Bahasa Malaysia, linking to Home, Home-da and Home-ms. |
| 6 | The sidebar does not repeat the page list per language | Pass | The page list appears once. |
| 7 | A sidebar produced by a generator carries a comment that says so and names the generator; the generator is changed, not the page | N-A | The sidebar is written by hand; no generator produces it. |
| 8 | The wiki has a `Languages` line on each page (criterion 11), so the sidebar is not the only way to switch language | Pass | Each page has the language line as its first line. |
| 9 | Every wiki exists in English and, as a minimum, in the language the project's registry names as the PO language; further languages are added on top, never instead of English | Pass | English (the PO language) exists, with Danish and Bahasa Malaysia on top. |
| 10 | Every English page has a page in each other language of the wiki: the page sets are identical | Pass | Each of the seven English pages has a Danish (-da) and a Malay (-ms) page; the three sets are identical (21 pages, plus the sidebar). |
| 11 | Every page starts with the language line, with the current language in bold and a link to the same page in each other language | Pass | Every page starts with the language line with the current language in bold and a link to the same page in each other language (checked by a script). |
| 12 | A page in a language other than English is named `<Page>-<code>.md`, with a BCP 47 code; English has no suffix | Pass | Danish pages end in -da.md and Malay pages in -ms.md; English pages have no suffix. |
| 13 | Code blocks, commands, file names and IDs stay in English in every language | Pass | The fenced code blocks of each English page were compared mechanically with the Danish and the Malay page; every command, file name and URL in them stays English. |
| 14 | The sidebar, every page and every link were checked on the published wiki after the change, not only in the repository | Pass | The 22 files of `docs/wiki/` were compared one by one with the pages read from the host API and are identical, and the images that the pages embed return HTTP 200 on the host, so the sidebar, every page and every link target (page names) exist on the published wiki; this milestone changes no wiki file. |
| 15 | A change to the layout rules (sections, order, naming) is made in the generator or template and in this checklist's source rules together | N-A | No generator or template exists for this wiki, so no layout rule changes. |
| 16 | The wiki folder (`docs/wiki/`) is flat: every page, `Home.md` and `_Sidebar.md` included, is directly in it, and languages are told apart by file name, never by a subfolder | Pass | All pages and `_Sidebar.md` are directly in docs/wiki/; no subfolder exists (the images are in docs/images/ and are shown by their URL on the host). |

## Overall Verdict

Go — every Mandatory criterion passes. No wiki file changes in this milestone; before the merge all 22 files (21 pages and the sidebar) of `docs/wiki/` were compared with the published wiki on the host and are identical, and the published wiki is read back once more after the merge. This review applies the checklist of the adopted framework release to the wiki that RC-022 reviewed against an earlier release.

## Action Items

| Action | Owner | Due |
| --- | --- | --- |
| No open action | S01 | 2026-11-30 |

---

[WIKI]: ../../wiki/
[QC-WIKI-001]: ../../../framework/qc/artifacts/qc-wiki.md
[3510e8a]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/commit/3510e8a6768c2ae0f9d2bb093b1aed036bab5093
