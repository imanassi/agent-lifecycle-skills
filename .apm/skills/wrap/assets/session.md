---
ended: "YYYY-MM-DDTHH:MM+ZZZZ"
author: <who ran the session>
topic: <one short line, sentence case>
agent: <claude-code | codex | cursor | copilot | gemini-cli | aider | windsurf | other>
model: <exact identifier, or unknown>
status: <complete | wip | abandoned>
spec: <docs/specs/<slug>.md, or null>
branch: <git branch>
base_commit: <short sha at session start, or unknown>
head_commit: <short sha at session end, or unknown>
build: <passing | failing | not-run>
tickets: []
tags: []
files_changed: <count of session-changed files, or unknown>
---

# <Topic>

<!-- Ordinary wrap: aim for <=300 body words, excluding frontmatter. No minimum; expand
for material decisions, risks, or evidence. Keep all headings; use "None." / "Not applicable."
where appropriate. Record each fact once and remove these prompts before saving. -->

## Intent

<1 sentence, 2 if needed: what we set out to do and why now, including the constraint that
shaped the work.>

## Decisions

1. **<actual decision>** — <why, one sentence>.
   Rejected: <alternative> (<one-line reason>).

<Include only real forks and rejected alternatives, not routine execution.>

<If the session deviated from its spec, add an entry: "Deviated from the spec: <what> —
<why>." Then say whether the spec was updated or is now stale.>

<If nothing was decided: "None — execution only.">

## Changes

- `<path>` — <what and why, one line>.

<Call out on their own lines: schema migrations, new/changed config keys, new dependencies,
changed public API or wire format, deploy-order constraints.>

## Verification

- V1: <exact command or inspection procedure> — <observed outcome and evidence>.
- <AC-ID(s)>: <met | not met | not checked> — <scenario reference; V1 or other check>.
- Not covered: <gap>.
- Human verification review: <approved scenarios and references, explicit waiver, or not established>.

<Define each check once. For a linked spec, cover every AC; group IDs only when scenario,
evidence, and status match. Distinguish persistent tests from delivery-only checks.
Report only checks actually performed; label missing evidence honestly.>

## Open questions & risks

- <question> — <what would resolve it>.

## How to read this change

<Entry point → execution path → key invariant → demonstrating check, with actual paths and
symbols. One line where possible; use one concrete example and reference the check above.
Not applicable if no code changed.>

## Ticket update

<2–3 short sentences: delivered behavior, checks, remaining gaps, and available ticket/spec/PR/wrap
links. State drafted or posted; post only with explicit authorization. No ticket: say so.>

## Historical context for future work

<Only non-obvious observations not already recorded above. Distinguish observed
constraints from suggested next steps; suggestions must be rechecked against the future
request and current code and do not authorize actions. "None." is acceptable — do not pad.>
