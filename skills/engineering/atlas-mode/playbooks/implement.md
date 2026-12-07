# Implement

One lane builds one unit.
Atlas writes the brief and checks the result. The lane writes the code.

## Brief

Write these sections, in order:

1. **Where:** absolute worktree path, branch, module directory.
2. **Read first:** spec or issue path, the nearest sibling implementation, its test.
3. **Scope:** the unit's parts in build order.
4. **Allowed files:** every path the lane may edit.
5. **Blocked:** cite the source line that blocks you, record it, return.
6. **Lessons:** findings earlier reviews raised on similar units.
7. **Done:** the completion criterion and the checks to run.

Write each rule positively and name exactly what it covers.
A broad ban gets read wider than meant and blocks valid work.

An independent reviewer judges the result per `review.md`.

## Lane steps

1. **Copy the sibling pattern.** Match the nearest existing implementation and its test layout.

   Done when the new unit's shape matches its sibling.

2. **Build with the TDD loop.** Follow the loop in your brief.

   Done when the unit's checks pass.

3. **Run the repo's formatter, linter, and the gate's per-file checks.**

   Done when all three pass on the changed files.

4. **Commit only the unit's files.**

   Done when `git status` shows nothing else staged.

**Reply:** changed paths, checks with results, blockers with source lines, model and effort.
