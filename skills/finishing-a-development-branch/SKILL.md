---
name: finishing-a-development-branch
description: "Use when work kept on a separate git branch is finished and you need to decide what happens to it."
---

# Finish a branch

For projects that use git. If this one does not, skip this.

## Check first
1. Run the tests. If any fail, fix them or say so. Do not go on as if they passed.
2. Look at `git status` and the full change. Nothing private, no key, no leftover test file.

## Ask the person, in plain words
1. **Keep it** as it is, to look at later.
2. **Bring it into the main version** on this computer.
3. **Send it online for review** (a pull request). This needs a clear yes.
4. **Throw it away.** This needs a clear yes, after you list what will be lost.

## Rules
- Never force a push, rewrite shared history or delete a branch without that yes.
- After bringing it in, run the tests again.
- Remove only what this job created.
- Say where the work is now and how to get back to it.
