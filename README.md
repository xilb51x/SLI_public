# SLI_public

README v1.0 — updated Dec 16 2026

**What it is:** a thinkScript study (thinkorswim charting language), file `SLI`. It builds 21-period Bollinger-style bands (21-bar average plus/minus 2 standard deviations), rising/falling band flags, entry-condition scores and on-chart labels. Public copy; the private working copy is `xilb51x/SLI_TOS`.

**Status:** Legacy (2020), not maintained. Last content commit Sep 11 2020. Nothing runs from this repo.

## Files
| File | What it holds |
|---|---|
| `SLI` | The thinkScript study (about 700 lines) |
| `CHANGELOG.md` | Change history |
| `docs/KNOWLEDGE_TRANSFER.md` | Full handoff doc |
| `CLAUDE.md` | Rules for AI coding partners |

## How to use
1. In thinkorswim, open Charts > Studies > Edit studies > Create.
2. Paste the contents of `SLI`, name the study, and save.
3. Add it to a chart and confirm it compiles and plots.

Charting code only: no orders, no secrets, no tests. Public repo: keep it free of private data. Do not change the script or its visibility without James's OK.

See the [knowledge-transfer doc](docs/KNOWLEDGE_TRANSFER.md) for the full handoff.
