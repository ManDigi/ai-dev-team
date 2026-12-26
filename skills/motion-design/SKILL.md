---
name: motion-design
description: "Use when something on screen should move: transitions, loading, small animations or an animated drawing."
---

# Design the movement

## Why move
Movement shows what changed, where something went, or that the screen heard you. If it does none of these, leave it still.

## Plan
What starts it, what moves, from where to where, how long, and what the screen looks like at the end.

## Feel
- Small responses: about 0.1 to 0.2 seconds. Panels and pages: about 0.2 to 0.4.
- Things arriving slow down at the end. Things leaving speed up.
- One thing moves at a time where the eye should look.

## Build
- Use what the project has. CSS is enough for most cases.
- Move position, size by scale and transparency; they stay smooth.
- It must be possible to interrupt it and to go back.
- Respect "reduce motion": show the end state or a gentle fade.
- Nothing flashes more than three times a second.

## Check
Play it on a phone width, click fast, turn motion off. If you could not watch it run, say so.
