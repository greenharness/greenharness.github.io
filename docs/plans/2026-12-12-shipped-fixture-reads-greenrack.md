---
status: active
ticket: decisions:follow-ups/f91-gh-site-import-shipped-fixture-greenrack
branch: prog/follow-ups/f91-gh-site-import-shipped-fixture-greenrack
repos: [gh-site-import]
---

# The shipped-skills fixture reads greenrack

## Plan

1. `scripts/shipped-names.mjs`: `--duro` becomes `--greenrack`, default `../greenrack`; the source is recorded as repo `greenrack`, path `packages/cli/skills`.
2. Regenerate `tests/fixtures/shipped.json` from origin/main of the three repositories (records each sha); it gains `greenrack-mockup`.
3. `index.html`: the design row of the skills table and the Plan stop list `greenrack-mockup` beside `ui`, `colors`, `typography`, so the chips match what greenrack ships.
4. `pnpm test` passes; the test already fails on a chip that is not shipped.

## Code review

- lang:typescript
