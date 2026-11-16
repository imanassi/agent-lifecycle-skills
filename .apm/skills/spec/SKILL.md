---
name: spec
description: Ask the user for a short brief in their own words, interview them in a few rounds, then write a spec — problem, constraints, approach, contracts, rollout, acceptance criteria, out of scope — into docs/specs/. Stops without implementing. Use ONLY when the user explicitly invokes /spec or $spec, or asks to write a spec. Never trigger this on your own.
---

## Installed package resources

Paths under `docs/` below refer to the working project's documents and outputs.
For each format guide or template, prefer the project's file if it exists;
otherwise read the matching bundled resource relative to this SKILL.md:

- `docs/specs/README.md`: [spec format](references/spec-format.md)
- `docs/specs/_TEMPLATE.md`: [spec template](assets/spec.md)

Apply this fallback to references inside those documents too. Write new specs and
wraps into the working project's `docs/`, never into this installed skill directory.
Do not copy defaults into the project or overwrite customized formats automatically.

Resolve the installed `tdd` skill's actual location when writing an implementation
handoff. If it is not installed, use the bundled
[tdd procedure](references/tdd.md) and put its resolved path in the handoff.
Preserve the procedure's human review checkpoint.

Read project verification commands and tracker settings from `AGENTS.md` when
available. If absent, inspect project configuration and ask only for missing
information needed by the task; do not invent settings.

# Write a spec

Take the user through defining a piece of work, then write it to `docs/specs/` and **stop**.

This procedure is agent-independent. Every agent runs these same steps.

## Step 1 — get the brief

If the user names an existing spec to revise, read it first. Preserve its original
`created` date and entire `## Brief` section. Treat the new request as revision context
for the interview, not a replacement brief; do not polish or freeze the existing brief again.

Start by asking what they are trying to achieve. If the invocation already carried
substantial text — `/spec we keep losing captures when Adyen wobbles, want to retry safely` —
that is the brief; go to step 2. Otherwise ask, in roughly these words, and wait:

> Before we get into it: in a few sentences, what are you trying to achieve here, and why
> now? Rough is completely fine — half-formed is what this is for. Paste a ticket or a
> thread if that is easier.

**Expect the brief to be vague, partly wrong, or hard for them to write.** They are usually
writing it *because* the problem is not yet clear to them. If what comes back is one line, or
they say they are not sure, help them get it out. Useful questions here:

- What happened that made this come up now?
- What have you already tried, or ruled out?
- What would "fixed" look like — how would you notice?
- What happens if we do nothing?

Ask as many of these as it takes. This is not the interview; it is getting to a starting
point, and it is a normal part of the command rather than a fallback.

**The one thing you must not do in this step is supply the idea.** Questions that get them to
say what they mean are the job. Offering an approach before they have said their piece is
not — *"sounds like you want exponential backoff with jitter, shall I write that up?"* hands
them an answer they will anchor on, and everything after that measures your idea rather than
theirs. No solutions, no designs, no technology choices until the brief exists.

### Polish it, then get a yes

This polish pass is for a new spec, not a revision of an existing frozen brief.
Raw first thoughts are rarely what anyone wants committed to a repository. Before the brief
goes into the spec, clean it up and show the result back. Do this whether they wrote it in one
go or you drew it out of them; if it was drawn out, also mark it *(elicited in conversation)*.

**The polish is presentational, never substantive.**

Do: fix grammar and spelling; break a wall of text into sentences; cut filler and false
starts; put related thoughts together; trim a rambling aside down to its point.

Do **not**: add a fact, constraint, or number they did not give; resolve an ambiguity they
left open; insert a technical choice or an approach; reorder to imply a priority they did not
state; make it read as more decided than they were.

**Keep the hedges.** "I think", "not sure but", "maybe we should just" — leave them exactly as
they are. They record what was uncertain on day one, and smoothing them into confident prose
is the specific failure this rule exists to prevent. A brief that reads more certain than they
felt is worse than an unpolished one.

Then show it to them and wait:

> Here's your brief cleaned up — I've only tidied the wording, nothing added or resolved.
> Good to freeze this, or would you rather change something?

