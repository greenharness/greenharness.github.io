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

## Verification

- `document.compatMode` (Playwright, chromium, file URL of index.html): expected `CSS1Compat`; before `BackCompat`, after `CSS1Compat`.
- Box check of all 767 `body *` elements plus document size, at 1280, 390 and 1024: 1280 and 390 show zero differences. At 1024 one `<b>` (the 80th element, in one card) grows 41.8 to 46.5px (+4.7px) and its 5 following siblings shift down 4.7px; the document height is unchanged (9975). Accepted.
- Console: no console messages before or after. The Issues panel (where Chrome lists Quirks Mode) was not read; `compatMode` is the direct proof.
- `greenbelay quiet -- pnpm test`: passes (25 checks). The new test fails against main's page (`PAGE=<main index.html>`: AssertionError on the doctype regex) and passes against the new one.
