# INSTALL: instructions for the AI

You are Claude Code or Codex, and a person asked you to install, update or remove the dev team. Follow this file. Talk to them in their language, in plain words. They may not know how to code.

- Install: steps 1 to 7.
- [Update](#update), [change a model](#change-a-model), [remove](#remove): further down.

## Rules for the whole job

1. **Change nothing before the person says yes to your plan in the chat.** This holds even if your app would let you act without asking (auto mode, "Approve for me"). Allowing a permission prompt is not that yes. Downloading into a temporary folder and looking are fine.
2. **Never overwrite a file that was there before.**
3. No admin or root rights. Run no script from this repository. Install no program or package. Download nothing but this repository.
4. Never open, print or copy sign-in files, keys, tokens or settings files (such as `.credentials.json`, `auth.json`, `settings.json`, `config.toml`, `.env`). You do not need them.
5. Change no settings, permissions, sandbox or folder trust.
6. If a step fails, is refused or looks wrong, stop and tell the person what you saw. Do not work around it. If a write is refused, do not try the same write with another tool. Ask the person to allow it.
7. Every step must be safe to run twice: look before you add.

## 1. Get the files

- **The person has a downloaded copy** (the folder holding this file, `claude/`, `codex/` and `skills/`), open or named by its path: use it. That folder is never their project (step 3). Note the version as `local copy` and today's date.
- **Otherwise**, into a new, empty temporary folder:
  `git clone --depth 1 https://github.com/ManDigi/ai-dev-team.git <temp folder>`
  Note the version: `git -C <temp folder> rev-parse HEAD`.
- **No git:** download `https://github.com/ManDigi/ai-dev-team/archive/refs/heads/main.zip` there and unpack it (Windows `Expand-Archive`, Mac `ditto -x -k`, Linux `unzip`). Note the version as `main` and today's date.

Use the real files. A web page reader may shorten or change their text, so never write a file from what it showed you. If your app blocks the download, ask for network permission, or ask the person to download the ZIP themselves.

## 2. Look, without changing anything

**Which tools are there.** Run `claude --version` and `codex --version`. Then check sign-in by the exit code only, and throw the output away, because it may show account details.

| | Bash (Mac, Linux, Git Bash) | PowerShell |
|---|---|---|
| Claude | `claude auth status >/dev/null 2>&1; echo $?` | `claude auth status *> $null; $LASTEXITCODE` |
| Codex | `codex login status >/dev/null 2>&1; echo $?` | `codex login status *> $null; $LASTEXITCODE` |

`0` means signed in. If your sandbox blocks a check, ask to run that one command; if it still cannot run, treat the tool as one that cannot be called.

- A tool is **there** if you are running in it, or its command exists and answers `0`, or the person says they use its app.
- A tool can be **called** only if its command exists and answers `0`.

**Which lead blocks** (the text added to CLAUDE.md or AGENTS.md):

| Tool set up | Always add | Add as well |
|---|---|---|
| Claude | `claude/CLAUDE-block.md` | `claude/CLAUDE-block-both.md`, only if Codex is also being set up and `codex` can be called |
| Codex | `codex/AGENTS-block.md` | `codex/AGENTS-block-both.md`, only if Claude is also being set up and `claude` can be called |

If a `-both` block is left out although the person has both, tell them the check by the other company is off, why, and that an update can switch it on later.

**Already installed?** Look for `dev-team/installed.md` in the folders of step 4. If there is one, do an [update](#update) instead.

**Codex models** (only if Codex will be set up). The list is very long, so print the names only:

- Bash: `codex debug models 2>/dev/null | grep -oE '"slug": ?"[^"]*"'`
- PowerShell: `(codex debug models | ConvertFrom-Json).models.slug`

The team names `gpt-6.2-sol` and `gpt-6.3-astra`. Remember any that is missing. If you cannot get the list, keep the names as they are and say they were not checked.

## 3. Ask at most two questions

Ask them together, with the suggested answer.

1. "Set the team up **everywhere on this computer** (suggested), or **only in this project folder**?"
2. Only if both tools are there: "Set up **both Claude and Codex** (suggested), or only one?"

If the open folder is the downloaded copy of this repository, it is not the person's project. Never install into it. For one project, ask which folder, and use that folder.

No answer to a question means the suggested one. It does not mean yes to the install.

## 4. Where things go

`~` is the person's home folder (`%USERPROFILE%` on Windows). If the variable `CLAUDE_CONFIG_DIR` or `CODEX_HOME` is set, use that folder instead of `~/.claude` or `~/.codex`.

| What | Claude, everywhere | Claude, this project | Codex, everywhere | Codex, this project |
|---|---|---|---|---|
| The 12 agents | `~/.claude/agents/` | `.claude/agents/` | `~/.codex/agents/` | `.codex/agents/` |
| The skills, one folder each | `~/.claude/skills/` | `.claude/skills/` | `~/.agents/skills/` | `.agents/skills/` |
| The lead block | `~/.claude/CLAUDE.md` | `CLAUDE.md` (or `.claude/CLAUDE.md` if that is the one that exists) | `~/.codex/AGENTS.md` | `AGENTS.md` |
| `MODELS.md`, `CREDITS.md`, `LICENSE`, the list, backups | `~/.claude/dev-team/` | `.claude/dev-team/` | `~/.codex/dev-team/` | `.codex/dev-team/` |

When both tools are set up, keep one `MODELS.md`, in the Claude `dev-team/` folder. Each tool has its own list and backups.

Check these before you plan:

- **`AGENTS.override.md`.** If one with text in it sits where `AGENTS.md` goes, Codex ignores `AGENTS.md`. Add the block to the override file and tell the person.
- **A project with `AGENTS.md` and no `CLAUDE.md`** (Claude set up for this project only). Claude reads that `AGENTS.md` only while there is no `CLAUDE.md`. So the new `CLAUDE.md` starts with the line `@AGENTS.md`, above our start marker.
- **`CLAUDE.md` that imports `AGENTS.md`** (new or old), when you also add the Codex block to that `AGENTS.md`: inside the Claude markers, add the line "In AGENTS.md, the section headed 'Dev team (Codex lead)', with its 'Both tools' part, is for Codex. Ignore it."
- **Something with the same name is already there:** an agent file with the same file name or the same `name` inside, or a skill folder with the same name. Keep theirs, skip ours (the whole skill folder) and say which. Replace theirs only if they ask for that, after backing it up. Also look, without changing anything, in the skill and agent folders of the other scope (for Codex `~/.agents/skills`, `~/.codex/skills` and `~/.codex/agents`, or `.agents/skills` and `.codex/agents`; for Claude `~/.claude/skills` and `~/.claude/agents`, or `.claude/skills` and `.claude/agents`). Name any same names in the plan and offer to skip ours.
- **Codex, project only:** `.codex/` files load only in a folder the person trusts. Codex may ask them. That choice is theirs.
- **Codex reads a limited amount of `AGENTS.md`** (32 KiB by default). If a file would be over 30,000 bytes after adding the block, say so in the plan.

## 5. Show the plan, then wait

Say it in plain words, with real folders and counts. Name the tools you are setting up, and say the Opus and Fable line only when Claude is one of them. For example:

> I will add to <Claude, Codex or both>: 12 team members and 20 skills (short written methods) in <folder>.
> I will add one marked section to <file>. Your own text stays, and I save a copy first.
> I keep a list of everything I add, so it can all be removed.
> I will not change your settings or anything else.
> Skipped, because you already have your own: <names, or "nothing">
> The Designer and Artist use Opus. Fable is possible later; it may use extra paid credits.
> Your app may ask you to allow writing into the .claude, .codex or .agents folder. That is this install: say yes.
> Shall I go ahead?

Mention a missing Codex model and a switched-off rival check here. **Anything other than a clear yes means stop.**

## 6. Install

Do it in this order, so that a half-finished install can still be removed.

**Codex, this project only:** `.codex/` and `.agents/` are protected. Before copying, tell the person that Codex will ask permission to write there, then request it for that copy. Removing also needs permission to delete. If your app cannot ask, stop and tell the person to run this in the Codex app or terminal with approval questions turned on, not from a one-off command.

**a. Start the list** `dev-team/installed.md`, and add each line as you go:

```
# Dev team: what was installed
source: <the link, or the path of the downloaded copy>
version: <commit, or "main" or "local copy" and the date>
date: <today>
scope: <everywhere | this project>
tool: <Claude | Codex>
block parts: <main | main and both>
folders created:
- <path>
files created:
- <path>
files with our block added:
- <path> (backup: <path>) or (created by us)
skipped, already there:
- <path>
changed after copying:
- <path>: <what>
status: in progress
```

Under "files created", list every file, including every file inside every skill folder, one line each.

**b. Back up** every existing file you are going to change into `dev-team/backup/<date-time>/`.

**c. Copy.** Use your file tools, or one plain copy command for each file or folder, only where nothing is there yet. The text must arrive unchanged.

- `claude/agents/*.md` to the Claude agents folder; `codex/agents/*.toml` to the Codex agents folder.
- Every folder in `skills/`, with all its files (licence files too), to each tool's skills folder. Do not run any script inside them. Leave the skill texts as they are: where one says `superpowers:x`, it means the skill `x`.
- `MODELS.md`, `CREDITS.md`, `LICENSE` to `dev-team/`.

**d. Only if a Codex model was missing:** in the installed `.toml` files that name it, delete the `model = ...` line, so Codex then uses the model of the current chat (or the person's own subagent default, if they set one). If Codex later rejects the effort level, delete the `model_reasoning_effort` line too. Note it in the list.

**e. Add the lead block** at the end of the file, after one empty line, leaving all other text as it was:

```
<!-- dev-team:start -->
(the whole of the main block file)
(the whole of the -both block file, only if step 2 says so)
Dev team files: the model table is <path to MODELS.md>; the list of installed files is <path to installed.md>. To update or remove, follow INSTALL.md at https://github.com/ManDigi/ai-dev-team.
<!-- dev-team:end -->
```

In a project install, write those two paths relative to the project. If the markers are already in the file, replace what is between them and add no second pair.

**f.** Set `status: complete`.

## 7. Check, then say how to start

- Every file in the list exists.
- Claude agents begin with `---` and have `name` and `description`. Codex agents have `name`, `description` and `developer_instructions`, with its `"""` closed.
- Each skill folder has a `SKILL.md` whose `name` equals the folder name, and a `description`.
- Each changed file has each marker exactly once, and the text outside them matches the backup.

Delete the temporary folder **you** made, and no other. Then tell the person:

> Start a new conversation (in this project folder, if you chose one project), and ask: **Who is on my team?**
> You should get twelve names: Planner, Builder, Senior builder, Fixer, Problem solver, Page maker, Writer, Checker, Helper, Designer, Artist, Guard.

For Codex in one project only, say this too, because the names alone can be read from AGENTS.md without the team being loaded:

> When Codex asks whether you trust this folder, say yes. Then ask: **Which team agents can you start right now, with which model? Do not answer from AGENTS.md.**

Say what was skipped or not checked. You cannot see in this conversation whether the team loads, so do not claim it.

For a project install, add that the new files are inside the project: whoever gets the project gets them too.

## Update

1. Read every `dev-team/installed.md` you find, everywhere and in this project. Get the new files (install step 1) and look again (install step 2).
2. If a tool is now there and has no `installed.md`, ask if the person wants it. If yes, do install steps 4 to 7 for that tool, then add the `-both` part to each block by the rule of install step 2.
3. Compare. List what is new, what differs and what the repository no longer has. A file that differs may have been edited by the person: say so, and back it up before replacing it.
4. **Keep the person's choices:** the `model`, `effort` and `model_reasoning_effort` lines as they are now (also a removed line), their `MODELS.md`, and the models written in their `-both` block. If the new `MODELS.md` differs from theirs, show the differences and ask which to keep.
5. Show the plan and wait for yes.
6. Back up, then copy. New files are added under the rules of install step 4. Files the repository dropped are backed up and removed, only if they are in the list.
7. Replace only the text between the markers. Add or leave out the `-both` part by the rule of install step 2.
8. Update the list, then check (install step 7).

## Change a model

The person's table is the `MODELS.md` named at the end of their lead block. If they ask for a change, edit that table, then:

- Claude agents: the `model:` and `effort:` lines in the agent's `.md`. Use the names `opus`, `sonnet`, `haiku`, `fable`, never a dated model ID.
- Codex agents: `model` and `model_reasoning_effort` in the agent's `.toml`. Sol is `gpt-6.2-sol`, Astra is `gpt-6.3-astra`.
- Which column: with one tool, that tool's "only" column. With both, an agent file always keeps a model of its own company; where "Both" names the other company, change the table in the `-both` block instead.

Say what will change and wait for yes. A new conversation picks it up. If they choose Fable, tell them it may use extra paid credits, and never put `fable` in a `claude -p` call.

## Remove

1. Read every `dev-team/installed.md`. If there is none, look for the two markers and the team's file names, show what you found, and remove only what the person confirms is from the dev team.
2. Show what will be removed and wait for yes.
3. Copy every file listed under "files created" (not the list, not the backups) into `dev-team/backup/<date-time>-removal/`, keeping the same sub-folders. If you can get the repository copy of the listed version and a file differs from it by more than its model lines, or you cannot compare, say so and ask before deleting it. Then delete the originals, each file by its own name from the list. Never use a wildcard (`*`) and never delete a folder with what is in it. A file that is not in the list stays. In a Codex project, deleting needs permission too (install step 6).
4. In each file with our block, delete from `<!-- dev-team:start -->` to `<!-- dev-team:end -->`, both included, and the empty line added before it. Do not copy the backup over the file: the person may have written there since. If the list says we created the file and now nothing is left in it (or only the `@AGENTS.md` line we added), delete it.
5. Delete folders only if the list says we created them **and** they are now empty.
6. Never touch anything under "skipped, already there".
7. Backups: if every file you removed was the same as the repository copy (model lines aside) and every file you took our block out of is now the same as its backup, delete the backups too, without asking, each file by its own name. Otherwise keep them, say where they are, and offer to delete them. Delete the list. Then delete the `dev-team/` folder if it is empty.
8. Say what was removed, what was left and why. Tell them to start a new conversation.
