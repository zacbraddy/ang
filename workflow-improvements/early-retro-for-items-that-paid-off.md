# An exit to retro for items that paid off without needing execution

**Problem:** an idea or shaping item can end with its job done and its findings worth keeping, while having nothing
to build. Ang has no exit for that:
- **The stage gate** only knows promote or "not yet".
- **`/kill`** is for items with no value, and it deletes them.
- **`/retro` and the exit criteria** assume an epic: "every story is `done`", `plan.md`, `origins/`.

An agent is then steered towards `/kill`, which throws away findings that belong in 10k, or towards copying docs into
10k by hand, which bypasses retro's curation.

**Example:** in ohnvm, the competitor-recon idea answered its last real unknown with the user's compliance stance.
Its findings feed three other items and belong in `10k/legal`. Asked whether the item was ready for shaping, the
stage gate said it wasn't a shaping candidate and suggested handing on its decisions, then killing it. The agent's
brief had invited it to name a different disposition. The agent then started copying three docs into `10k/legal/` by
hand ahead of the kill. The user stopped it: killing was the wrong intent, because the item had been "immensely
helpful", and retro is the process for carrying value into 10k. The fix was a manual `item move competitor-recon
retro`, followed by `/retro` adapting steps written for epics.

**Proposed change:**
- **Stage gate:** add a third verdict, "done early → retro". Use it when the item's purpose was knowledge or a
  decision, its remaining unknowns are parked or handed on, and its findings belong in 10k or other items. The gate
  proposes it, and moves the item with `item move <item> retro` only once the user agrees, as `/kill` does.
- **README, "Stage exit criteria":** add an "ideas/shaping → retro (early)" line with those conditions. Make "Killing"
  explicit that kill is only for no-value items, and point items that delivered value to early retro.
- **`/retro`:** make step 1 and the Distil step branch on item type. For an item with no `plan.md` or stories, skip
  the story check, read the hub, the state and the content docs, and send one business or technical subagent over
  `ideas-content/` or `shaping-content/` instead of `origins/` and stories. Also have it carry handed-on knowns in
  other items over to the new 10k paths during archive.
- **`/refine-ideas` and `/shape-ideas` wrap-up:** relay the third verdict.

**Files:** `src/.claude/agents/stage-gate.md`, `src/project-context/README.md` (Stage exit criteria, Killing),
`src/.claude/skills/retro/SKILL.md`, `src/.claude/skills/refine-ideas/SKILL.md`,
`src/.claude/skills/shape-ideas/SKILL.md`, possibly `src/.claude/skills/kill/SKILL.md`
**Size:** medium
