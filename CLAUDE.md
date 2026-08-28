# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file shopping list web app: `index.html` contains all markup, CSS, and JavaScript with zero dependencies and no build step. Open the file in a browser to run it.

## Architecture

- **State**: one array `items` of `{ id, name, done }`, persisted to `localStorage` under key `shopping-list-items`. `load()` tolerates missing/corrupt JSON by returning `[]`.
- **Rendering**: `render()` clears `#list` and rebuilds every `<li>` from scratch on each mutation, re-binding checkbox/delete listeners each time. There is no diffing and no per-item DOM update path — every add/check/delete calls `save()` then `render()`.
- **Empty state** (`#empty`) and the completion counter (`#count`, e.g. `1 / 3 완료`) are derived in `render()`, not stored.
- `#clearDone` removes only `done` items; the trailing `✕` button removes one item by `id`.

## Testing

Automated testing is done through the Playwright MCP server (see `TEST_RESULTS.md` for the last run). Key constraints:

- Playwright blocks the `file://` protocol. Serve over HTTP first: `python -m http.server 8765`, then navigate to `http://localhost:8765/index.html`.
- Because `render()` rebuilds the list, accessibility-snapshot element refs go stale after any mutation — re-snapshot before each interaction.
- Reset between test runs with `localStorage.clear()` via `browser_evaluate`, then reload.
- Verify each action against **both** the DOM and `localStorage` — they should always agree.

## Secrets & MCP

`.env` (gitignored) holds `GITHUB_PAT_KEY`. The `github` MCP server is configured to reference it as `${GITHUB_PAT_KEY}` rather than embedding the token. Claude Code only expands the `${VAR}` brace form, and only if the variable is present in the shell environment when `claude` launches — `.env` is not auto-loaded.
