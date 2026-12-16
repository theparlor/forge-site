# Agent handoff: fleet-standards-2026-12-16

- Status: complete
- Provider/agent: claude
- Objective: Close the gaps the 2026-12-16 fleet standards audit found in this repo: a lint check that gates the land, the glyph in the README, a root context index, and a declared product class.
- Worktree and branch: `../forge-site-wt-2026-12-16-fleet-standards-2026-12-16`, `agent/claude/2026-12-16-fleet-standards-2026-12-16`
- Base and head commits: base `545a391`; head recorded at merge.
- Owned paths: `tools`, `tests`, `CONTEXT.md`, `README.md`, `.intent/INTENT.md`, `.gitignore`, `.agents/repository-policy.json`
- Changed paths: `tools/site_lint.py` (new), `tests/test_site_lint.py` (new), `CONTEXT.md` (new), `.intent/INTENT.md` (new), `README.md` (one em dash replaced with a colon), `.gitignore` (one line: `__pycache__/`), `.agents/repository-policy.json` (two `pre_land` entries added)
- Canonical inputs: `index.html`, `robots.txt` and `README.md` as they stood at the base commit; the fleet bar of 2026-12-16 (session kit 49)
- Generated outputs: none
- External reads: the harness-discipline spec (section 2.5) for the class and compliance fields; the Witness source index hook for the `witness_actions` line
- External writes: none
- Checks and results: `python3 tools/site_lint.py` exit 0 (7 files checked); `python3 -m unittest discover -s tests -q` 23 tests, OK. Before the README fix the same lint exited 1 on `README.md:2: em dash`, and the test of the committed site failed for the same reason. On a copy of the real files, each of five breaks (robots meta removed, meta changed to index, `&middot;` changed to `&mdash;`, robots rule emptied, em dash put back in the README) made the lint exit 1.
- Decisions made: The class and compliance block lives in `.intent/INTENT.md`, one place, with `witness_actions: none` and its reason beside it, because the Witness source index reads that file. The repo is declared document-shaped: the lint and its tests are a land gate, not a product entry point. The lint also refuses a machine home path, since the repo is public. Arrows are refused as a whole block, with no list-marker exception, because this page has no use for one.
- Unresolved risks or decisions: Handoff enforcement (`"handoff": {"enforce": true}`) is not switched on here; that is a fleet-wide policy choice. The three earlier handoffs keep their blank fields as records of past lands. The README names two internal products and two decision numbers on a public repo; that wording was already public and is left as it was.
- Signal: none, each decision above is written into `.intent/INTENT.md` and `CONTEXT.md` in this same change, and the open item (handoff enforcement) is held by the fleet audit that asked for this work.
- Safest next action: none needed. When the launch decision is made, change the noindex rule in `tools/site_lint.py` and its tests in the same land as the page.