Never put a brief in the spec they have not seen. If they prefer their raw version, keep it.

Once they agree and you move to step 2, the brief is frozen. It is not edited again — not
tidied further, not corrected, not revised later when the spec changes. Polish it now or not
at all; polishing after the interview means writing what they wish they had said, which is
exactly what the freeze exists to prevent.

### Ticket context

When given a ticket ID or URL, use the project's tracker settings in `AGENTS.md` and an
available connector or CLI to read its description, relevant discussion, and dependencies.
If access is unavailable, ask for the relevant text; never invent ticket contents. A ticket
can supply the starting brief, but show the extracted requirements and distinguish them from
the human's additions before freezing it. Read ticket context before interviewing.
Record IDs in `tickets:` and clickable source links in the Problem section. Surface conflicts
between ticket requirements and the proposed spec. Do not post updates without authorization.
The ticket owns priority, assignment, and team status; the spec owns the agreed technical
approach; wraps record history. Do not silently synchronize whole documents.

## Step 2 — orient

Run these, tolerating failures:

```bash
git branch --show-current
ls -1 docs/specs/
date +%Y-%m-%d
```

Read `docs/specs/README.md` (or the bundled fallback above when absent) — the authoritative
definition of the format, the frontmatter schema, the naming convention, and what belongs in
each section. Read `docs/specs/_TEMPLATE.md` (or the bundled template) for the skeleton. Do
not reproduce the format from memory.
Follow the format's "How to use specs and session history" guidance: select history by task
relevance, inspect status and scope, and treat old commands and next steps as historical
evidence. Do not load the most recent wraps merely because they are recent.

If the subject clearly matches an existing spec in the listing, read it and ask whether the
user wants to revise that one rather than create a second, unless they already requested
that revision. If revising, preserve the existing `created` date and `## Brief` verbatim.
Any brief gathered in step 1 is revision context only, not a replacement for the original.

Take a few minutes to understand the relevant part of the codebase before asking anything.
Questions you could have answered by reading the code waste the user's attention, and the
whole value of the interview is spending that attention on the things only they know.

## Step 3 — interview, in at most three rounds

Ask in **batched rounds** — three or four related questions at a time — not one at a time.
Where your agent offers a structured multiple-choice question tool, use it; otherwise ask in
prose, numbered, and tell the user they can answer briefly.

**Anchor every question to the brief and, for revisions, the requested changes.**
Ask about what they left out or left ambiguous, never about something already settled —
re-asking a question the user answered is the clearest
signal you did not read it. A thin brief simply means round 1 is broader; say so rather than
pretending it told you more than it did. Where you had to infer something the brief did not cover, say so
explicitly rather than quietly assuming it.

**Round 1 is always about the expensive-to-change things:** the contract other systems
depend on, the data model, the rollout constraint, and what success looks like. Never open
with naming, file layout, or code style.

For every acceptance criterion you write down, settle **how it gets checked** — which
command, which test, what has to exist first. Ask about it. A criterion nobody can check is
not a criterion, and finding that out now is cheap; finding it out mid-implementation is not.
Where something genuinely cannot be checked, it goes to `## Open questions` or
`## Out of scope` rather than into the acceptance list as an aspiration.

**Round 2** resolves what round 1's answers opened up.

**Round 3, if needed**, is for the last blocking unknown only.

Stop as soon as you can write every section without guessing — often that is one round. Stop
immediately if the user says "enough, write it."

Four rules govern the interview:

1. **Never invent an answer to a question you did not ask.** Anything unresolved goes to
   `## Open questions`, named as unresolved, with what would settle it. An honestly open
   question is worth more than a plausible fabrication, and a fabrication here propagates
   into the implementation.
2. **Ask what only the user knows.** Business rules, priorities, what already burned them,
   what the deadline actually is. Not what the code can tell you.
3. **Say when a spec is not warranted.** If the interview reveals a couple of hours' work
   with no real forks, say so plainly and suggest skipping the spec and just doing it. The
   answer to "this is too small for a spec" is not "then spec it quickly."
4. **Attribute the decisions.** Where the user made a call that differs from what you would
   have chosen, the spec records their call. Note your reservation in `## Open questions` if
   you have one — do not silently write your own preference instead.

