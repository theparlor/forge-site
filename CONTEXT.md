---
title: forge-site, context
type: index
maturity: draft
created: 2026-12-16
purpose: One line per file and folder of the forge-site repo, and the rules an edit here must keep
product: forge-site
---
# forge-site, context

This repo is the public page for the Forge product. The whole site is one file, `index.html`. Nothing here runs: no build step, no script on a schedule, no model call.

## What an edit here must keep

1. The page stays out of search engines until launch. `index.html` carries `<meta name="robots" content="noindex, nofollow">` in its head and `robots.txt` says `Disallow: /`. Both stay until the launch decision is made.
2. The product is the source of truth. What Forge is and does is decided in the product's own repo (`Core/products/forge/`). Copy on this page follows the product. Change the product first, then the page.
3. No em dash, en dash, arrow or ellipsis character, on the page or in the prose files, written literally or as an HTML character reference.
4. The repo is public. Nothing private goes in it: no client name, no machine path, no internal note.

`tools/site_lint.py` checks rules 1, 3 and the machine-path part of rule 4 before every land. A land is refused when it finds something.

## Files and folders

| Path | What it holds |
|---|---|
| `index.html` | The whole site: one page, styles inline, fonts from Google Fonts |
| `robots.txt` | Tells every crawler to stay out of the whole site |
| `.nojekyll` | Empty file that tells GitHub Pages to serve the files as they are |
| `README.md` | Two lines on what the repo is |
| `CONTEXT.md` | This index |
| `AGENTS.md` | Instructions for agent sessions: one worktree per session, land through the session kit |
| `.gitignore` | Session worktrees and per-machine event shards |
| `tools/` | Checks that run before a land |
| `tools/site_lint.py` | The lint: noindex meta, robots rule, banned characters, machine paths. Standard library only. Run `python3 tools/site_lint.py` |
| `tests/` | Tests of the lint |
| `tests/test_site_lint.py` | Breaks a copy of the site one way at a time and proves the lint refuses each. Run `python3 -m unittest discover -s tests -q` |
| `.agents/` | The session kit: session commands, hooks, the repository policy (which names the two pre-land checks), task records and handoffs |
| `.intent/` | The repo's intent file and the records of retired branches and worktrees |
| `.intent/INTENT.md` | What the repo is for, its class (document-shaped) and why it has no test suite or telemetry of its own |
| `.intent/retirements/` | One ledger and one manifest per retired branch or worktree; nothing listed there is lost |
