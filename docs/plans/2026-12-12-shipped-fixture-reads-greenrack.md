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
3. `index.html`: the design row of the skills table, the "Skills and checks" card, the Code stop's design line and the Plan stop's `skills` list name `greenrack-mockup` beside `ui`, `colors`, `typography`, so the chips match what greenrack ships.
4. Verify: the regenerate run prints `greenrack packages/cli/skills @ 073a82e0` and the fixture lists `greenrack-mockup`; the test "every skill and agent the table names is one a part ships" passes, and fails when a chip not in the fixture is added; full `pnpm test` passes.

## Code review

- gh-site-import: none — a script rename, a regenerated fixture and page copy
