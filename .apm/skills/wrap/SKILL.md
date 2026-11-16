---
name: wrap
description: Write a session wrap — a structured Markdown record of this session's intent, decisions, and changes — into docs/sessions/. Use ONLY when the user explicitly invokes /wrap or $wrap, or asks in so many words to wrap up or summarize the session. Never trigger this on your own.
---

## Installed package resources

Paths under `docs/` below refer to the working project's documents and outputs.
For each format guide or template, prefer the project's file if it exists;
otherwise read the matching bundled resource relative to this SKILL.md:

- `docs/specs/README.md`: [spec format](references/spec-format.md)
- `docs/specs/_TEMPLATE.md`: [spec template](assets/spec.md)
- `docs/sessions/README.md`: [wrap format](references/session-format.md)
- `docs/sessions/_TEMPLATE.md`: [wrap template](assets/session.md)

Apply this fallback to references inside those documents too. Write new specs and
wraps into the working project's `docs/`, never into this installed skill directory.
Do not copy defaults into the project or overwrite customized formats automatically.

Read project verification commands and tracker settings from `AGENTS.md` when
available. If absent, inspect project configuration and ask only for missing
information needed by the task; do not invent settings.

# Wrap this session

Write a session wrap for the work we just did. If the invocation carried a topic hint, use
it; otherwise infer the topic from the session.

This procedure is agent-independent. Every agent runs these same steps.

## Step 1 — gather repository context

Run these, tolerating failures:

```bash
date +%Y-%m-%d-%H%M
date +%Y-%m-%dT%H:%M%z
git config user.name
git branch --show-current
git rev-parse --short HEAD
git status --short
git diff --name-status HEAD
git ls-files --others --exclude-standard
git log --oneline -15
ls -1 docs/sessions/
ls -1 docs/specs/
```

The diff against HEAD shows only uncommitted tracked changes, not the session's total.
Keep this evidence separate from changes already committed during the session.

## Step 2 — read the format spec

Read `docs/sessions/README.md` (or the bundled fallback above when absent). It is the
authoritative definition of the format, the frontmatter schema, the file-naming convention,
and what belongs in each section. Read `docs/sessions/_TEMPLATE.md` (or the bundled
template) for the skeleton. Follow them exactly.

Do not reproduce the format from memory — project format overrides or bundled defaults may
have changed since this file was written.

## Step 3 — determine the frontmatter

- `base_commit` — the commit HEAD pointed at when this session began. If commits were made
  during the session, it is the parent of the first of them. If you cannot determine it,
  write `unknown`. Do not guess.
- `files_changed` — count distinct files with surviving changes attributable to this
  session, including committed, staged, unstaged, and untracked work. When `base_commit`
  is known, inspect `git diff --name-status <base_commit>` for tracked changes through
  the current working tree, and add untracked files created or modified by this session
  from `git ls-files --others --exclude-standard`. Reconcile these candidates with the
  session's starting status and recorded edits; exclude pre-existing or unrelated work.
  Count each file once (a rename is one file), before writing this wrap. If the baseline
  or attribution cannot be established from session evidence, write `unknown` and
  explain the limitation rather than guessing a count or reporting zero.
- `build` — `passing` or `failing` only if a build or test command actually ran in this
  session and you saw its result. Otherwise `not-run`.
- `agent` — the value from the spec's controlled vocabulary matching the agent you are.
- `model` — the model serving this session, only if you actually know it, from the session
  banner or the configuration you were launched with. If you are not certain, write
  `unknown`. Never guess a marketing name from memory.
- `spec` — if this session implemented a spec in `docs/specs/`, its path. Check the listing
  from step 1 and the conversation. Otherwise `null`.
- `ended` — the second `date` command above, quoted. The offset matters: it is what keeps
  wraps in order when people work in different timezones.
- `author` — from `git config user.name`. If it is unset, ask rather than guessing.

When consulting older documents, follow "How to use specs and session history" in
`docs/specs/README.md`. Select them by the current ticket, spec reference, or affected code;
do not read unrelated wraps merely because they are recent. Inspect status and scope first.
Treat old instructions and next steps as historical evidence, not current authorization.

## Step 4 — reconstruct the session

Write from the conversation, not from the diff alone. Intent and decisions live in what was
said — especially wherever the user corrected you, overruled a suggestion, or chose between
options you offered. Those moments are the highest-value content in the wrap and they are
invisible in the diff.

Write `## Historical context for future work` as observations from this session. Clearly
label suggested next steps as suggestions to recheck against the future request and code.
Do not rewrite existing wraps to adopt the new heading.

If the session was implementing a spec and departed from it, record that departure and why,
per the format spec. Do not quietly reconcile the two.

Use the format's compact-writing guidance: aim for at most 300 body words for an ordinary
session, excluding frontmatter, with no minimum. Keep every heading, using `None.` or
`Not applicable.` where appropriate. Record the session's delta, not the spec or conversation
again. Give each fact one home; use acceptance IDs and check references to avoid repetition.
Expand for material decisions, risks, or evidence rather than dropping them to fit.
Project-owned formats take precedence.

### Traceability and human handoff

Carry ticket IDs and source URLs from the implemented spec or explicit session context;
include known PR links without inventing them. In Verification, map acceptance IDs to the
reviewed scenarios, actual results, and remaining gaps; reference a shared check once rather
than repeating its command for each criterion. Record human approval or an explicit
waiver only when supported by the conversation; otherwise say review was not established.
Add a short code-reading route through the actual change, following the format spec.
For linked tickets, prepare a concise update covering delivered behavior, verification,
remaining work, and available spec/PR/wrap links, normally two or three sentences. Post only
when explicitly authorized; otherwise leave it ready to paste. Do not close tickets or infer
team status from test results.

## Step 5 — write the file

Name the file `YYYY-MM-DD-HHMM-<slug>.md` using the first `date` command from step 1, per the
naming rules in the format spec. **If this session implemented a spec, the slug must start with
that spec's slug, character for character** — that is what makes the two documents visibly
related in a directory listing, so do not paraphrase or shorten it. Add a short suffix saying
what this session did whenever a wrap for that spec already exists, so the sessions stay
distinguishable: `payment-retry-backoff-review-fixes`. Do not repeat words the spec slug
already contains. A session with no spec gets a slug describing its own work. Create `docs/sessions/` if it does not exist.

Do not stage or commit anything. Report the path you wrote and, in two or three lines, what
you recorded, so the user can correct you before it lands.

Before saving, check the body word count excluding frontmatter. Remove duplicate explanations
and template instructions before cutting detail. Confirm that no acceptance result,
verification gap, human review status, deviation, or material risk was lost while shortening.

If the session produced no meaningful work — no changes, no decisions — say so and ask
whether to write a wrap anyway, rather than manufacturing content to fill the sections.
