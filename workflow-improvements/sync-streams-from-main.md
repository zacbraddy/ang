# Sync streams from main with /sync-streams

**Problem:** Streams open and close at different times. Once something lands on main (a merged stream, an `/upgrade-ang`), the other streams don't have it until someone merges main into each branch by hand. That includes conflicts, the script-managed files and pushing. After an upgrade, a stream that hasn't caught up keeps running the old Ang.

**Example:** Zac moved one of his projects to Ang v1.0 with several streams open. After upgrading on main he had to raise an idea in the main workflow to carry the upgrade commit onto each stream branch. One branch had unstaged changes, which the agent stashed and reapplied. He hits the same need after every stream merge back to main, whenever the other streams should pick up its context.

**Proposed change:** add a new skill, `/sync-streams [slug ...]`, that merges local `main` into registered stream branches. With no argument it covers every stream in scope. The skill is largely run by the agent: it shows every command and asks permission as usual, and Zac stays in the loop through a preview gate, conflict sign-off and push sign-off.

1. **Main checkout only.** At the start, check this is the main checkout. Run inside a stream, explain that it would sync that stream into the others, which is almost never what's meant, and stop.
2. **Scope.** Streams in the registry (`stream list`) whose worktree exists on this machine. Streams not checked out here appear in the preview as out of scope, not as errors. Why:
   - In a team, other people own those streams and should run their own syncs.
   - A dead stream doesn't need syncing.
   - An unsynced stream picks the changes up anyway when it merges back to main.
3. **Remote check before merging.**
   - Local `main` behind `origin/main`: warn and offer to pull it. If Zac declines, tell him not to continue: come back after pulling, or start again in another session.
   - Each stream branch behind its upstream: the same treatment.
   - A stream branch with no upstream: listed in the preview as "local only, won't be pushed". It is never `push -u`'d for him.
4. **Preflight preview (a gate).** List every stream with what will happen to it:
   - will merge (N commits behind main)
   - already up to date
   - will be skipped because dirty
   - worktree missing
   - behind its upstream
   - no upstream (won't be pushed)
   - not checked out locally (out of scope)

   State the preconditions for the whole run:
   - nothing dirty (`git -C <wt> status --porcelain` prints nothing, untracked files included)
   - no merge or rebase in progress
   - no live agent working in a target stream

   Skipping a dirty stream is never the agent's decision. The preview says those streams will be skipped if Zac continues. Otherwise he commits, then asks the agent to re-run preflight so they're included, much like continuing past `/upgrade-ang`'s warnings. Nothing runs until Zac approves the plan and confirms the environment stays that way for the whole run. The principle: users never find out afterwards that the run was never going to do what they intended.
5. **Merge, one stream at a time.** Each stream goes through the whole sequence below, ending with its push, before the next stream starts. Merge with `git -C <worktree> merge main`, message `sync: merge main into stream/<slug>`.
   - **Merge, not rebase.** Streams go in and out of main at different times, and merge commits keep that simple. A rebase would also need a force push. This is deliberately not a config option. Anyone who wants rebase raises a workflow improvement.
   - **No conflicts.** The agent says so outright ("no conflicts, nothing to review") so Zac knows nothing was hidden, and commits the merge. There's no review step: it goes straight to the after-merge checks, then asks for the push.
   - **Conflicts:**
     1. The agent resolves every conflict but does not `git add`.
     2. It explains each resolution at a level Zac can follow, with enough technical detail to review it confidently.
     3. It asks Zac to review, stage the files (`git add`) if he approves, and tell it when he's done. Staging is the approval: Zac doesn't commit.
     4. The agent waits for Zac's go-ahead.
     5. Once Zac says carry on, the agent checks what it finds and commits the merge. If Zac committed it himself, that's fine as long as it's a clean merge commit. Anything else unexpected gets called out, not papered over: unstaged leftovers, extra edits, an aborted merge, a different HEAD.
   - **Lockfiles.** Never hand-merge a conflicted lockfile. To finish the merge, take main's version. After the merge is committed, Zac runs the install in that worktree and commits the regenerated lockfile before the push. The same install-and-commit applies whenever the merge changed the lockfile at all.
   - **Script-managed files.** As an exception for this skill only, the agent may hand-resolve conflicts in `state.json` and `triggers.json`. Why: the rule against hand-editing them exists for reliability and token cost in routine pipeline work. Merge conflicts are open-ended edge cases that an agent with context handles better than a fixed script. `index.json` is still rebuilt with `library index`, and `tags.json` is still merged as a union.
6. **After-merge checks:**
   - Run `library validate` in that stream's worktree and fix what it reports.
   - Run the project's tests where they exist. Failures are reported but don't block.
7. **Push.** The agent asks Zac for permission to push the stream branch and pushes once he confirms. It's a normal push, since a merge never needs a force push. Then it moves on to the next stream. A branch with no upstream isn't pushed (see 3).
8. **End report.** What happened to each stream: merged (with commit), up to date, skipped, conflicts resolved and approved, validate or test failures, pushed or not. Then next steps: restart each synced stream's Claude Code session so it runs the updated Ang and context, and review anything left over.
9. **No mail checkpoint.** Main is rarely part of the mail, and every stream gets the commits themselves.

**Reminders, not hand-offs.** Neither `/upgrade-ang` nor `/end-stream` hands off to the sync. Each keeps its own session so agents stay sharp. Both reminders are streams add-ons in `src/.claude/ang/features/streams/steps/`, so they only show when streams are on.
- `/upgrade-ang` ends with: review and commit the upgrade when happy, then run `/sync-streams` in a new session when ready. Until a stream is synced and its Claude Code session is restarted, that stream's agents run the old Ang. There's no restart reminder for the main session today either: none in `upgrade-ang/SKILL.md`, the scripts or `docs/src/content/docs/start-here/upgrading.md`. Add one to the upgrade's Finish summary for every install, streams on or off: restart Claude Code so the new Ang is active.
- `/end-stream` ends with a reminder that `/sync-streams` exists to catch the remaining streams up, run in a new session.

**Git rule.** Add `/sync-streams` to the Git exceptions in `context-library.md`, because it commits clean merges and approved conflict merges, and pushes stream branches.

**Check in the build session.** Find out how much structure `library validate` checks in `state.json` and `triggers.json`. If it can't catch a malformed hand-merge, add that check to validate (a small change) rather than a merge command.

**Files:**
- `src/.claude/skills/sync-streams/SKILL.md` (new)
- `src/.claude/skills/upgrade-ang/SKILL.md` (Finish: restart reminder for every install)
- `src/.claude/ang/features/streams/steps/upgrade-ang.md` (new: reminder)
- `src/.claude/ang/features/streams/steps/end-stream.md` (new: reminder)
- `src/.claude/ang/features/streams/conventions.md` (Lifecycle and "Merging between streams": `/sync-streams`, and the state/triggers hand-resolve exception)
- `src/.claude/rules/context-library.md` (Git exceptions)
- `src/.claude/scripts/ang/` (only if validate needs the structural check)
- `docs/src/content/docs/commands/streams.md` ("three commands" becomes four, plus a `/sync-streams` section)
- `docs/src/content/docs/concepts/streams-and-mail.md`
- `docs/src/content/docs/start-here/upgrading.md`

**Size:** medium
