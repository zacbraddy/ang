# Install script fails on macOS: case inside $( ) trips bash 3.2

**Problem:** The README one-liner (`curl … install.sh | sh`) fails on macOS with `sh: line 113: syntax error near unexpected token ';;'`. macOS ships bash 3.2 as both `/bin/sh` and `/bin/bash`, and bash 3.2 matches parentheses when it parses a `$( … )` command substitution. So the unbalanced `)` after a `case` pattern ends the substitution early. Only zsh runs the script, so Mac users can't install Ang by following the README.

**Example:** Zac ran the README install command on a Mac and got the error above. Piping to `bash` gave the same error. Piping to `zsh` (installed via oh-my-zsh) worked. Line 113 is in `check_collisions()` in `install.sh`, where the `case "$file" in` block sits inside `collisions=$( … )`:
```sh
        .claude/settings.json | project-context/* | .claude/skills/*) ;;
        *) [ ! -e "$ROOT/$file" ] || echo "  $file" ;;
```

**Proposed change:** Make `install.sh` parse under bash 3.2. The smallest fix is POSIX's leading-paren case pattern inside the substitution: `(.claude/settings.json | project-context/* | .claude/skills/*) ;;` and `(*) … ;;`. A more robust fix moves the collision listing into its own function and runs `collisions=$(list_collisions)`, so no `case` sits inside `$( )`. Check the rest of the script for the same pattern; the `case "$(uname -s)" in` on line 67 is fine because its `$( )` closes before the case begins. Add a regression guard to `scripts/install.test.mjs`. If CI has bash 3.2 (a macOS runner) or a container can provide it, run the script under it. Otherwise, at minimum, run a `bash --posix -n` / `sh -n` syntax check under bash 3.2. Afterwards, check that the published release asset picks up the fix: it ships at the next release, so a patch release may be needed.

**Files:** `install.sh`, `scripts/install.test.mjs`, possibly the CI workflow under `.github/workflows/` for a macOS job
**Size:** small
