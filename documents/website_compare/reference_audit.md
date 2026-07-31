# Website Location Reference Audit

Date: 2026-07-30

## Scope and method

Repository root:

`/home/kimberly/kimbers_kreations`

Canonical website directory:

`/home/kimberly/kimbers_kreations/kimbers_kreations_website`

Reference tokens used below:

- `OLD_LEGACY_ROOT` =
  `/home/kimberly/Kimbers_Kreations_Website`
- `OLD_REPOSITORY_ROOT` =
  `/home/kimberly/kimbers_kreations/website`
- `CANONICAL_ROOT` =
  `/home/kimberly/kimbers_kreations/kimbers_kreations_website`

The audit searched the entire repository byte content, including hidden,
ignored, generated, and binary files. Compressed Git object contents were
searched as stored bytes. Searches covered exact absolute paths, path-like
uses of `website`, and case-insensitive standalone uses of the word
`website`.

The output file `reference_audit.md` did not exist during the search and is
therefore excluded from its own occurrence totals to avoid a self-referential
result.

The two old directories were confirmed absent before the audit.

## Totals

| Result | Count |
| --- | ---: |
| Old-location references found | 95,569 |
| References updated | 0 |
| References intentionally left unchanged | 95,568 |
| References requiring manual review | 1 |

No functional source-code, build, deployment, test, or script reference
requires an update.

## Every old-location reference found

Each line in each listed range contains exactly one occurrence. The ranges
therefore enumerate every occurrence without repeating tens of thousands of
historical inventory lines in this report.

| Classification | File | Line number(s) | Occurrences | Old reference | New reference | Decision and reason |
| --- | --- | ---: | ---: | --- | --- | --- |
| Documentation | `documents/website_compare/legacy_website_files.txt` | 1-15927 | 15,927 | `OLD_LEGACY_ROOT` | None | Intentionally unchanged. This is the historical legacy inventory. |
| Documentation | `documents/website_compare/legacy_dates.txt` | 1-15927 | 15,927 | `OLD_LEGACY_ROOT` | None | Intentionally unchanged. These are historical legacy timestamps. |
| Documentation | `documents/website_compare/file_list_diff.txt` | 4-15930 | 15,927 | `OLD_LEGACY_ROOT` | None | Intentionally unchanged. These are the removed/legacy side of the historical comparison. |
| Documentation | `documents/website_compare/repo_website_files.txt` | 1-15927 | 15,927 | `OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. This is the historical repository-directory inventory. |
| Documentation | `documents/website_compare/repo_dates.txt` | 1-15927 | 15,927 | `OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. These are historical repository-directory timestamps. |
| Documentation | `documents/website_compare/file_list_diff.txt` | 15931-31857 | 15,927 | `OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. These are the repository-directory side of the historical comparison. |
| Documentation | `documents/website_compare/summary.md` | 9 | 1 | `OLD_LEGACY_ROOT` | None | Intentionally unchanged. It identifies the historical comparison source. |
| Documentation | `documents/website_compare/summary.md` | 10, 66 | 2 | `OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. The report documents the source used for the completed comparison and migration. |
| Other | `kimbers_kreations_website/.git/logs/HEAD` | 1 | 1 | `clone: from OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. This is Git reflog history, not runtime configuration. |
| Other | `kimbers_kreations_website/.git/logs/refs/heads/main` | 1 | 1 | `clone: from OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. This is Git reflog history, not runtime configuration. |
| Other | `kimbers_kreations_website/.git/logs/refs/remotes/origin/HEAD` | 1 | 1 | `clone: from OLD_REPOSITORY_ROOT` | None | Intentionally unchanged. This is Git reflog history, not runtime configuration. |
| Configuration | `.git/info/exclude` | 7 | 1 | `/website/` | None | Left unchanged for manual review. The old directory is absent, so this stale local-only ignore rule is harmless. The required `/kimbers_kreations_website/` rule already exists on line 8. Removing the stale rule is not required for repository operation. |

## Classification summary

| Classification | Occurrences | Updated | Intentionally unchanged | Manual review |
| --- | ---: | ---: | ---: | ---: |
| Documentation | 95,565 | 0 | 95,565 | 0 |
| Source Code | 0 | 0 | 0 | 0 |
| Configuration | 1 | 0 | 0 | 1 |
| Build | 0 | 0 | 0 | 0 |
| Deployment | 0 | 0 | 0 | 0 |
| Test | 0 | 0 | 0 | 0 |
| Script | 0 | 0 | 0 | 0 |
| Other | 3 | 0 | 3 | 0 |
| **Total** | **95,569** | **0** | **95,568** | **1** |

## Intentionally unchanged non-location uses of “website”

The following matches were reviewed and excluded from the old-location totals
because they name the product, describe a website, or identify the GitHub
repository. They are not filesystem references.

| File | Line number(s) | Reason left unchanged |
| --- | ---: | --- |
| `documents/website_compare/summary.md` | 1 | Report title. |
| `kimbers_kreations_website/README.md` | 1, 3, 30 | Product title and ordinary prose describing the public website. |
| `kimbers_kreations_website/README.md` | 166 | Correct GitHub repository name and URL. |
| `kimbers_kreations_website/pyproject.toml` | 2 | Correct Python project name. |
| `kimbers_kreations_website/uv.lock` | 391 | Locked form of the correct Python project name. |
| `kimbers_kreations_website/.git/config` | 7 | Correct GitHub remote URL. |
| `kimbers_kreations_website/.git/FETCH_HEAD` | 1 | Correct GitHub remote fetch record. |

## Decision

No reference met the rule “must be updated for the repository to function
correctly,” so no existing project or repository file was changed.

The sole manual-review item is the harmless local-only `/website/` exclusion.
It should be removed only if the repository owner explicitly wants that local
Git metadata cleanup; changing it is not part of the required migration audit.

## Verification

PostgreSQL was already running and healthy.

| Command | Result |
| --- | --- |
| `uv lock --check` | Pass; 62 packages resolved and the lockfile is current. |
| `uv run ruff format --check .` | Pass; 28 files already formatted. |
| `uv run ruff check .` | Pass; no lint errors. |
| `uv run djlint templates --check` | Pass; 4 templates checked and no updates required. |
| `uv run mypy .` | Pass; no issues in 12 source files. |
| `docker compose config --quiet` | Pass; Compose configuration is valid. |
| `python manage.py check --settings=config.settings.test` | Pass with two existing Treebeard compatibility warnings. |
| `python manage.py makemigrations --check --dry-run --settings=config.settings.test` | Pass; no model changes detected. The same two existing Treebeard warnings were emitted. |
| `pytest` | Pass; 9 tests passed and coverage was 100%, exceeding the required 80%. |

The three commands that loaded `.env` through `uv --env-file` also emitted an
existing parser warning for the unquoted `WAGTAIL_SITE_NAME` value containing
a space. The value was not displayed or modified by this audit, and the
commands completed successfully.
