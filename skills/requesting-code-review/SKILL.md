---
name: requesting-code-review
description: "Use after building or fixing, before saying done, to get the work checked by someone who did not write it."
---

# Ask for a check

The one who wrote the work does not approve it.

## Who checks
- If your lead instructions have a part called "Both tools": follow it. The other company's AI checks, reading only, and you tell the person before the call.
- Otherwise: a `checker` agent with a fresh context. Do not call the other company's tool, even if it is on the computer.
- If the rival check cannot run, say so and use the fresh checker. Never call it a rival check.

## What to hand over
- The goal, in one or two sentences.
- The files that changed.
- How to try it.
- What worries you.

Do not send your own verdict or "it works". Never send passwords, keys or personal data.

## Ask for
Real problems only, the worst first, each with where it is and how to see it. No changes to the project's files.

## Then
Read the findings with the `receiving-code-review` skill. Fix what is right, explain what is not, and have the fixes checked again. One round of fix and check: if something is still open, tell the person and ask before another round.
