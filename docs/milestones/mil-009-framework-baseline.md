# Milestone 9: Framework baseline

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-009 |
| CrossReference | [BC-001], [PP-001], [MIL-008] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version; accepted with the Go verdict of the review record (autonomous, not independent) | [5ae9dfd] |

---

## Purpose

This gate decides whether the project has the baseline of the framework: the adopted framework release, the README in the framework template with an appendix that lists only the documents of the repository, project URL and licence metadata, the editor settings of the baseline, the environment template of the framework with the variable of the program, a screenshot tool that passes the shared checks and runs as an unprivileged user, an updated traceability matrix, a passing test suite, an updated plan and reviewed documents, merged to the default branch with a green build. The wiki in English, Danish and Bahasa Malaysia already has a sidebar in the framework's shape and the language line on the first line of each page; this gate checks it again against the current checklist and does not change a page. The work is delivered on the branch `mil-009-framework-baseline` and one pull request. It changes no behaviour of the program.

## Deliverable

A merged pull request that holds: the updated Business Case, Project Plan, Artifact Registry and Traceability Matrix, this milestone and the review records of the changed documents and of the wiki; the README without the private framework files in its appendix; `pyproject.toml` with the author and the project URLs; `.editorconfig` and `.env.example` of the framework baseline; the formatted screenshot script and the image of the screenshot tool with an unprivileged user; and the framework release adopted by the project. The program (`src/`), the tests (`tests/`), the screenshots (`docs/images/`) and the wiki pages do not change.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | BC-001, PP-001 and MIL-009 each have an `Accepted` Version History row and a review record, and the wiki has a review record | Verdict `Go` | Any missing or `No-Go` |
| 2 | `python -m pytest` runs (the tests use an in-memory database and need no network) and `git diff origin/main --stat -- src tests docs/images docs/wiki` lists nothing | Exit code 0 and an empty list | Any failure or any change |
| 3 | `docs/wiki/` has `_Sidebar.md` and the seven English pages (Home and Step-1 to Step-6) in en, da and ms (21 pages), directly in the folder, each page starting with the language line, and the sidebar has the title, one list of the English pages and the Languages section last; the published wiki is the same as the folder | 21 pages, the sidebar and the same content on the host | A page or language missing, a subfolder, a sidebar of another shape or a difference on the host |
| 4 | `framework/scripts/check-readme.sh`, `framework/scripts/check-languages.sh` and `framework/scripts/check-editorconfig.sh` run, and `shfmt -d scripts/screenshots/*.sh` lists no difference | Exit code 0 and no difference | Any finding |
| 5 | `pyproject.toml` requires a setuptools release that reads the SPDX licence expression, keeps the licence files, and sets the author and the project URLs for the repository, the documentation and the issue tracker | All set | Any missing |
| 6 | `.env.example` is tracked and holds empty placeholders only: the framework tokens and the environment variable of the program (`BLOG_SECRET_KEY`); `git ls-files .env '*.db'` is empty | Present, no real value, nothing listed | Missing, a real value present, `.env` or a database file tracked |
| 7 | `docs/sqa/traceability-matrix.md` lists every document of the project, MIL-009, the architecture decision and the wiki included, with its upstream and downstream links and its last review | One row per document | A document missing |
| 8 | The image of the screenshot tool (`scripts/screenshots/Dockerfile.screenshots`) sets an unprivileged `USER`, builds, and the tool takes screenshots into a scratch output folder | Image builds, screenshots are written, `USER` is not root | Build fails, no screenshot or the user is root |
| 9 | All CI checks of the pull request | Green | Red or pending |
| 10 | The pull request carries one `Closes #N` line per task of this milestone | Every issue is closed after the merge | An issue stays open |

## Dependencies

| Depends on | Reason |
| --- | --- |
| [MIL-008] accepted | Documents and baselines the finished program, its tests, its README, its screenshots and its wiki |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| Objectives 1 to 7, success criteria 1 to 6 | Criterion 2 (the behaviour is unchanged and its tests pass) |
| Objective 8 | Criteria 1, 3, 4, 5, 6, 7, 8 and 10 (documents, wiki, README, metadata, environment template, traceability matrix, screenshot tool and issues) |
| Success criterion 7 | Criteria 1, 2, 3, 4 and 9 |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S01 (AI as stand-in, autonomous mode, not independent) |

## Target Date

2026-11-30: the end date of the plan, as the Business Case constraint for this milestone requires.

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Adopt the framework release | Move the `framework/` submodule to the newest release, track `.gitmodules` (lowercase repository URL), install the skills and hooks, add the framework baseline `.editorconfig` and bring `.env.example` to the framework's template with the variable of the program, so the project follows the same rules as the other projects of the portfolio. | No | BC-001 objective 8 |
| 2 | Update and review the planning documents | Add this milestone to the Business Case, Project Plan, Artifact Registry and Traceability Matrix, set the domain of the changed documents and of the registry to education, name the PlantUML server in the Artifact Registry, link the milestones of the earlier gateways and review each changed document against its QC checklist, so the plan-first gate is met. | No | BC-001 objective 8 |
| 3 | Check the wiki against the current checklist | Compare the pages and the sidebar with the wiki checklist of the adopted framework release, read the published wiki back from the host and add a review record for the wiki. No page changes. | No | BC-001 objectives 2 and 8 |
| 4 | Bring the README to the framework template | Keep the text of the README, describe the framework files in the overview, name the licence expression and give the appendix only the documents that are in the repository, so the README is complete and checkable. | No | BC-001 objectives 1 and 8 |
| 5 | Complete the package metadata | Require a setuptools release that reads the SPDX licence expression, add the author and the repository, documentation and issue tracker URLs to `pyproject.toml`. | No | BC-001 objective 8 |
| 6 | Make the screenshot tool pass the shared checks | Format `scripts/screenshots/capture_screenshot.sh` with the indentation of the baseline `.editorconfig` and let the image of the tool run as an unprivileged user, with no change to what the tool does. | No | BC-001 objective 8 |

## Open Issues

- The program keeps the deviations from the lecture that earlier milestones decided (POST delete with a CSRF token, bleach sanitising, hand-made Gravatar URL); this baseline changes none of them.

---

[BC-001]: ../business-case.md
[PP-001]: ../project-plan.md
[MIL-008]: ./mil-008-screenshots-and-docs.md
[5ae9dfd]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/commit/5ae9dfded95d5dbe82dcba5d8e288280311f559e
