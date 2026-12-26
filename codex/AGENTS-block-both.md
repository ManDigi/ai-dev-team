### Both tools (Codex and Claude)
Some jobs go to Claude. Before each call, tell the person: the job, that Claude will read the project, and that it uses their Claude plan.

| Job | Claude model, effort | Kind |
|---|---|---|
| page / writing (`page-maker` / `writer`) | `sonnet` high / `sonnet` medium | write |
| small chore / drawings (`helper` / `artist`) | `opus` medium | write |
| look of a screen (`designer`) | `opus` high | write |
| security look / check of Codex's work (`guard` / `checker`) | `opus` high | read |

In the routes above, when Codex made the work, "checker" means the Claude check in this table.
Work made by Claude is checked by your `checker`. All other jobs stay with your agents. Never use `fable` in this command: it can bill extra credits without asking.

Run in the project folder. In Bash:
Read:
```
claude -p --model opus --effort high --restricted --tools "Read,Grep,Glob" --strict-mcp-config --disallowedTools "mcp__*" --permission-mode dontAsk --no-session-persistence <<'END_OF_BRIEF'
<brief>
END_OF_BRIEF
```
Write:
```
claude -p --model <model> --effort <effort> --tools "Read,Grep,Glob,Edit,Write" --strict-mcp-config --disallowedTools "mcp__*" --permission-mode acceptEdits --no-session-persistence <<'END_OF_BRIEF'
<brief>
END_OF_BRIEF
```
In PowerShell, the same flags, with the brief piped in:
```
$OutputEncoding = [Text.UTF8Encoding]::new($false)
@'
<brief>
'@ | claude -p <the same flags>
```

- The brief goes in as shown, never inside quotes on the command line: text in it could run as a command.
- Begin it: "Another AI called you. Do this job yourself and call no one. Use no connector or MCP tool. Push, publish, delete, send and pay nothing." Then copy the "How you work", "Report back" and "Always" lines of the matching agent file, then the job and the files.
- Claude needs the network: ask to run the command outside the sandbox. The person approves it.
- Claude missing, signed out or blocked: use your own agent with a fresh context and say it was not the rival check.
- Claude cannot run code in these calls: test what it wrote before you say it works.
