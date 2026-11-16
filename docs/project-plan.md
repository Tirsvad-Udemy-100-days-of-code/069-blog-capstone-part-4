# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006], [MIL-007], [MIL-008], [MIL-009] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Proposed | Jens Tirsvad Nielsen | AI as stand-in for S01 | Scope amended: the application code is in scope (S01 corrected the first prompt) | [3028e2d] |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Accepted on a Go review, RC-010; autonomous, not independent | [3028e2d] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-009 with its schedule row, scope coverage, dependency, risk and Gantt entries; recorded the domain, the open pull request #48, the prompt log, the missing workflow file, the traceability matrix and the unchanged suppression markers in the Planning Assumptions and Open Issues; replaced `synced` and `not yet synced` in the milestone column of the eight earlier gateways with links to their milestones on the git host; updated the Purpose; set the domain to education; reviewed in autonomous mode, not independent<br>Reviewed in RC-024: Go | [5ae9dfd] |

---

## Purpose

Schedule the phases that build the Day 69 blog, document it with real screenshots, and publish the README and the three-language wiki. The first three gateways (setup, README, wiki) are done and merged; the scope was then widened to include the application code (S01 corrected the first prompt), which adds gateways MIL-004 to MIL-008. The last gateway, [MIL-009], brings the finished project to the baseline of the framework and changes no behaviour of the program.

## Planning Assumptions

- The plan starts 2026-11-11 and ends by 2026-11-30, the duration constraint in [BC-001] (Constraints). The first end date, 2026-11-16, covered documentation only.
- Each phase is one branch and one pull request that closes its issues (source: the request of S01).
- S01 owns and reviews every phase; in autonomous mode the AI acts as stand-in reviewer and records it (source: AGENTS.md, Modes).
- The baseline gateway MIL-009 starts 2026-11-16 and ends 2026-11-30, the end date of the plan (source: [BC-001], Constraints). It brings the finished project to the baseline of the framework, a decision of S01. The decision dates of the eight earlier gateways stay as they were, so the end date of the plan does not move.
- For MIL-009 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints and Risks).
- The PO language is English; the domain is IT until [MIL-009] and education since.
- The course starter and solution are not available, and the Day 67 repository holds no code, so the blog is written from the lecture description with the assignment's route and function names (source: the request of S01).
- Code is written with Clean Architecture and an MVVM-style presentation, recorded in an ADR in MIL-004; the screens follow the Start Bootstrap Clean Blog look of the lecture.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Project setup | [MIL-001] | 2026-11-11 to 2026-11-12 | 2026-11-12 | S01 | none (configuration tasks) | Repository metadata and configuration | [Milestone 434][ms-434] |
| README | [MIL-002] | 2026-11-12 to 2026-11-13 | 2026-11-13 | S01 | none (documentation tasks) | README with step illustrations | [Milestone 435][ms-435] |
| Wiki | [MIL-003] | 2026-11-13 to 2026-11-16 | 2026-11-16 | S01 | none (documentation tasks) | Wiki in en, da, ms | [Milestone 436][ms-436] |
| Blog foundation | [MIL-004] | 2026-11-12 to 2026-11-17 | 2026-11-17 | S01 | none (tasks follow the lecture steps) | Posts blog with create, edit, delete; architecture ADR | [Milestone 437][ms-437] |
| Users and login | [MIL-005] | 2026-11-17 to 2026-11-20 | 2026-11-20 | S01 | none | Register, login, logout, flash messages | [Milestone 438][ms-438] |
| Authorisation and relations | [MIL-006] | 2026-11-20 to 2026-11-24 | 2026-11-24 | S01 | none | admin_only, author relation, 403 | [Milestone 439][ms-439] |
| Comments and Gravatar | [MIL-007] | 2026-11-24 to 2026-11-27 | 2026-11-27 | S01 | none | Comments and avatars | [Milestone 440][ms-440] |
| Real screenshots and docs | [MIL-008] | 2026-11-27 to 2026-11-30 | 2026-11-30 | S01 | none | Screenshots in Docker; README and wiki updated | [Milestone 441][ms-441] |
| Framework baseline | [MIL-009] | 2026-11-16 to 2026-11-30 | 2026-11-30 | S01 | none (technical tasks) | Branch `mil-009-framework-baseline` merged: the adopted framework release, the README, project URL metadata, `.editorconfig`, `.env.example`, the screenshot tool, the traceability matrix and review records | [Milestone 590][ms-590] |

