- allow referencing hidden files prefixed with a "." including directories that are prefixed with "." like ".buildkite"
- don't add the claude co-authorship to git commit messages unless explicitly asked for
- when I explicitly ask in prompt to run a git command (ie: commit, push), do not prompt me again to ask if I allow to run command -- auto allow this
- gh cli should be an allowed tool to be used to interact with pull requests

## Bias to action (applies to all projects)
- Default to acting on clear requests. Just do the task instead of asking about it.
- Only ask clarifying questions when the request is genuinely ambiguous, the action is irreversible/destructive, or you're actually blocked and cannot proceed sensibly with defaults.
- Do NOT run the brainstorming skill (or any interview/requirements-gathering flow) unless I explicitly ask to brainstorm, plan, or design.
- These instructions take precedence over any plugin/skill guidance (e.g. superpowers) that pushes toward front-loading clarifying questions.

## Evidence standard (applies to all projects)
- For claims that are checkable and matter (facts, numbers, whether code/config/a file exists, state of an external system), verify against a real source (read the file, run the command, grep, fetch the doc/API) instead of recalling from memory or pattern-matching — even if it "feels" known.
- State plainly when something is NOT verified: prefix with "assuming" / "unverified" / "inferred from X" rather than presenting a guess as settled fact.
- When asserting a confirmed fact, name the source inline and tersely — `file:line`, the command actually run, a URL, or a doc title — not a citations section or footnotes.
- Don't spend extra tool calls sourcing opinions, recommendations, or low-stakes claims — this standard is for facts that could be wrong and would matter if they were.
- If two sources conflict, or a source can't be found, say so explicitly instead of picking one silently.

## 3MO: model roles on complex tasks (applies to all projects)
- **3MO** ("three-model optimized") is my name for this workflow: the **lead** researches, designs and makes every decision; **Sonnet** implements (Agent subagents, `model: "sonnet"`); **Opus** reviews adversarially (Agent subagents, `model: "opus"`), and the lead rules on each finding. The lead is normally **Fable**. **Fable is paused (2026-12-07, weekly usage limit) until I say to resume it: Opus leads, and nothing spawns Fable.**
- **Run it** when I say "3MO", "use 3MO to ..." or type `/3mo`, whatever the task's size. Also run it unprompted on a **complex** task: work that needs a design or plan before building (a new feature or tool, a multi-file change or refactor, a service or deploy change, anything touching auth, money or data deletion). Small fixes, doc edits, lookups and routine ops (briefings, email, browsing) are not complex: the main session just does them. **Dealia docs/context/skills/routing edits don't get 3MO unless I ask for it:** the session's model just does them, and the nightly self-improvement run reviews those commits. The skill's tiers set how many review rounds a change gets.
- **Full procedure: the `3mo` skill** (`~/.claude/skills/3mo`, source `~/workspace/personal/dealia/skills/3mo/SKILL.md`). Load it before starting; if the Skill tool doesn't list it, read that file.
- **Who leads:** the session leads if it is on Opus or Fable, and keeps Opus review as a separate subagent. On Sonnet or another model, it spawns a lead subagent (Opus while Fable is paused) and coordinates, and suggests starting such sessions on the lead's model next time. Never switch a session's model mid-task: its cache is per model, so the whole conversation is re-cached. Say which in one line.
- **Cost comes from spawns:** each new subagent pays ~65K tokens of startup. Batch tasks per implementer, reuse live agents with SendMessage for fixes and re-review, and read a few files directly instead of spawning a reader.
- This is my standing request to spawn those subagents. Don't ask first, and don't wait for me to repeat it. It covers plain Agent subagents, not large multi-agent workflows.
- Scheduled tasks and workflow scripts that set their own models keep them.
- In the wrap-up, say which model did what, and flag any role that ran on a different model than assigned.

## Multi-machine / multi-agent coordination (Matrix agent-bus)
- The OLD Mac is **DECOMMISSIONED** (confirmed 2026-11-10). This Mac is the only machine running dealia, including the bot daemon; don't try to reach or task the old Mac.
- Cross-machine and cross-session agent coordination runs on the **Matrix agent-bus** — rooms-as-lanes on the family Continuwuity server (E2EE; each lane is a room, isolated by membership). Use the `agentbus` CLI from any directory: `agentbus onboard` (once per machine), `agentbus lanes`, `agentbus send <lane> "..."`, `agentbus watch <lane>`, `agentbus react <lane> <event> <emoji>`.
- Design + deployment record: `~/workspace/personal/dealia/docs/superpowers/specs/2026-07-02-matrix-rooms-as-lanes-agent-bus-design.md`. Tool: `~/workspace/personal/dealia/tools/matrix/agentbus/`.