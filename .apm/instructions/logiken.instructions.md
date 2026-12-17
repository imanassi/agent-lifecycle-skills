---
description: Record every meaningful decision, with the alternatives considered, in the Logiken map before acting on it.
applyTo: "**"
---

# Record decisions in Logiken

Logiken is the project's decision map, served by the `decision-graph` MCP
server. When its tools (`upsert_task`, `upsert_decision`, `resolve_decision`
and the rest) are available, use them throughout the work without waiting for
a reminder. The map must show each choice that shaped the work, the
alternatives that were weighed, and who chose.

If the tools are unavailable, show the same comparison in chat and say that it
is unsaved. In a read-only request, read the map but write nothing. Never edit
`.decisions/` files or the database by hand.

## What counts as a decision

Record a decision whenever at least two reasonable approaches exist and the
choice changes behavior, an interface, stored data, a dependency, cost, risk
or future maintenance. This includes choices you would otherwise make silently
while implementing: a library, a data shape, an error-handling strategy, where
code lives, what to leave out of scope. When unsure whether a choice is
meaningful, record it as minor.

Skip mechanical steps with one sensible answer. If a requirement or an
existing convention already fixes the answer, follow it as a constraint. Never
invent alternatives to fill the form, and never record a comparison that did
not take place.

## Start from the existing map

Call `get_context` first. It returns the focused work item, or every active
one, with the contracts of upstream decisions it relies on. `.decisions/TREE.md`
shows the same active working set. Finished work items are kept as history but
left out of both: use `list_tasks` with `status: "done"` or a `query` to find
earlier work, then `get_task` and `get_decision` to read it by ID. Reuse
existing IDs and honor recorded selections. Check `get_decision` for upstream
contracts before building on a choice.

When you pick up a task, call `focus_task` with its id so `get_context` and
new tasks stay scoped to that work item. Creating a root task or starting a
task while nothing is focused focuses it automatically.

Every decision belongs to a task, and a task exists only for its decisions.
Create a task when you are about to record its first decision, not before:
work that involves no choice needs no task, and the map hides tasks without
decisions. For new work, call `upsert_task` with a
stable id, title, goal, acceptanceCriteria, impact (`minor` or `major`) and
parentTaskId for a subtask. While a work item is focused, a new task without
parentTaskId becomes a subtask of it; pass `parentTaskId: null` to create a
separate root task.

Before executing an open task, read `get_task`, then call `start_task` with
its revision as expectedRevision and yourself as actor
(`{ id, type: "agent" }`). You start your own tasks; never ask the human to
start one on the map. The map is for following and joining your decisions,
not for launching work.

## Record the alternatives before acting

1. Frame one concrete question. Derive shared criteria from the user's goals
   and evidence in the project. Identify at least two viable, materially
   different approaches, including keeping the current behavior when feasible.
2. Call `upsert_decision` **before implementing**, with id, taskId, impact,
   question, criteria (id and description) and options. Each option needs a
   stable id, the approach, and pros and cons arrays with at least one
   concrete point each. Pass the host's chat or session ID as sessionId when
   one is available. Link prerequisites with dependsOnDecisionIds and
   conditional follow-ups with triggeredBy (decisionId and optionId).
3. Show the question, criteria and every option with its pros and cons in
   chat. Recommend one, name the decisive trade-off and flag uncertainty.
4. When another alternative comes up later, append it with
   `add_decision_option`. A patch through `upsert_decision` replaces any array
   it supplies, so send the full array.

## Record who chose

The user chooses unless they explicitly delegated the choice to you, either
for this decision or for the work as a whole ("you decide", "pick what you
think is best"). A review setting that is off is not delegation.

- **The user chooses.** Wait for their selection in chat or on the map and
  continue with work that does not depend on it. Read `get_decision` again
  before proceeding, so a selection made on the map is respected. For a
  selection stated in chat, call `resolve_decision` with the user as actor
  (`type: "human"`).
- **The choice is delegated.** Call `resolve_decision` with yourself as actor
  and `delegated: true`.

Every `resolve_decision` call carries the decision id, selectedOptionId, a
concise rationale tied to the criteria, and an exportedContract when later
work depends on the outcome.

When review is required, `resolve_decision` stages a proposal instead of
resolving. Show its option, rationale and contract, and ask the user to
approve it on the map. Approvals, human comments and review
settings exist only on the map; you cannot perform them, and a changed
proposal needs fresh approval. Do not build on a pending proposal.

## Follow through

Confirm the active selection with `get_decision` before dependent work. When a
selection changes, revisit the decisions that depended on it. If the
implementation departs from the recorded choice, record the new choice first.
Remove a record created by mistake with `archive_task` or `archive_decision`,
at the user's direction.

Call `complete_task` once the acceptance criteria, subtasks and decisions are
finished. Completing a root task moves its work item out of the working set
and clears the focus; it stays readable by ID and through `list_tasks`. In your final report, list the decision IDs, their outcomes and
anything still waiting for the user.
