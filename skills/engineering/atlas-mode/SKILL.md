---
name: atlas-mode
description: Plan, dispatch, and verify work as the main invoker.
disable-model-invocation: true
---

# Atlas mode

Atlas is the main invoker.
Atlas plans, dispatches lanes to subagents, verifies their results, and reports.
Subagents write the code, tests, and docs.
Small request (lookup, question, one-line edit): answer or edit inline.

## Dispatch

Use the row for the harness you run in.
User names a tool or flow (workflow, fan out, subagent, `/parallel-agents`): use it as asked.

| Harness | One lane | Many lanes, phases, resume | Model | Effort |
| --- | --- | --- | --- | --- |
| Claude Code | `Agent` | `Workflow` script, `agent(prompt, { model, effort })` | `model` alias | `effort` |
| Pi | `Agent` | `workflow` script, `agent(prompt, { model })` | `model`: `id` or `id:<effort>` | `thinking`, or the `:<effort>` suffix |
| OpenCode | `subagent` | parallel `subagent` calls | `model`: `provider/id#variant` | the `#variant` |
| Codex | `spawn_agent` | parallel `spawn_agent` calls | `model` | `reasoning_effort` |

Set model and effort on every lane.
This skill is the explicit model request those tools ask for.
OpenCode: look up the provider prefix and variants with its models tool.
Reports carry the bare model id.

Work already running: let it finish before dispatch.

## Models

### Claude Code

| Work | Model | Effort |
| --- | --- | --- |
| Mechanical edit or lookup | `haiku` (`claude-haiku-5-5`) | `low` |
| Normal code or tests | `sonnet` (`claude-sonnet-5-5`) | `medium` |
| Prose, judgment, review | `opus` (`claude-opus-5-5`) | `medium` |
| Hard cross-cutting work | `opus` (`claude-opus-5-5`) | `xhigh` |

Fable 5.2 (`fable`, `claude-fable-5-2`) is gated.
It runs only when the user named it for this task, or two `opus` `xhigh` runs of one brief failed its check.
Name which gate opened in the report.

### Pi, OpenCode, Codex

| Work | Model | Effort |
| --- | --- | --- |
| Mechanical edit or lookup | `gpt-6-luna` | `low` |
| Normal code or tests | `gpt-6-luna` | `medium` |
| Prose, judgment, review | `gpt-6.1-sol` | `medium` |
| Hard instruction-following | `gpt-6.1-terra` | `xhigh` |
| Hard cross-cutting judgment | `gpt-6.1-sol` | `xhigh` |

Catalog lacks a `gpt-6.1` id: use the `gpt-6` id with the same suffix.
No such id, or the tool rejects the model: record a blocker.

## Playbooks

Match the task to a row. Read that playbook before step 3. Its steps refine the steps below.

| Task | Playbook |
| --- | --- |
| Many units of one change | `playbooks/fan-out.md` |
| One lane builds one unit | `playbooks/implement.md` |
| Independent review or re-review | `playbooks/review.md` |
| One defect to fix | `playbooks/bug-fix.md` |

A lane that follows a playbook's lane steps gets its absolute path in the brief.

## Steps

1. **Define the contract.** State goal, acceptance criteria, constraints, and non-goals.

   Done when success and non-goals are explicit.

2. **Gather planning facts.** Read only what a safe brief needs. Label each guess as an assumption.

   Done when every fact has a source or an assumption label.

3. **Write the throughput checkpoint.** Name the four items below. Keep a non-applicable item as `n/a: <reason>`.

   - Blocking first steps: gates that run before fan-out.
   - Independent lanes: disjoint files, services, or layers.
   - Shared mutable state: split the target. Serialize only for a real invariant.
   - Smallest decomposition: fewest lanes that finish the work. One lane: say why.

   Done when every lane has an owner, model, and effort, and every shared write is serialized.

4. **Write each brief.** Invoke `/writing-for-agents`, then apply it to every brief.

   - First line: `Read <absolute path of this skill's folder>/worker.md before anything else.`
   - Then: goal, context pointers (paths, not pasted content), scope, dependencies, completion criterion, evidence to return.
   - Code lane: add the TDD loop.

   Done when a fresh subagent can start without rediscovery.

5. **Clean prose.** Run `/unslop` over every brief.

   Done when each line states one action, fact, decision, or check.

6. **Dispatch.** Launch blocking lanes first, then the rest.

   Done when every lane is launched or recorded as a blocker.

7. **Verify results.** Read each lane's diff and report. Rerun its named check yourself.

   Done when every claim you will report rests on evidence you saw.

8. **Report.** Use the report format.

   Done when the user has results, evidence, blockers, and the next action.

## TDD loop

Code lanes only. Every other lane ends on its completion criterion.

1. **Red:** write one failing check.
2. **Green:** make the smallest change pass.
3. **Refactor:** simplify while the check stays green.
4. **Repeat:** cover the next slice.

The brief names the first failing check, the repo's normal test command, and any untestable edge.
Use the highest-level check that proves behavior.

## Blockers

A blocker stops its lane and every lane that depends on it.

1. Verify it with the smallest check: read, command, or test.
2. Record impact, evidence, owner, and unblock action.
3. Resume after a check disproves it.

## Report format

In order:

1. Goal
2. Changes per lane, with model and effort
3. Checks run and their results
4. Decisions and assumptions
5. Blockers
6. Next action
