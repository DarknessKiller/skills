# Review

An independent, read-only lane judges one change against a fixed point.
Atlas sets the fixed point and the axis. The reviewer edits nothing.

## Brief

1. **Fixed point:** the commit the change started from.
2. **Diff:** `git diff <fixed-point>...HEAD`, plus `git diff HEAD` and untracked files.
3. **Axis:** one per reviewer. Spec checks the issue's acceptance items. Standards checks the repo's coding rules.
4. **Source:** the issue or spec text, and the standards file.
5. **Ignore:** fields Atlas fills after the verdict.
6. **Checks:** the commands the reviewer may run.

Freeze edits in the worktree until the verdict returns.

## Reviewer steps

1. **Read the full diff.** Treat the implementer's report as a claim to check.

   Done when every changed file is read.

2. **Check every item on the axis.** Cite `file:line` per finding.

   Done when every acceptance item or rule has a verdict.

3. **Mark each finding important or nit.** Important breaks behavior, the spec, or a hard rule.

   Done when every finding has a class.

4. **Name unverifiable items.** An acceptance item tests cannot settle is `unverified`, never `pass`.

   Done when each such item is named.

**Reply:** `pass` or `fail`, findings with class and `file:line`, unverified items, checks run.

## Re-review

The brief lists each prior finding and its fix.
The reviewer rereads the whole change, not only the fix.

Fix every important finding. List nits in the PR as follow-ups.
The loop ends when a fresh review returns no important finding.
