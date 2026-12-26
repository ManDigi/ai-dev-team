# Which model does which job

This is the one place for model choices. To change one: edit this table, then tell your AI "Apply MODELS.md to my team". It updates the model lines in the agent files (and the two "both tools" blocks, if you use them).

"Effort" is how long the model thinks before it answers. Higher uses more of your plan.

| Team member | Job | Both | Claude only | Codex only |
|---|---|---|---|---|
| Planner (`planner`) | plan, structure | Astra, high | Opus, high | Astra, high |
| Builder (`builder`) | scoped code, tests | Sol, medium | Sonnet, medium | Sol, medium |
| Senior builder (`senior-builder`) | complex code, integration | Sol, high | Opus, medium | Sol, high |
| Fixer (`fixer`) | hard debugging | Sol, xhigh | Sonnet, high | Sol, xhigh |
| Problem solver (`problem-solver`) | last resort, after a failed high effort try | Astra, xhigh | Opus, xhigh | Astra, xhigh |
| Page maker (`page-maker`) | interfaces | Sonnet, high | Sonnet, high | Sol, high |
| Writer (`writer`) | documents, research | Sonnet, medium | Sonnet, medium | Sol, medium |
| Checker (`checker`) | reviews work it did not write | the other company: Opus high for Codex work, Sol or Astra high for Claude work | Opus, high, fresh context | Astra, high, fresh context |
| Helper (`helper`) | extra hands, small jobs | Opus, medium | Sonnet, medium (Haiku for chores) | Sol, medium |
| Designer (`designer`) | the look of a screen | Fable high (optional), else Opus high | Opus, high | Astra, high |
| Artist (`artist`) | drawings, motion ideas | Fable medium (optional), else Opus medium | Opus, medium | Sol, high |
| Guard (`guard`) | defensive last security look | Mythos only if your account has it, else Opus high | Opus, high | Astra, high |

## Names used in the files
- Claude: the short names `opus`, `sonnet`, `haiku`, `fable`. Your app picks the current version.
- Codex: Sol is `gpt-6.2-sol`, Astra is `gpt-6.3-astra`. At install your AI checks that your account has them. If not, it removes the model line, and Codex then uses the model of your current chat (or your own subagent default, if you set one).

## With both tools
The agent files work inside the tool that reads them: Claude agents run Claude models, Codex agents run Codex models. When the "Both" column names the other company, the lead calls it from the command line. The rules for that are in `claude/CLAUDE-block-both.md` and `codex/AGENTS-block-both.md`. With both tools and Claude as lead, the Helper is called with `opus`.

## Optional models
- **Fable** (Designer and Artist): may use extra paid credits. The files use Opus. To try Fable, change the `model:` line in `designer.md` or `artist.md` yourself. It is never used in a call from Codex.
- **Mythos** (Guard): only if your account lists it. Put the name your app shows in the `model:` line of `guard.md`. Otherwise leave Opus.

## Plans
Claude Code needs a paid Claude plan or API account. The Sol and Astra models need ChatGPT Plus or higher, or an API key; on other plans Codex may only offer its default model. Every plan has usage limits. That is why the lead takes the smallest route and never calls all twelve for one job. Check the current terms on the makers' own pages.
