Quickstart:

```bash
npx skills add https://github.com/darknesskiller/skills -s atlas-mode
```

```bash
npx skills update atlas-mode
```

[Source](https://github.com/darknesskiller/skills/tree/main/skills/engineering/atlas-mode)

## What it does

`atlas-mode` makes Atlas the main invoker. Atlas plans the work, dispatches lanes to subagents, checks their diffs and reruns their checks, then reports. Subagents write the code, tests, and docs.

## When to reach for it

Use `/atlas-mode <request>` when the work should be split across subagents and you want one agent accountable for the plan and the result. Small requests (a lookup, a question, a one-line edit) still get answered inline.

## Harnesses and models

Atlas picks its dispatch tool from the harness it runs in: `Agent` or `Workflow` in Claude Code, `Agent` or `workflow` in Pi, `subagent` in OpenCode, `spawn_agent` in Codex.

Every lane gets an explicit model and effort. Claude Code lanes use the 5.5 series: Haiku for mechanical work, Sonnet for normal code, Opus for prose, judgment, review, and hard work. Fable 5.2 runs only when you name it or two Opus `xhigh` runs of the same brief failed. Pi, OpenCode, and Codex lanes use `gpt-6.1` ids first and fall back to the matching `gpt-6` id.

## Briefs

Every brief opens by pointing the subagent at the skill's `worker.md`, which carries the rules a subagent would otherwise never see: the brief's bar is the whole bar, stay in scope, stop before irreversible actions, and return a fixed report. Briefs follow `/writing-for-agents` and get a `/unslop` pass. Code lanes carry a Red, Green, Refactor, Repeat loop; other lanes end on a completion criterion.

## Playbooks

Four playbooks cover the jobs that recur in real sessions: fan-out across many units, a single implementation lane, independent review and re-review, and bug fixes. Each one is built from corrections that kept coming back, such as proving the pipeline on one unit before fanning out, splitting review findings into important and nit so the review loop converges, and mutation-checking a regression test.

## It's working if

Before fan-out, Atlas names the blocking steps, the independent lanes, and the shared state it serialized. Each report lists the model and effort per lane and the checks Atlas reran itself.

## Where it fits

Use it when another agent should execute. Complements [parallel-agents](https://github.com/darknesskiller/skills/tree/main/skills/engineering/parallel-agents), the fan-out flow.
