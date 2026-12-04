# Knowledge Transfer: SLI_public

_Last updated: 2026-12-04 12:40 ET by CTO Assistant 1_

_Public repo: this document intentionally lists no private identifiers, box paths or secret inventory._

## Purpose and architecture
Public repo holding one file, `SLI`: a thinkScript study (thinkorswim charting language) from Sep 2020. It computes 21-period Bollinger-style bands, rising/falling band flags and on-chart labels. Private working copy: `xilb51x/SLI_TOS`. Intended audience and distribution: unknown.

## Where it runs
| Component | Host | Schedule | Function / job id |
|---|---|---|---|
| (none) | Nothing runs from this repo; the script is pasted into a thinkorswim chart study by hand | none | none |

## Data stores
| Store | Table / path | What it holds | Backup location |
|---|---|---|---|
| GitHub | this repo | the files themselves | this repo (GitHub is the backup) |

## Secrets (names and paths only, never values)
None. This repo holds no secrets and needs none. Never commit any.

## How to run and test
No automated tests. Paste into thinkorswim's Study editor and confirm it compiles.

## Rollback
Docs-only changes: `git revert` the commit. Content files are plain text, so any older version is recoverable from git history.

## Current status and known gotchas
Static, dormant since 2020-09-11. Public repo: keep it free of private data.

## Owners and users
Owner: James. No bot consumes it.

## AI bridge (handoff for Claude, ChatGPT, or another AI)
Read `SLI`. Nothing to deploy. Do not change the public script or its visibility without James's OK.