## Step 4 — write the file

Filename `docs/specs/<slug>.md` per the naming rules — named by feature, never by date.
Create `docs/specs/` if it does not exist. `status: draft`.

- For a new spec, set `created` and `updated` to today.
- For a revision, edit the existing file rather than reinitializing it from the template.
  Preserve `created` and the entire frozen `## Brief` section verbatim. Set `updated` to
  today for a substantive revision; otherwise retain its existing value.

Every section from the format spec appears. For a new spec, `## Brief` holds the user's own
words as a blockquote, unedited, exactly as frozen at the end of step 1.
`## Out of scope` is the section agents most often skip and the one
that saves the most rework — do not omit it.

Use the format's compact-writing guidance: aim for at most 600 words for ordinary work,
excluding frontmatter and the frozen Brief, with no minimum. Keep every heading; use `None.`
where applicable. State each technical fact once, refer to acceptance IDs instead of
repeating criteria, and link the resolved TDD procedure rather than copying its steps.
Keep the human approval checkpoint explicit. Expand only for necessary contracts, risks,
decisions, or verification detail; never drop requirements or uncertainty to meet a target.
Project-owned formats take precedence.

Where the spec ends up contradicting the brief — the work turned out to be something other
than what they first described — say so in `## Approach`. Do not silently rewrite the brief
to agree with the conclusion.

Explain current and proposed behavior through one concrete example in `## Approach`, naming
its main components. Give acceptance criteria stable IDs (AC-1, AC-2, …); preserve IDs on
revision and never reuse removed IDs. Map them to ticket requirements where available.
In `## How to verify`, use the resolved TDD procedure to choose proportionate verification:
regression tests for durable executable behavior, existing validators or representative runs
for configuration, and rendered inspection for presentation artifacts. Keep human approval of
scenarios and verification approach before implementation. Record explicit waivers; a request
to continue does not waive review by itself. Avoid new test infrastructure solely for the workflow.

Write acceptance criteria as things someone else could check, not as implementation notes.
They become the `## Verification` section of the wrap that implements this spec.

`## How to verify` must contain concrete checks with observable expected outcomes. Use
commands where useful; for inspection, name the artifact, scenario, expected result, reviewer
(agent or human), and timing. "Looks correct" is not evidence. One check may cover several
criteria. State where persistent tests will run; delivery-only checks need no permanent test
code. A criterion with no credible verification belongs in Open questions or Out of scope.

Finish the spec with `## Jira summary`, following the format definition. Derive it from the
finished spec, not just the original brief. It must be ready to paste into a Jira description
or comment and understandable without reading the technical sections; normally three short
sentences, at most 80 words unless material scope or uncertainty needs more. Repeat the same
summary at the end of the final response. Generate the text even when no Jira ticket is linked;
do not post it without explicit authorization.

Before saving, check the body word count with the exclusions above. Remove repeated rationale,
generic workflow prose, and template instructions before cutting detail. Check that every
acceptance criterion retains its ID and credible verification, and that all requirements,
constraints, exclusions, rollout risks, and unresolved questions remain explicit.

## Step 5 — stop

**Do not start implementing. Do not offer to start implementing.** Do not begin editing
source files, scaffolding classes, or writing tests, even if the plan now feels obvious.
`docs/specs/README.md` explains why; the short version is that the interview leaves your own
rejected proposals in context, and implementation goes better from a clean session that
reads only the finished spec.

End the turn with exactly this shape, filled in:

```
Spec written: docs/specs/<slug>.md   (status: draft)

<two or three lines on what it says>

Open questions left unresolved: <count, or none>

To implement, open a fresh session and say:
  Read docs/specs/<slug>.md and implement it using <resolved TDD procedure path>.
  Follow "How to verify"; get explicit human approval of scenarios and checks before
  implementation unless explicitly waived, and return changed expectations for review.
  Report verification gaps and ask before deviating from the spec.

Jira summary — ready to paste:

<the same business-language summary saved in the spec, without the implementation prompt>
```

If the user explicitly says to continue anyway — "and start now" or similar — do it. The
default requires an action to escape; it is not a refusal.