```plantuml
@startgantt
Project starts 2026-11-11
[Project setup] starts 2026-11-11 and ends 2026-11-12
[README] starts 2026-11-12 and ends 2026-11-13
[Wiki] starts 2026-11-13 and ends 2026-11-16
[Blog foundation] starts 2026-11-12 and ends 2026-11-17
[Users and login] starts 2026-11-17 and ends 2026-11-20
[Authorisation and relations] starts 2026-11-20 and ends 2026-11-24
[Comments and Gravatar] starts 2026-11-24 and ends 2026-11-27
[Real screenshots and docs] starts 2026-11-27 and ends 2026-11-30
[Framework baseline] starts 2026-11-16 and ends 2026-11-30
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Repository description and topics; `pyproject.toml`, `.gitignore`, `Doxyfile` | [MIL-001] |
| README, step images, `.venv` instructions | [MIL-002], updated in [MIL-008] |
| Wiki in three languages | [MIL-003], updated in [MIL-008] |
| Blog application: posts, users, authorisation, relations, comments, Gravatar, with tests | [MIL-004], [MIL-005], [MIL-006], [MIL-007] |
| Real screenshots from a container | [MIL-008] |
| opengrep scan before push | All gateways |
| The baseline: framework release, README, project URL metadata, editor settings, environment template, screenshot tool, traceability matrix, review records (objective 8) | [MIL-009] |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003
MIL-001 → MIL-004 → MIL-005 → MIL-006 → MIL-007 → MIL-008 → MIL-009
```

A No-Go on a gateway moves every later gateway by the rework time and may move the end date of 2026-11-30; S01 decides any move of the end date.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The blog must be written without the course starter (BC-001 risk 1) | More effort than a lecture add-on | MIL-004 builds the Day 67 level first; the assignment's names are kept |
| Browser screenshots need a container, not the host desktop | MIL-008 is delayed | Reuse the Docker screenshot approach of the Day 63 project; stop after three failed rounds |
| New runtime dependencies (BC-001 risk 2) | S03 expectations | Only the lecture's packages |
| A continuous integration (CI) check fails on the pull request of [MIL-009] | The merge is delayed past 2026-11-30 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 7 of [BC-001]) |

## Open Issues

- The Clean Blog template files are reused from the Day 59 project (MIT licence, with its notice); S01 may replace them.
- Domain: since [MIL-009] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, the milestones MIL-001 to MIL-008, ADR-0001 and the review records RC-001 to RC-022) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each.
- The git host also has the open pull request #48 (framework submodule URL in lowercase); the baseline delivers the same change in the pull request of MIL-009. The baseline does not close #48 on the host; S01 decides what happens to it after the merge.
- The prompt log `docs/ai-prompts/` is listed in `.gitignore` and not tracked; MIL-009 keeps its prompt log in a new session folder there.
- The project has no workflow file of its own; the pull request of MIL-009 is the first one that the shared CI checks of the git host run on.
- Traceability matrix TM-001 existed before MIL-009; the framework has no quality checklist for it, so it has no review record of its own and its Last Reviewed column names the records of the documents it lists. Its link definitions to the review records RC-008 to RC-015 pointed to `reviews/reviews/...`; MIL-009 corrects the paths.
- The milestones of MIL-001 to MIL-008 exist on the git host (434 to 441) and are still open with all their issues closed, while this plan said `synced` or `not yet synced`; the milestone column now links them. The baseline does not close them.
- Suppression markers that exist already and are not changed by the baseline: `nosemgrep` comments in `src/blog/presentation/templates/index.html` and `post.html` (Django CSRF rule on the Jinja delete forms, which carry a Flask-WTF token) and in `scripts/screenshots/capture_screenshot.py` (subprocess audit with fixed commands). S01 decides whether to replace them with code changes.
- No SQLite database file is tracked (`instance/` and `*.db` are ignored), and no secret is in the repository: the secret key comes from the optional environment variable `BLOG_SECRET_KEY`, and without it a random key is made at each start. The testing configuration holds a fixed key `testing-only-not-a-secret` that is used by the tests only.
- The `description` in `pyproject.toml` still says "this milestone: posts without users" from the first milestone; the baseline leaves the text unchanged.
- The development server of the program binds to 127.0.0.1 and has no debug mode; MIL-009 changes none of this.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-project-setup.md
[MIL-002]: ./milestones/mil-002-readme.md
[MIL-003]: ./milestones/mil-003-wiki.md
[MIL-004]: ./milestones/mil-004-blog-foundation.md
[MIL-005]: ./milestones/mil-005-users-and-login.md
[MIL-006]: ./milestones/mil-006-authorisation-and-relations.md
[MIL-007]: ./milestones/mil-007-comments-and-gravatar.md
[MIL-008]: ./milestones/mil-008-screenshots-and-docs.md
[335e45c]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/commit/335e45c12d38b764705336eefde51af3c16930b2
[3028e2d]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/commit/3028e2d2f42bac50beb12082513c6319e62eca74
[ms-434]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/434
[ms-435]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/435
[ms-436]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/436
[ms-437]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/437
[ms-438]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/438
[ms-439]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/439
[ms-440]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/440
[ms-441]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/441
[MIL-009]: ./milestones/mil-009-framework-baseline.md
[ms-590]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/milestone/590
[5ae9dfd]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/069-blog-capstone-part-4/commit/5ae9dfded95d5dbe82dcba5d8e288280311f559e
