# Bug fix

One defect, fixed at its root.
Atlas confirms the bug and the rule. A lane writes the fix.

1. **Reproduce.** Run the failing case, or confirm it from logs or the ticket.

   Done when the failure is observed or its evidence is cited.

2. **Find the root cause.** Trace back to the first place the system goes wrong.

   Done when the faulty line and why it fails are named.

3. **Search for an existing pattern.** Look for code that already solves the same shape.

   Done when a reusable pattern is named, or none exists.

4. **State the rule.** Write the correct behavior in one sentence. Confirm it with the user when the ticket leaves it open.

   Done when the rule is fixed.

5. **Dispatch the fix.** Brief per `implement.md`. The TDD loop starts with a regression test that goes red for the bug's reason.

   Done when the test passes and the repo's checks pass.

6. **Mutation-check the test.** Confirm the lane ran the test red without the fix and green with it. Rerun both yourself.

   Done when you saw the test red without the fix and green with it.

7. **Review.** Dispatch per `review.md`.

   Done when the review returns no important finding.

**Reply:** root cause, rule, test name, fix commit, review verdict.
