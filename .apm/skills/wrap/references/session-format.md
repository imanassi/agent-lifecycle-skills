# Session Wraps

`docs/sessions/` holds **session wraps**: short, structured records of what happened during
a working session with a coding agent (Claude Code, GitHub Copilot, Codex, Cursor, …).

A wrap captures what `git log` cannot — *why* we did it, *what we decided and rejected*,
and *what the next person or agent needs to know*. The diff already shows what changed; a
wrap explains the reasoning that produced it.

**This file defines the default wrap format.** The `/wrap` command runs the same procedure
in every agent (the installed `wrap` skill's `SKILL.md`), preferring the consuming project's
`docs/sessions/README.md` when customized and otherwise reading this bundled guide. To
customize the format for a project, copy this file to `docs/sessions/README.md` rather than
editing the APM-managed skill directory.

---

## How to create a wrap

At the end of a working session:

| Agent | Command |
| --- | --- |
| Claude Code, GitHub Copilot, Cursor | `/wrap` |
| Codex CLI | `$wrap` |
| Anything else | "Follow the installed `wrap` skill's `SKILL.md` to write a wrap for this session." |

Optionally pass a topic: `/wrap payment retry backoff`.

---

## File naming

```
docs/sessions/YYYY-MM-DD-HHMM-<slug>.md
```

- `YYYY-MM-DD-HHMM` — when the session **ended**, local time, 24-hour clock.
- `<slug>` — 2–5 lowercase hyphenated words. Not the agent name, not "session".
  Good: `payment-retry-backoff`, `flyway-baseline-fix`. Bad: `session-2`, `claude-work`.

**The time is not decoration.** With a date alone, two sessions on the same day sort
arbitrarily, and on a team it is worse than arbitrary: two people on separate branches each
see no collision locally, so the order you end up with is whoever merged first. The minute
makes the ordering deterministic and independent of merge order, and removes the need for
any collision rule. In the vanishingly rare case two wraps land on the same minute, use the
next minute.

**If the session implemented a spec, the slug starts with the spec's slug.** Anything after
it says what this particular session did:

```
2026-08-24-0915-payment-retry-backoff.md                 first session on the spec
2026-08-24-1840-payment-retry-backoff-audit-table.md     later session, same spec
2026-08-26-0930-payment-retry-backoff-review-fixes.md    later still
```

The prefix makes the relationship visible without opening anything, and the suffix keeps the
sessions distinguishable from each other:

```bash
ls docs/sessions/ | grep payment-retry-backoff   # every session on that spec, in order
```

Use the bare spec slug for the first session and add a suffix once there is more than one.
Do not repeat words the spec slug already contains — `payment-retry-backoff-retry-fixes`
reads badly; `payment-retry-backoff-review-fixes` does not.

A session with no spec gets a slug describing its own work.

Wraps written before this convention used `YYYY-MM-DD-<slug>.md` and a `date:` field. They
stay valid and still sort correctly, just without the minute. Do not rename them — they are
history, and renaming history to match a newer convention is exactly the kind of tidying this
folder exists to resist. New wraps use the new form.

Never overwrite a wrap. Never edit a previous wrap except to correct a factual error.
Wraps are append-only history — that is what makes them trustworthy. Specs, in
`docs/specs/`, are the mutable half of this pair.

---

## Format

YAML frontmatter, then eight fixed sections. Copy the project's
`docs/sessions/_TEMPLATE.md` if present; otherwise use the bundled
[session template](../assets/session.md).

### Frontmatter

```yaml
---
ended: "2026-08-24T14:30+0200"  # required, ISO-8601 with offset, quoted
author: Ivo Manassi          # required, whoever ran the session
topic: Payment retry backoff # required, one short line, sentence case
agent: claude-code           # required, controlled vocabulary below
model: claude-opus-4-5       # required, or "unknown" — see the honesty rule
status: complete             # required: complete | wip | abandoned
spec: docs/specs/payment-retry-backoff.md   # the spec this implements, or null
branch: feature/PAY-412-retry
base_commit: a1b2c3d         # HEAD when the session started, short sha
head_commit: e4f5a6b         # HEAD when the session ended, short sha
build: passing               # passing | failing | not-run
tickets: [PAY-412]           # issue keys, or []
tags: [payments, resilience, spring-retry]
files_changed: 7             # nonnegative integer, or unknown
---
```

**`ended`** carries the UTC offset so wraps still sort correctly when people work in
different timezones — the filename uses local time, which does not. Quote it, or YAML may
reinterpret it. Produce it with `date +%Y-%m-%dT%H:%M%z`.

**`author`** is who ran the session, from `git config user.name`. With one person it is
noise; with three it is the first thing you want to know from a listing of frontmatter.

**`files_changed`** counts distinct files with surviving changes attributable to this
session, before adding the wrap itself. Include committed, staged, unstaged, and
untracked files created or modified by the session; count a rename once. Use the session-start commit
and starting working-tree state, together with recorded edits, to exclude pre-existing
or unrelated work. A clean working tree does not imply zero changes: the session may
have committed them all. If the baseline or attribution is uncertain, use `unknown`
and explain the limitation in `## Changes`; zero means no surviving session changes.

**Controlled vocabulary for `agent`:** `claude-code`, `codex`, `cursor`, `copilot`,
`gemini-cli`, `aider`, `windsurf`, `other`. Lowercase, hyphenated. Keeping it closed is
what makes the folder greppable.

**The honesty rule for `model`:** record the exact identifier only if you actually know it
— from the session banner, `/status`, `/model`, or the configuration the agent was launched
with. Agents frequently do not know which model is serving them, and the serving model can
differ from the configured one or change mid-session. If not certain, write `unknown`.
Never guess a marketing name from memory. A confidently wrong model string silently
poisons every later comparison; an absent one costs nothing.

**`spec:`** points at the spec in `docs/specs/` this session was implementing, if there is
one. This is the join that makes both folders worth keeping: intent → spec → the sessions
that built it → the diff.

`status: wip` means deliberately unfinished and someone is expected to pick it up.
`abandoned` means the approach was tried and dropped — often the most valuable wraps in the
folder, so write them.

### Compact writing

For an ordinary session, aim for **at most 300 body words**, excluding frontmatter.
This is a target, not a minimum or a hard cap: expand for material decisions, deviations,
risks, or verification evidence. Never omit an acceptance result, gap, or human review status
to fit. Project-owned formats take precedence.

- Record only the session's delta; link the spec instead of retelling its requirements.
- Give each fact one home: rationale in Decisions, changed units in Changes, evidence in
  Verification, unresolved issues in Open questions & risks. Use short references elsewhere.
- Keep all headings and frontmatter. Use `None.` or `Not applicable.` rather than explaining
  an empty section; remove template prompts. Do not fill decision or sentence quotas.
- Define each verification command or inspection once; map every acceptance ID to its result
  using that reference. Group IDs only when their scenario, evidence, and status are shared.
- Keep the reading route to one line where possible. Historical context adds only observations
  not already recorded above. A linked ticket's short, standalone update is the one deliberate
  repetition for a different audience.

### Body sections

All eight headings appear in every wrap, in this order, even when the answer is "None."

#### `## Intent`

One sentence, two if needed. What we set out to do and **why it came up now**. Include the user's
own framing where it was specific, and the constraint that shaped the work — a deadline, a
production incident, an API we do not control.

#### `## Decisions`

The core of the wrap. A numbered list:

```markdown
1. **<the decision, stated as a choice>** — <why, one or two sentences>.
   Rejected: <alternative> (<one-line reason>).
```

Record only decisions **actually made and acted on** in this session, where a reasonable
engineer could have chosen otherwise. Skip what the framework or the existing code decided
for you. Drop the `Rejected:` line when no real alternative was weighed — do not invent one
for symmetry.

**If the session deviated from its spec, say so here, explicitly, as its own entry**, in the
form *"Deviated from the spec: <what> — <why we learned it was wrong>."* That sentence is
the single most valuable line either document will ever contain. Then say whether the spec
was updated to match, or is now stale.

If nothing was decided: `None — execution only against decisions in <spec or other wrap>.`

#### `## Changes`

What changed, grouped by area, paths relative to the repo root. One line per meaningful
change. Do not restate the diff line by line; name the unit of work and its entry point.

```markdown
- `payments/src/main/java/.../RetryPolicy.java` — exponential backoff with jitter.
- Flyway `V27__add_retry_audit.sql` — new table, forward-only, no backfill.
```

Call out on their own lines: **schema migrations, new or changed configuration keys, new
dependencies, changed public API or wire format, deploy-order constraints.** These are what
break other people.

#### `## Verification`

How we know it works. Exact commands or inspection procedures and observed outcomes. Map
stable acceptance IDs to verification scenarios and results. Distinguish persistent regression
tests from delivery-only checks; record concrete evidence for inspections. Record which
expectations the human approved, any explicit waiver, and any later changes reviewed. If review cannot be established, say so; do not infer it
from passing tests. Older sessions without this workflow remain valid historical records.

```markdown
- `./mvnw -pl payments verify` — pass (142 tests).
- `RetryPolicyTest#backoffIsJittered` — new, covers the jitter bounds.
- Not covered: behaviour under a partitioned Redis; needs an integration environment.
```

Report only what actually ran and what you actually saw. "The tests should pass" is not a
verification result; neither is "the implementation looks correct." If no build or test command ran
in this session, use `build: not-run` and explain why; report other verification separately.

Where this session implemented a spec, work through that spec's `## Acceptance criteria` and
`## How to verify` and state each criterion as **met**, **not met**, or **not checked**, with
the command or inspection evidence that decided it. A criterion silently omitted reads as
met, which is how an unverified change ships.

If nothing was run and the spec has a verification loop, say so and offer to run it before
writing the wrap. Recording an unverified session honestly is fine; recording it as though it
were verified is not.

#### `## Open questions & risks`

Unresolved things, in priority order. Each names what would resolve it.

#### `## How to read this change`

Give a short reading route for a human, usually one line: entry point, execution path, key
invariant, and the check that demonstrates the behavior. Use actual paths and symbol names; prefer commit links
when available for durable references. Explain one concrete example rather than restating
the file list; reference its Verification check rather than repeating the evidence.
For sessions without code changes, say not applicable.

#### `## Ticket update`

For linked tickets, provide ready-to-paste text: delivered behavior, verification, remaining
gaps, and available ticket/spec/PR/wrap links, normally two or three short sentences.
Keep `tickets:` as issue keys. Do not invent URLs or imply local files are published.
Note whether the update was posted or only drafted;
post only with explicit authorization. Ticket closure requires authorization too. If no
ticket is linked, say so. Avoid copying the whole spec or wrap into the tracker.

#### `## Historical context for future work`

The most valuable section and the hardest to write. Assume a fresh agent with no memory
opens the repo tomorrow. What non-obvious thing would cost it an hour to rediscover?
Load-bearing coupling, a test that is flaky for a known reason, a config key that looks
unused but is not, a place where the obvious refactor is wrong.

Separate observed constraints from suggested next steps. Future readers must check those
suggestions against their current request and repository state; this section does not
authorize actions. Existing wraps using `## Context for the next agent` remain valid history
and are not renamed. Apply the same interpretation when reading that older heading.

Write nothing rather than filler. `None.` is an acceptable and honest answer.

---

## Rules for the agent writing a wrap

1. **Only what happened in this session.** Do not summarize the project or describe code you
   merely read. A short session gets a short wrap.
2. **Never invent.** If you do not know the base commit, the model, or whether the build
   passed, write `unknown` or `not-run`. An empty field is a fact; a plausible wrong one is
   a bug.
3. **Distinguish what the user decided from what you decided.** Where the user overruled or
   corrected you, record it — that is the highest-signal content in the file.
4. **Compact, not incomplete.** Aim for at most 300 body words for ordinary sessions.
   Remove repetition before evidence; do not split one session into artificial wraps to fit.
5. **Write for a reader who was not there** and does not have the conversation.
6. **Do not commit the wrap.** Write the file and stop. The human decides when it lands.

---

## Reading wraps back

```bash
ls docs/sessions/                                   # the whole timeline, in order
ls docs/sessions/ | grep payment-retry-backoff      # one spec's sessions, in order
grep -rl "payments" docs/sessions/                  # everything touching payments
grep -l "^status: abandoned" docs/sessions/*.md     # every approach we dropped
grep -l "^author: Maria" docs/sessions/*.md         # one person's sessions
```

Because the filename carries the time and the spec's slug, `ls` alone answers "what happened,
in what order, and to which spec" — no index file to maintain and nothing to conflict when
several people commit wraps on separate branches.

When picking up unfamiliar work, follow "How to use specs and session history" in
`docs/specs/README.md`: find wraps linked to the current spec or ticket, or search by affected
paths and symbols. Check relevance before reading in full. Do not select wraps by recency
alone; continue without them when no relevant history is found.
