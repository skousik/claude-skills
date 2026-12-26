# Revision examples

Illustrative before/after rewrites. The content is made up; the patterns apply to any technical manuscript.

## Replace vague value claims with the concrete property

**Before:** "The trajectory has a useful structure."
**After:** "The final position is linear in the initial state, so one matrix product predicts it for every start."

Why: the rewrite names the property (linear), the object it holds for, and the consequence it enables. "Useful" tells the reader nothing they can check.

## Replace announcements with the content they announce

**Before:** "Three parts make the result useful."
**After:** Name the parts (for example, the model, the planner, and the tracking controller), then state what follows from using them together.

Why: a sentence that counts or praises parts is a placeholder. Say what the parts are and what they jointly give.

## State what is true, not what is absent

**Before:** "No averaging over time is used."
**After:** "The bound holds at every time in the interval, including when the disturbance is discontinuous."

Why: a negative statement leaves the reader guessing what is done instead. The positive statement gives the actual guarantee and its scope.

## Motivate a definition before displaying it

**Before:** Display the error bound $e$, then explain it.
**After:** "Because a convex function on an interval is largest at an endpoint, we bound the error using only the two endpoint values:" followed by the definition of $e$, then one sentence on how the next step uses $e$.

## Topic sentences carry the paragraph

**Before:** "In this section, we consider several aspects of the problem. First, ..."
**After:** "The collision constraint must hold over the whole motion, not only at the terminal time, so we bound occupancy on each time interval separately."

Why: the reader skimming first sentences learns the actual point; "we consider several aspects" teaches nothing.

## Keep the claim as strong as the evidence

**Before:** "Our method finds optimal plans in 20 ms."
**After:** "Feasible-plan search returned a plan in 20 ms on average over 200 queries (per-query mean); we do not evaluate plan cost."

Why: the experiment measured feasibility and time, not optimality, and the denominator and averaging are stated.
