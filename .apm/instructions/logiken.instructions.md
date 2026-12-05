---
description: Compare meaningful alternatives and record decisions in Logiken before acting.
applyTo: "**"
---

# Record decisions in Logiken

When the project's Logiken (decision-graph) MCP tools are available, use them
throughout the work without waiting for a reminder. Respect read-only requests.
If recording was requested but unavailable, show the comparison in chat and
say what remains unsaved. Never edit the database or generated tree by hand.

## Start with existing work

Read the project tree and use `get_task` and `get_decision` to recover current
state. Reuse stable IDs and honor existing selections. For new work, use
`upsert_task` with an ID, title, goal, acceptance criteria, impact (minor or
major), and parentTaskId when applicable. Before executing an open task, read
`get_task`. Wait for a blocking parent. Call `start_task` with expectedRevision
and the actual actor. When start review is required, wait for a human start or
explicit authorization with their identity and comment. Begin once in progress.

## Compare before committing to an approach

Pause when reasonable alternatives would change behavior, interfaces, data,
cost, risk, or future maintenance. Skip mechanical steps. If a requirement
already fixes the answer, preserve it as a constraint. Never invent alternatives
or imply that a past comparison took place.

1. Frame one concrete question. Derive shared criteria from the user's goals
   and evidence in the project. Identify at least two viable, materially
   different approaches. Consider keeping the current behavior when feasible.
2. Save the comparison with `upsert_decision` **before implementing**. Supply
   id, taskId, impact, question, criteria (id and description), and options
   (stable id, approach, pros and cons arrays with at least one concrete item
   each). Include the host sessionId when available. Preserve existing options
   when updating arrays. Link prerequisites with dependsOnDecisionIds and
   conditional choices with triggeredBy.
3. Show the question, criteria, and each option's benefits and drawbacks in
   chat. Recommend one, explain the decisive trade-off, and flag uncertainty.
   For example, when choosing a cache, compare repeated read cost against
   stale results and invalidation complexity. Give evidence a reviewer can check.
4. Let the user select in chat or the map unless they explicitly delegated
   this choice. Continue independent work while waiting. Re-read the decision
   before writing so a map selection is respected.

## Record the outcome and follow through

Use `resolve_decision` with the decision id, selectedOptionId, actual actor,
and a concise rationale tied to the criteria. Include any downstream contract.
For an explicitly delegated choice, record the agent as selector and pass
delegated true. Never infer delegation from a disabled review threshold.

If resolution stages a proposal, show its option, rationale, contract and
revision. Wait for human approval in the map or explicit approval of that
revision in chat. Only then, if still pending, use `approve_decision` with the
actual human reviewer and proposal revision. Recheck after edits. Never change
review settings without direction.

Verify the active selection with `get_decision` before dependent work. Revisit
stale choices when prerequisites change. Use `complete_task` once acceptance
criteria, subtasks and applicable decisions are satisfied. Report decision IDs,
outcomes and anything still awaiting input.
