---
name: improve-codebase-architecture
description: "Use on an existing project that has become hard to change, to find and rank what to tidy."
---

# Tidy the structure

For a project that already exists. Look first, change later.

## Find the pain
- Ask what has been slow or broke often.
- See which files change most: `git log --stat`.
- Look for: the same rule written in several places; one file doing many jobs; parts that must always change together; code that only passes things on; code nothing uses.

## Rank
For each finding: what it costs today, what it would take to fix, what could break. Give at most five, best value first, and recommend one.

## Change
Only after the person picks. One finding at a time:
1. Have tests that show the current behaviour.
2. Make the change in small steps.
3. Run the tests after each step.

Behaviour stays the same. A new feature is a different job. If nothing is worth changing, say so.
