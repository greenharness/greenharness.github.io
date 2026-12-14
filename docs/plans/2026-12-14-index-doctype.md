---
status: active
ticket: decisions:follow-ups/f93-gh-site-import-doctype
branch: prog/follow-ups/f93-gh-site-import-doctype
repos: [gh-site-import]
---

# The site renders in standards mode

## Plan

1. `index.html`: add `<!doctype html>` as the first line, so Chrome stops using Quirks Mode.
2. Verify with a Playwright check: `document.compatMode` is `CSS1Compat`, the console has no Quirks Mode issue, and box sizes of every element are compared before and after at 1280, 390 and 1024. Each difference is listed in the PR or accepted.
3. Add a test that `index.html` starts with the doctype; full `pnpm test` passes.

## Code review

- gh-site-import: none — one line of markup and a test
