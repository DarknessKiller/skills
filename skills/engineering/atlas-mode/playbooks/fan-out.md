# Fan-out

Many units of one change, each its own lane.
Atlas owns the plan, the tally, and the merge. Lanes own the code.

1. **List every unit.** Write the full list with a stable id per unit.

   Done when the count is fixed and written down.

2. **Prove the pipeline on one unit.** Run one unit through implement, review, and merge before fanning out.

   Done when one unit is merged and its review passed.

3. **Fan out.** Give each lane one unit at a time. Reuse one worktree per lane across its units.

   Done when every unit has a lane or a queue slot.

4. **Run each unit through the loop.** Implement, independent review, merge, release the lane.

   Done when the unit is merged or recorded as blocked.

5. **Move past blocked units.** Record the blocker, name its owner, start the next unit.

   Done when no lane is idle on a blocker.

6. **Keep the tally.** After each unit, update `passed / blocked / remaining of N`.

   Done when passed plus blocked equals N.

7. **Run the final gate fresh.** Rerun it on the merged head. A stale report does not count.

   Done when the fresh gate passes or each failure has an owner.

After the user approves the plan, keep going. Stop only for a decision the user must make.

Stay on this change. Unrelated feedback goes in the report as one line.

**Reply:** the tally, the blocked units with owners, the gate result, the next action.
