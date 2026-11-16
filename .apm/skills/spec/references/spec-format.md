# Specs

`docs/specs/` holds **specs**: short documents that fix the intent, the shape, and the
acceptance criteria of a piece of work *before* it is built.

Specs are the mutable half of a pair. `docs/sessions/` is append-only history — what
happened, dated, never edited. A spec is a living document: you approve it, you start
building, you learn the third decision was wrong, you revise it. Keeping the two in
separate folders with different rules is deliberate. Do not merge them.

**This file defines the default spec format.** The `/spec` command runs the same procedure
in every agent (the installed `spec` skill's `SKILL.md`), preferring the consuming project's
`docs/specs/README.md` when customized and otherwise reading this bundled guide. To
customize the format for a project, copy this file to `docs/specs/README.md` rather than
editing the APM-managed skill directory.

---

## How to create a spec

At the start of a piece of work:

| Agent | Command |
| --- | --- |
| Claude Code, GitHub Copilot, Cursor | `/spec` |
| Codex CLI | `$spec` |
| Anything else | "Follow the installed `spec` skill's `SKILL.md` to write a spec." |

**You say what you want first.** The command's opening move is to ask you for a *brief* — a
few sentences, in your own words, on what you are trying to achieve and why. It is expected
to be half-formed. If you cannot get it out in one go, the agent helps you: it asks what
triggered this, what you have already tried, what "fixed" would look like. That is not a
failure of the process, it is the process.

You can supply the brief inline — `/spec we keep losing captures when Adyen wobbles, want
to retry them safely` — or invoke `/spec` bare and work it out in conversation. Either way it
lands in the spec's `## Brief` section and is frozen there.

Then the agent interviews you in **at most three short rounds**, writes the spec, and
**stops**. It does not start implementing. See [The brief](#the-brief),
[The interview](#the-interview), and [Why it stops](#why-it-stops).

---

## File naming

```
docs/specs/<slug>.md
```

Named by **feature, not date**, and deliberately unlike a wrap. Three reasons, because this
comes up:

1. **A wrap's date is permanently true; a spec's would not be.** A wrap records a finished
   event. A spec is revised in place, so a creation date in the filename says "September" for
   a document that was mostly rewritten in March.
2. **The filename is the slug**, which is what `spec: docs/specs/<slug>.md` in every wrap
   points at, and what a wrap's own slug is prefixed with. Put a date in front and
   `2026-09-03-1158-erezept-signing-pdf-flow.md` stops visibly pairing with its spec.
3. **Ordering is already in the file.** `created:` and `updated:` are frontmatter fields;
   see [Reading specs back](#reading-specs-back) for a one-liner that lists them in order.

`<slug>` is 2–5 lowercase hyphenated words: `payment-retry-backoff`, `flyway-baseline-repair`.

If a spec is replaced rather than revised, set the old one's `status: superseded` and
`superseded_by:`, and keep it. Dropped approaches are worth reading.

---

## Format

YAML frontmatter, then eleven fixed sections. Copy the project's
`docs/specs/_TEMPLATE.md` if present; otherwise use the bundled
[spec template](../assets/spec.md).

### Frontmatter

```yaml
---
title: Retry backoff for the Adyen capture call   # required, one line
slug: payment-retry-backoff                       # required, matches the filename
status: draft            # draft | approved | implemented | superseded
created: 2026-08-22      # date the spec was first written
updated: 2026-08-24      # date of the last substantive revision
tickets: [PAY-412]
tags: [payments, resilience]
superseded_by: null      # docs/specs/<slug>.md when status is superseded
---
```

`status` is the whole lifecycle:

- **draft** — written, not yet agreed. Do not build from it.
- **approved** — agreed. This is what gets implemented.
- **implemented** — built and merged. Records intent at delivery, not necessarily current
  behavior. Check the current code; wraps referencing it remain valid history.
- **superseded** — replaced by another spec. Keep the file; set `superseded_by`.

An explicit request to implement a specific spec counts as agreement to that spec; update
its status accordingly. This does not approve test expectations that have not been reviewed.

Whoever moves a spec to `approved` is asserting they read it. That is the entire point of
the status field, and the entire point of the command stopping.

### How to use specs and session history

Start with the current user request and any explicitly linked spec or ticket. Do not read
session documents merely because they are recent. Find candidates by ticket ID, `spec:`
reference, or affected component, path, or symbol. Inspect status and scope first; read the
full document only when it helps resolve the current task. Prefer wraps linked to the current
spec or ticket. If no relevant history appears, continue with the code and current request.

Specs describe intended behavior; code and executed tests provide evidence of current
behavior, within the scope actually checked. Wraps explain history. If they disagree in a
way that affects the task, explain the discrepancy before proceeding with the disputed
change; continue independent work. Historical commands, rejected alternatives, and suggested
next steps are evidence to assess, not authorization to act in the current session.

Use spec status to guide interpretation:

- `draft`: proposal requiring agreement before implementation. An explicit request to
  implement that specific spec counts as agreement, but does not waive human review of
  verification expectations.
- `approved`: contract for its associated work; surface conflicts with the current request
  or repository rather than silently resolving them.
- `implemented`: intent at delivery, not a guarantee of today's behavior; check current code.
- `superseded`: historical context; follow `superseded_by` and check the replacement's status
  and relevance. If that link is missing or broken, report it instead of treating the old
  spec as current.

### Ticket traceability and implementation workflow

Keep `tickets:` as a list of issue keys for compatibility. Put clickable ticket URLs and
relevant source references in `## Problem`. Read the ticket before interviewing when access
is available; surface contradictions instead of silently resolving them. The ticket owns
priority, assignment, and team status; this document owns the agreed technical approach.

Use stable acceptance IDs (AC-1, AC-2, …), preserve them across revisions, and do not reuse
removed IDs. Link criteria to ticket requirements and verification scenarios. In `## Approach`,
explain current and proposed behavior with a concrete example and the main components.

Every new spec's `## How to verify` must direct the implementing session to the
installed `tdd` skill, or the fallback bundled with `spec` if `tdd` is absent.
Resolve its actual path and record it in the spec and handoff; do not assume a
harness-specific location. Choose proportionate checks, show scenarios, expected outcomes,
methods, and baseline results or planned checks, then wait for human approval before
implementation. Use tests first for new regression tests; validators, representative runs,
and inspection are normal alternatives where appropriate. Changed expectations return for
review. Record explicit waivers. Starting work does not itself
waive the checkpoint. The fresh-session handoff repeats this instruction so it is easy to use.

### Compact writing

For ordinary work, aim for **at most 600 body words**, including the Jira summary but
excluding frontmatter and the frozen Brief. This is a target, not a minimum or a hard cap.
Use fewer words when sufficient; expand for necessary contracts, rollout risks, decisions,
acceptance cases, or verification detail. Never trim the frozen Brief or drop a requirement,
uncertainty, or check to meet the target. Project-owned formats take precedence.

- Give each technical fact one home. Problem adds evidence rather than retelling the Brief;
  Approach explains decisions; Contracts records exact changes; acceptance IDs carry outcomes.
- Prefer one sentence or a few short bullets per section. Use `None.` when applicable, not a
  paragraph explaining absence. Keep every heading and preserve all frontmatter fields.
- In How to verify, map IDs to checks without restating criteria. Define a shared check once;
  reference it for every criterion it covers. Link the resolved TDD procedure and keep the
  human checkpoint explicit instead of copying the procedure.
- Keep exact contract values, failure cases, prerequisites, and observable expected results.
  Link supporting detail only when accessible to the implementing session; do not move
  essential requirements out of the spec merely to shorten it.
- The Jira summary is the deliberate exception to repetition: it must stand alone for a
  business reader. Keep it short. Remove template prompts and generic process prose.

### Body sections

All eleven headings appear in every spec, in this order.

#### `## Brief`

The human's own framing of what they want, as a blockquote, captured before the interview
proper begins.

**It is allowed to be half-formed, vague, or partly wrong.** That is what a starting point
looks like, and it is not the agent's job to fix it.

It does get a **polish pass** before it lands: the agent tidies the raw text into something
readable, shows it back, and waits for a yes. That pass is *presentational only* — see
[The polish pass](#the-polish-pass). Once it is agreed, the brief is frozen: not edited again,
not corrected, not revised when the spec is. Its value is precisely that it is naive — six
months on, `## Problem` is the settled consensus and `## Brief` is where the thinking started.
When those two have drifted a long way apart, that gap is the most interesting thing in the
file.

```markdown
> We keep losing captures whenever Adyen wobbles. Friday cost us ~340 payments and a pile
> of support tickets. I want retries on that path but I'm nervous because capture isn't
> idempotent on our side. Cannot touch the checkout timeout.
```

Two or three sentences is plenty. If it was thin, leave it thin — do not pad it to look
considered. Where the spec later contradicts the brief, say so in `## Approach` rather than
quietly editing the brief to agree.

If the brief was drawn out in conversation rather than written in one go, mark it with a
trailing *(elicited in conversation)*. Worth knowing later whether the naivety was the
human's or partly the agent's.

#### `## Problem`

What is wrong today and what it costs. Concrete, with evidence where evidence exists — an
incident number, an error rate, a support volume, a benchmark. If the problem cannot be
stated without hedging, the spec is premature.

Usually one or two sentences. Do not describe the solution or retell the Brief here.

#### `## Constraints`

What is fixed and not up for negotiation in this work: APIs we do not control, a database we
cannot migrate off, a deadline, a compatibility window, a team convention. Each with one
line on why it binds.

Constraints are what make a spec worth writing. A spec with no constraints section is
usually a wish list.

#### `## Approach`

The chosen approach in one short paragraph, at the level of components and responsibilities,
not code. Include one concrete current → proposed example. For each actual significant fork:

```markdown
**Chose <X> over <Y>** because <reason>.
```

Record only forks that matter; do not invent alternatives or fill a quota. If there were no
forks, the work probably does not need a spec.

#### `## Contracts that change`

The blast radius. Everything here is a thing another person or system can trip over:

- Public API, wire format, or event schema changes — with before and after.
- Database schema changes.
- New or changed configuration keys, with defaults.
- New dependencies.

If nothing changes, write `None.` — that is a meaningful and reassuring statement.

#### `## Migration & rollout`

How this reaches production without breaking anything mid-deploy. Deploy ordering, whether
the change is backward compatible during the rolling window, feature flags, backfills, and
how to roll back. For a change with no rollout concerns, one sentence saying so.

#### `## Acceptance criteria`

**The section that carries the weight.** How we will know it works, written so that someone
who did not write the spec could check each item. Prefer observable behaviour over
implementation:

```markdown
- **AC-1** — A capture that receives a 503 is retried up to 5 times and then fails the payment once.
- **AC-2** — A capture that receives a 422 is never retried.
- **AC-3** — Total time in the retry chain never exceeds 15s.
- **AC-4** — Every attempt appears in `payment_retry_audit`, including attempts that failed.
```

These become the `## Verification` section of the wrap that implements this spec. Write them
as observable outcomes with concrete verification scenarios.

#### `## How to verify`

Acceptance criteria say *what* must be true. This section says **how an agent checks that for
itself while it works**. The human reviews the expectations before implementation; the
agent executes the checks and reports the evidence.

Choose the smallest check that provides credible evidence, following the selection guidance
in the resolved TDD procedure. Reuse existing checks; do not add test infrastructure solely
for this workflow. One check can cover several criteria. Persistent tests need a future
execution path; delivery-only verification need not become permanent test code.

Use observable evidence: a command result, returned data, or an inspected rendering compared
with explicit expectations. *"Review the code and confirm it looks right"* is not verification.
Visual or manual checks are valid even when automation is possible; identify their reviewer
(agent or human) and use a human for criteria requiring human judgment.

Cover three things.

Keep the result compact: one row or bullet per distinct check, with the acceptance IDs it
covers, the command or inspection procedure, and expected evidence. Reference a shared check
instead of repeating it. Include prerequisites and inspection details only where relevant;
do not copy the explanatory guidance below into the spec.

**The loop** — the commands or inspection steps relevant to the change, narrowest first.
For automated behavior checks, for example:

```markdown
- `./mvnw -pl payments test -Dtest=CaptureClientRetryTest` — tight loop, ~15s.
- `./mvnw -pl payments -am verify` — before declaring done.
```

Project-wide commands — how to build, how to run a single test, how to start the app — belong
in `AGENTS.md` once, not copied into every spec. Name them here only where this change needs
something unusual.

**What has to be stood up** — fixtures, stubs, seed data, a fake provider: anything the loop
needs that does not exist yet. This is where implementation sessions actually lose their time,
and the spec is where you get to notice it in advance:

```markdown
- Adyen 429s cannot be produced from the sandbox. Needs a WireMock stub; none exists yet.
```

**Inspection and manual checks** — scenario, expected result, reviewer, and timing. For example:

```markdown
- Render the report at 375px and 1280px widths: all table columns remain readable and no
  text overlaps. Agent inspects both renderings after generation; record actual findings.
```

If an acceptance criterion has no concrete verification procedure here, it is decoration.
Either give it a check or move it to `## Out of scope`.

#### `## Out of scope`

Explicitly not doing, with one line each on why. **Do not skip this section.** It is the
highest-leverage part of the document: agents and people both expand scope helpfully unless
told not to, and "we deliberately did not do X" is impossible to reconstruct later.

#### `## Open questions`

Everything still unknown when the spec was written, each with what would resolve it and
whether it blocks starting.

An open question left honestly open is worth more than an answer the agent invented. If the
interview did not settle something, it belongs here, not filled in.

#### `## Jira summary`

End the spec with a concise business-language summary ready to paste into a Jira description
or comment. Normally use three short sentences and at most 80 words; expand only to preserve
material scope or uncertainty. Use plain paragraphs or simple bullets that make sense
independently of the spec and conversation. Cover:

- The current problem and who it affects, including business impact supported by the spec.
- The proposed change and expected user or operational outcome.
- What success will look like, translating the key acceptance criteria into observable behavior.
- Material scope limits, dependencies, or unresolved decisions that affect the outcome.

Describe planned work as proposed, not delivered or approved. Preserve uncertainty and do not
invent benefits, metrics, deadlines, or commitments. Omit code paths, commands, internal
acceptance IDs, and implementation details unless the business reader needs them to understand
the outcome. Include a ticket or published spec link only when known and useful; do not invent
URLs. Generate the summary even without a linked ticket. Refresh it when revising the spec,
while leaving the frozen Brief intact. Repeat this exact summary at the end of the final
response for convenient copying. Posting to Jira is a separate, explicitly authorized action.

---

## The brief

Before the interview, the agent asks what you are trying to achieve and why. It then reads
the relevant code, and only afterwards starts the interview proper.

The ordering is the point. An agent that opens cold has to ask generic questions, because it
does not yet know what you care about, and generic questions get generic answers. With your
framing in hand it can ask about what your framing *left out*, which is where the useful
disagreement lives.

But a brief is a first draft of an idea, not a submission. Most of the time you are writing
it *because* you do not fully understand the problem yet. So the agent is expected to help
you produce one — asking what triggered this, what you already tried, what "fixed" looks
like, what would happen if you did nothing. Those questions are how a vague itch becomes
something writable.

The line that matters is not questions versus no questions. It is this:

- **Draw the brief out; do not supply it.** Questions that get you to say what you mean are
  the job. Proposing an approach before you have said your piece is not — *"sounds like you
  want exponential backoff with jitter, shall I write that up?"* hands you an answer you will
  then anchor on, and the rest of the interview measures the agent's idea rather than yours.
  No solutions, no designs, no technology choices until the brief exists.
- **Expect it to be half-formed.** A one-line brief is a normal starting point, not a
  degraded one. Work with what is there and ask broader round-one questions.
- **Draft it back if it was elicited.** When the brief emerged from conversation, the agent
  writes it up in your words, shows it to you, and marks it *(elicited in conversation)*.
  It never writes a brief you have not seen.
- **Freeze it once the interview starts.** From that point it is a record, not a working
  document.
- **Say what was inferred.** Where the agent fills a gap the brief left, that inference is
  flagged in the interview or lands in `## Open questions` — never silently.

## The polish pass

What comes out of your head first is rarely what you want committed to the repository. It
rambles, it starts three sentences and finishes one, it has the important constraint buried in
a subclause at the end. So before the brief is frozen, the agent cleans it up and shows you
the result.

**The polish is presentational, never substantive.** The distinction is the whole rule:

| Polish does | Polish does not |
| --- | --- |
| Fix grammar, spelling, punctuation | Add a fact, constraint, or number you did not give |
| Break a wall of text into sentences | Resolve an ambiguity you left open |
| Cut filler, false starts, "so yeah anyway" | Insert a technical choice or an approach |
| Put related thoughts next to each other | Reorder to imply a priority you did not state |
| Trim a rambling aside to its point | Make it sound more decided than you were |

**Hedges are content, not noise.** "I think", "not sure but", "maybe we should just" — these
survive the polish untouched. They are the record of what was uncertain on day one, and
polishing them into confident prose is the failure mode this rule exists to prevent. A brief
that reads as more certain than you felt is worse than an unpolished one.

**Nothing goes in that you have not seen.** The agent shows you the polished version and waits
for a yes. You can edit it, or say "no, keep mine as it was" — a raw brief is a perfectly good
brief. Only after you agree does it go into the spec and freeze.

**The polish happens before the interview, not after.** Tempting to tidy it at the end when
everyone understands the problem better — but that is exactly the contamination the freeze
exists to prevent. By then you would be writing what you wish you had said.

## The interview

After the brief, `/spec` asks questions in **at most three rounds**, batching related
questions together rather than asking one at a time. It stops early once it can write every section without
guessing. You can end it at any point by saying "enough, write it."

The rules the agent follows:

1. **Never invent an answer to a question it did not ask.** Anything unresolved goes to
   `## Open questions`, named as unresolved.
2. **Ask about the expensive-to-change things first** — the contract, the data model, the
   rollout — not naming or file layout.
3. **Say when a spec is not warranted.** If the interview reveals a couple of hours' work
   with no real forks, the agent says so and suggests skipping the spec rather than
   producing ceremony. The answer to "too small for a spec" is not "spec it quickly."
4. **Record what you decided as yours.** Where the human made a call during the interview,
   the spec reflects that call, not the agent's preference.
5. **Ask what the brief left out, not what it already said.** Re-asking something the brief
   answered is the clearest sign the agent did not read it.
6. **For every acceptance criterion, establish how it gets checked** — which command, which
   test, what has to be stood up first. A criterion nobody can check is not a criterion.
   Where there is no way to check something, it goes to `## Open questions` or
   `## Out of scope`, not into the acceptance list as an aspiration.

---

## Why it stops

`/spec` writes the file and stops. It does not offer to start implementing, and that is a
design decision, not an oversight.

An offer to continue is not a neutral middle ground — asked at the moment of maximum
momentum by an agent that just spent ten minutes helping you, the answer is always yes. So
the real choice is stop-by-default or continue-by-default, and stopping wins on two counts:

**The interview is bad context for implementation.** During it the agent proposed approaches
you rejected. They remain in the window as its own prior output, and a model drifts back
toward its own earlier reasoning more readily than toward a correction made once in passing.
A fresh session that reads only the finished spec has no such pull.

**The costs are asymmetric.** Stopping unnecessarily costs seconds. Continuing on a spec you
would have caught an error in costs the implementation — and turns the review into a review
of a fait accompli, where sunk cost quietly converts "this is wrong" into "close enough."

So the stop is made cheap rather than ceremonial: the command ends by printing the exact
line to paste into a fresh session. You can always override by saying "and start now." The
point is that the default requires an action to escape.

---

## Reading specs back

```bash
grep -l "^status: approved" docs/specs/*.md        # agreed but not built
grep -l "^status: superseded" docs/specs/*.md      # approaches we replaced
ls docs/sessions/ | grep payment-retry-backoff     # every session on one spec, in order
```

Specs in the order they were created — `created`, `updated`, `status`, `slug`:

```bash
for f in docs/specs/*.md; do
  b=$(basename "$f"); [ "$b" = "README.md" ] && continue; case "$b" in _*) continue ;; esac
  awk -F':[ ]*' '/^slug:/{s=$2} /^status:/{st=$2} /^created:/{c=$2} /^updated:/{u=$2}
                 /^---$/{if(++n==2) exit} END{printf "%s  %s  %-11s %s\n",c,u,st,s}' "$f"
done | sort
```

```
2026-08-28  2026-09-02  draft       payment-retry-backoff
2026-09-02  2026-09-02  approved    flyway-baseline-repair
```

Pipe that into a loop to see each spec with the sessions that worked on it:

```bash
... | while read -r c u st s; do
  printf "  %s (%s)\n" "$s" "$st"
  ls docs/sessions/ | grep "^[0-9-]*-$s" | sed 's/^/      /'
done
```
