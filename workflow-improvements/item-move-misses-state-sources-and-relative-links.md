# `item move` misses state sources and sibling-relative links

**Problem:** `moveItem` only rewrites absolute `/project-context/<from>/` references in `.md` files, because `walk()`
defaults to Markdown only. Two kinds of reference survive the move and break:
- **State sources:** `source` fields in *other* items' `state.json` that point into the moved item.
- **Relative links:** links to the item from a doc beside it in the same stage folder, such as
  `competitor-recon/README.md` in `ideas/stream-plan.md`.

**Example:** in ohnvm, `item move competitor-recon retro` reported "rewrote links in 10 file(s)". `library validate`
then failed with:
- five `missing source → /project-context/ideas/competitor-recon/…` errors, from the knowns of board-agnostic-capture,
  brand-voice-and-positioning, marketing-smoke-test-site, pricing-models and who-holds-the-users-data;
- one `broken link → competitor-recon/README.md` in `ideas/stream-plan.md`.

Each needed a manual `state replace` or edit. Shell-quoting the new paths in the `state replace` calls went wrong
twice, and the first attempt overwrote seven knowns' text with their paths. Fixing it by hand is error-prone, and this
should be the script's job.

**Proposed change:**
- **State sources:** in `rewriteAbsoluteRefs`, also walk `state.json` files (`walk(CTX, true)` filtered to `.md` plus
  `state.json`) and rewrite their `source` values. Better: parse the JSON and rewrite only `source` fields, so no other
  JSON is touched.
- **Relative links:** resolve each link in every `.md` outside the moved folder against its own directory. If it lands
  inside `from`, rewrite it to the new location, either relative from that doc or absolute per the "links outside an
  item are absolute" rule.
- **Merges:** apply the same to `item merge`, which shares the rewrite path.
- **Test:** add a `cli.test.mjs` case that moves an item that is referenced by another item's state source and by a
  sibling's relative link, then asserts that `library validate` passes.

**Files:** `src/.claude/scripts/ang/items/move.mjs`, possibly `src/.claude/scripts/ang/util.mjs`,
`src/.claude/scripts/cli.test.mjs`
**Size:** small
