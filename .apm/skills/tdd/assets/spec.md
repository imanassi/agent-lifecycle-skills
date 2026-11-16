---
title: <one line>
slug: <matches the filename, lowercase-hyphenated>
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
tickets: []
tags: []
superseded_by: null
---

# <Title>

<!-- Ordinary spec: aim for <=600 body words, excluding frontmatter and the frozen Brief.
No minimum; expand for necessary detail, never drop requirements or evidence to fit.
Keep all headings, use "None." where applicable, and remove these prompts before saving. -->

## Brief

> <The human's own framing, captured before the interview. Allowed to be half-formed.
> Tidied for readability only — nothing added, no ambiguity resolved, hedges left intact —
> and agreed with them before it lands. Frozen once the interview starts: not edited again,
> not corrected, not revised when the spec is.
> Add *(elicited in conversation)* if it was drawn out rather than written in one go.>

## Problem

<1–2 sentences: what is wrong and what it costs, with evidence and ticket source links
where available. Do not repeat the Brief or describe the solution.>

## Constraints

- <what is fixed> — <why it binds>.

## Approach

<One short paragraph: components and responsibilities, with a current → proposed example.>

<For each actual significant fork: "Chose X over Y because reason." No quota.>

## Contracts that change

- <API / wire format / event schema> — <before → after>.
- <database schema>
- <new or changed config key> — <default>.
- <new dependency> — <why>.

<If nothing changes: "None.">

## Migration & rollout

<Deploy ordering, backward compatibility during the rolling window, flags, backfills,
rollback. One sentence if there are no rollout concerns.>

## Acceptance criteria

- **AC-1** — <observable behavior; linked ticket requirement where available>.

## How to verify

Follow `<resolved TDD procedure path>` for proportionate verification. Get explicit human
approval of scenarios and checks before implementation unless explicitly waived; return
changed expectations for review.

<Resolve the installed tdd skill or spec's bundled fallback. Do not copy its procedure here.
One row per distinct check, narrowest first; cover every acceptance ID without restating it.>

| AC IDs | Check / scenario | Expected evidence |
| --- | --- | --- |
| AC-1 | <command or inspection, including failure cases where relevant> | <observable result> |

<Only as needed: missing fixtures/stubs/data; future execution path for persistent tests;
artifact, reviewer (agent or human), and timing for inspections. Reference standard project
commands in AGENTS.md rather than copying them. Uncheckable criteria remain open or out of scope.>

## Out of scope

- <not doing> — <why>.

## Open questions

- <question> — <what would resolve it>. <blocks starting | does not block>.

## Jira summary

<Ready-to-paste business summary: current problem and affected people; proposed change and
expected outcome; observable success; material scope limits, dependencies, or open decisions.
Normally three short sentences, <=80 words; expand only for material scope or uncertainty.
Use plain language and describe planned work as proposed.
Preserve uncertainty; do not invent benefits or commitments. Omit code paths and test commands.>
