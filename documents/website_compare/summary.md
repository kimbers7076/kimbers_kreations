# Website Directory Comparison Summary

Date: 2026-07-30

## Scope

This report compares:

- Legacy website: `/home/kimberly/Kimbers_Kreations_Website`
- Repository website: `/home/kimberly/kimbers_kreations/website`

All paths were compared relative to those roots. Absolute root prefixes were
not treated as differences.

The existing inventory and date reports were preserved without being
overwritten. They were validated against the live directories before this
summary was created.

## Results

| Measure | Legacy | Repository |
| --- | ---: | ---: |
| Total regular files | 15,927 | 15,927 |
| Files only in this directory | 0 | 0 |
| Files present in both directories | 15,927 | 15,927 |
| Same-name files with different content | 0 | 0 |

### Files existing only in legacy

None.

### Files existing only in repository

None.

### Files existing in both

All 15,927 regular files have the same relative paths in both directories.

### Files that differ

None. A recursive byte-content comparison found no differing files.

### SHA-256 verification

SHA-256 manifests were calculated for every same-name regular file. All 15,927
hashes match, with zero hash differences.

The normalized timestamp reports also match.

## Completeness

Neither directory is more complete. They contain identical relative regular
file inventories and identical file content, including tracked source files,
Git metadata, ignored generated files, and local machine-specific files.

The directories are separate physical copies at different absolute paths.

## Recommended migration strategy

No migration or project change should be performed as part of this
documentation task.

The comparison provides no content-based reason to prefer one source over the
other. If repository policy designates
`/home/kimberly/kimbers_kreations/website` as the source, use a clean Git clone
of its committed history rather than recursively copying the working
directory. This avoids migrating ignored local artifacts such as `.venv`,
caches, coverage data, bytecode, and machine-specific Git operational files.
Handle `.env` only under separate explicit authorization.

Before any later migration, verify that the destination is empty and stop if
it is not. During this documentation pass,
`/home/kimberly/kimbers_kreations/kimbers_kreations_website` was found to be
non-empty. It was not modified, removed, renamed, or reconciled by this task.

## Existing reports

- `legacy_website_files.txt`
- `repo_website_files.txt`
- `legacy_dates.txt`
- `repo_dates.txt`
- `directory_diff.txt`
- `file_list_diff.txt`

`directory_diff.txt` is empty because the live directory contents match.
`file_list_diff.txt` contains absolute-path-prefix differences; those prefixes
are not meaningful file differences.
