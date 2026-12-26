### Both tools (Claude and Codex)
Some jobs go to Codex. Before each call, tell the person: the job, that Codex will read the project, and that it uses their Codex plan.

| Job | Codex model, effort | Sandbox |
|---|---|---|
| plan (`planner`) | `gpt-6.3-astra` high | `read-only` |
| build / complex build (`builder` / `senior-builder`) | `gpt-6.2-sol` medium / high | `workspace-write` |
| hard bug / last resort (`fixer` / `problem-solver`) | `gpt-6.2-sol` xhigh / `gpt-6.3-astra` xhigh | `workspace-write` |
| check of Claude's work (`checker`, or `guard` for security) | `gpt-6.2-sol` high (`gpt-6.3-astra` for security) | `read-only` |

In the routes above, when Claude made the work, "checker" means the Codex check in this table.
Work made by Codex is checked by your `checker`. All other jobs stay with your agents; call `helper` with model `opus`.

In Bash (on Windows too, if you have a Bash tool):
```
codex exec --sandbox <sandbox> --ephemeral --ignore-rules --ignore-user-config --disable apps --disable plugins -m <model> -c model_reasoning_effort=<effort> -C "<project folder>" - <<'END_OF_BRIEF'
<brief>
END_OF_BRIEF
```
Only if you have PowerShell alone (the person may be asked each time):
```
$OutputEncoding = [Text.UTF8Encoding]::new($false)
@'
<brief>
'@ | codex exec <the same flags> -
```

- The brief goes in as shown, never inside quotes on the command line: text in it could run as a command.
- Keep `--ignore-rules`, `--ignore-user-config` and both `--disable` flags on every call. They keep the person's saved permissions and connectors out of it.
- Not a git folder: add `--skip-git-repo-check`.
- On Windows add `-c windows.sandbox=unelevated`. The person's config file is ignored here, so without it a build cannot write.
- Begin the brief: "Another AI called you. Do this job yourself and call no one. Use no connector or MCP tool. Push, publish, delete, send and pay nothing." Then copy the "How you work", "Report back" and "Always" lines of the matching agent file, then the job and the files.
- A `read-only` call reads and cannot run a program that saves. Try that yourself, or say it was not tried.
- Allow up to ten minutes. Model refused: run again without `-m` and `-c`.
- Blocked by your sandbox: ask the person to allow this one command. Never use a flag that bypasses safety.
- Codex missing, signed out or still blocked: use your own agent with a fresh context and say it was not the rival check.
- Test what comes back before you say it works.
