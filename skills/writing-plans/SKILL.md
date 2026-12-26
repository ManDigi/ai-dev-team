---
name: writing-plans
description: "Use when a job has several steps, to write the plan before anyone changes a file."
---

# Write the plan

A plan lets a builder who has not heard the conversation do the job well.

## First
Read the spec if there is one, then the files the work will touch. Note what can be reused.

## The plan
Save it as `docs/plans/<topic>.md`, or give it in your reply when the job is small.

- **Goal**: one sentence.
- **Approach**: a few lines, and why this one.
- **Steps**: in order. Each step has:
  - what changes, and in which files;
  - how to check it (the command to run or the thing to click);
  - what must still work afterwards.
- **Risks**: what could break, and the way back.
- **Needs a yes**: anything that goes online, deletes, costs money or sends.

## Good steps
- Small enough to check on their own.
- Ordered so that something works early.
- No "handle errors" or "add tests" without saying which.

## Then
Show the person the goal, the steps in plain words and the questions. Change the plan when the facts change.
