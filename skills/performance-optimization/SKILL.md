---
name: performance-optimization
description: "Use when something is slow: measure, find the cause, fix it and measure again."
---

# Make it faster

## Measure first
Name what is slow, for whom, on what device. Time it the same way a few times. No number, no change.

## Find where the time goes
- Pages: large pictures, too many files, code loaded before it is needed, layout that jumps.
- Data: asking the database once per row, missing index, fetching far more than is shown.
- Code: work repeated inside a loop, waiting one after another for things that could run together.

## Fix
The biggest cause first, one change at a time. Measure after each. Undo a change that did not help.

## Watch out
- A stored copy (cache) can show old data. Say when it is refreshed.
- Do not make code hard to read for a gain nobody will notice.
- Do not install tools or call outside services without a yes.

## Report
Before and after, how you measured, and what is still slow. Never promise a gain you did not measure.
