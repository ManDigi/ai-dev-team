# Your AI dev team

Twelve AI team members that plan, build, check and fix software inside Claude Code or Codex. You talk to one AI, in plain words. It hands the work to the team.

Made by [Mantik Digital](https://mantikdigital.com). We build apps, websites and AI tools for companies.

![A shelf with the twelve team members: Page maker, Planner, Writer, Guard, Checker, Builder, Designer, Fixer, Senior builder, Helper, Artist and Problem solver, with one person standing in front of them.](images/team.jpg)

## Get your team

Open Claude Code or Codex (the app or the terminal), paste this sentence and send it:

```
Install the dev team from https://github.com/ManDigi/ai-dev-team for me. Read INSTALL.md there and follow it.
```

In the Claude desktop app, use the **Code** tab, not Chat. If it asks for a folder, make a new empty one.

A normal chat on a website is not enough: the AI has to be able to add files on your computer.

**If your AI cannot open links:** on this page, press the green **Code** button, then **Download ZIP**. Unzip it. In Claude Code or Codex, open your own project folder (or a new empty one), not the unzipped one. Put the place where you unzipped it into this sentence, then paste it:

```
Install the dev team from the folder <where you unzipped it> for me. Read INSTALL.md there and follow it.
```

## What you need

A Windows, Mac or Linux computer, and Claude Code or Codex (or both), signed in. In most cases that means a paid plan.

| You have | What you get | Who checks the work | Plan |
|---|---|---|---|
| Claude only | The twelve on Claude models, and 20 skills | A second Claude agent that starts fresh | Claude Pro or higher, or an API account. The free Claude plan does not include Claude Code. |
| Codex only | The twelve on Codex models, and 20 skills | A second Codex agent that starts fresh | ChatGPT Plus or higher, or an API key, for the models named in [MODELS.md](MODELS.md). Lower plans are limited and may only offer another model. |
| Both | Both sets, and your AI hands some jobs to the other one | The other company's AI | One of each |

Plans change. Check them on the makers' pages: [Claude](https://claude.com/pricing), [Codex](https://learn.chatgpt.com/docs/pricing). Every plan has usage limits.

## What happens when you paste it

1. Your AI reads [INSTALL.md](INSTALL.md).
2. It looks whether you have Claude Code, Codex or both. It does not read your passwords or keys.
3. It asks at most two questions: set the team up everywhere or only in one project; and, if you have both, use both or only one.
4. It tells you in plain words what it will add, and waits for your **yes**.
5. It adds the files. Your own files are not overwritten, and a copy is saved before anything is added to one.
6. It checks its work and tells you how to start.

Your app may also ask you to allow the download or the new files. That is normal. Read what it asks before you allow it. Codex asks before it writes its own folders; allow it after reading what it asks.

## First things to ask your team

Start a **new** conversation after the install. Then try:

- "Who is on my team?"
- "I want a simple page where my clients can ask for an appointment. Ask me what you need, then plan it."
- "Show me two looks before you build anything."
- "Something is broken. I did this, and I saw that. Find out why and fix it."
- "Check what we made before I put it online."
- "Save where we are."

With Codex and the team in one project only: say yes when Codex asks if you trust the folder. Then ask "Which team agents can you start right now, with which model? Do not answer from AGENTS.md." If it cannot name them, the team is not loaded.

## Meet the twelve

| Team member | What it does |
|---|---|
| Planner | Plans the work and how the parts fit |
| Builder | Writes code for a clear step, and tests it |
| Senior builder | Takes the complex code and joins parts together |
| Fixer | Hunts down bugs |
| Problem solver | Last resort, after a serious try failed |
| Page maker | Builds the pages and screens people see |
| Writer | Writes documents and looks things up |
| Checker | Checks work it did not write |
| Helper | Extra hands for small jobs |
| Designer | Decides the look of a screen |
| Artist | Drawings and ideas for movement |
| Guard | A last security look, to protect your project |

Which model each one uses, for Claude only, Codex only and both: see [MODELS.md](MODELS.md). Fable may use extra paid credits, so the team does not use it unless you ask.

## How it works

**You talk to one AI, the lead.** It is the Claude or Codex you are chatting with. It reads the team's rules and hands out the work.

**It takes the shortest way.** A question gets an answer. A small change is made directly. A new feature goes to the Planner, then the Builder, then the Checker; if the Checker finds something, the Fixer repairs it and the Checker looks again. That is one round: if something is still left, the lead tells you and asks before another. For a screen people will see, the Designer shows you two looks first. It never uses all twelve for one job.

**The one who checks did not write the work.**

**You say yes first.** The team is told to ask before anything goes online, is deleted, is paid for or is sent. These are written instructions to an AI, not a lock. Your app's own permission questions are the real safety net, so read them.

**If you have both Claude and Codex**, the lead can call the other one for some jobs, such as checking its work. It tells you before each call. A check cannot change your files. A building job handed across can change files in it. Each call uses your plan on that side. This needs the `claude` or `codex` command to work in a terminal and to be signed in; having only the desktop app may not be enough. When the other one cannot be reached, a fresh agent from the same company checks instead, and the lead says so.

## The skills

A skill is a short written method that an AI reads before a job. You do not need to know their names. To ask for one, say it in words, or type `/name` in Claude Code, `$name` in Codex.

Five are by Jesse Vincent, copied unchanged. The other fifteen are short ones we wrote. Where another author has a fuller skill for the same job, the link goes to their official page.

**Useful to you**

| Skill | What it is for | Official page |
|---|---|---|
| `brainstorming` | Turning a new idea into a clear design | [Jesse Vincent](https://github.com/obra/superpowers/tree/main/skills/brainstorming) (copied) |
| `grill-with-docs` | Testing a plan with hard questions | ours; fuller: [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) |
| `screen-design` | Choosing how a screen looks | ours; fuller: [Next Level Builder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `motion-design` | Making things on screen move, for a reason | ours; fuller: [LottieFiles](https://github.com/LottieFiles/motion-design-skill), [Emil Kowalski](https://github.com/emilkowalski/skills) |
| `handoff` | Saving where you are, to continue later | ours |
| `verification-before-completion` | Proving something works before saying it does | [Jesse Vincent](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) (copied) |

**Used by the team behind the scenes**

- Copied from [Jesse Vincent](https://github.com/obra/superpowers): [`test-driven-development`](https://github.com/obra/superpowers/tree/main/skills/test-driven-development), [`systematic-debugging`](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging), [`receiving-code-review`](https://github.com/obra/superpowers/tree/main/skills/receiving-code-review).
- Ours: `writing-plans`, `executing-plans`, `requesting-code-review`, `fresh-eyes-review`, `accessibility-engineering`, `browser-testing-with-devtools`, `performance-optimization`.

**For builders, optional** (ours): `to-spec`, `senior-architect`, `improve-codebase-architecture`, `finishing-a-development-branch`.

The official page for every one of these is in [CREDITS.md](CREDITS.md).

## Change a model

All the choices are in one table, [MODELS.md](MODELS.md). The install keeps your own copy. Just ask, for example:

```
Use Opus for the Page maker in my dev team.
```

or edit your copy of the table and say "Apply MODELS.md to my team".

## Update

```
Update my dev team from https://github.com/ManDigi/ai-dev-team. Read INSTALL.md there and follow the update part.
```

## Remove

```
Remove my dev team. Read INSTALL.md at https://github.com/ManDigi/ai-dev-team and follow the removal part.
```

It removes what the install added. Your own files and your own text stay.

## Limits

- AI makes mistakes. The check catches some of them, not all. Before you handle payments or other people's personal data, ask someone who knows the subject to look.
- The team writes and tests software on your computer. Putting it online, hosting it and paying for services are not included.
- A team uses more of your plan than a single chat.
- The Planner, Checker and Guard are told not to change your files (the Checker tries the program on a throwaway copy). In Codex their settings cannot force that, and in Claude the Checker can run commands, so it rests partly on the instruction.
- Trying a page in a real browser needs a browser tool in your app. This repository does not add one.
- Written on 2026-12-26 with Claude Code 2.1.351 and Codex CLI 0.177.3. Claude Code needs to be 2.1.277 or later. These tools change often. If a step no longer works, your AI should tell you, not guess.

## Licence and credits

Our own files are under the [MIT licence](LICENSE), (c) 2026 Mantik Digital. Skills written by other people keep their own licence, in their folder. [CREDITS.md](CREDITS.md) says who wrote what.

Claude and Claude Code are products of Anthropic. Codex and the GPT models are products of OpenAI. This project is not made or endorsed by either.
