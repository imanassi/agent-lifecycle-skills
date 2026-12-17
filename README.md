# agent-lifecycle-skills

Reusable coding-agent skills, distributed as a lifecycle
[Agent Package Manager (APM)](https://microsoft.github.io/apm/) package.
Install the whole collection or select individual skills.

## Quick start

Run these commands from the **consuming project**, not this repository, using
APM 0.35.0. Remote installs require the package changes to be merged and pushed
to the default branch. For unpublished changes, use a
[local checkout](#use-a-local-checkout-before-publishing).

**All lifecycle skills** (`spec`, `tdd`, `review`, and `wrap`):

```bash
apm install imanassi/agent-lifecycle-skills --skill '*' --target copilot
```

**One skill** (`spec` only in a fresh project):

```bash
apm install imanassi/agent-lifecycle-skills --skill spec --target copilot
```

For the read-only **review skill** instead (or to add it to an existing selection):

```bash
apm install imanassi/agent-lifecycle-skills --skill review --target copilot
```

`--skill` selections are additive: the one-skill command does not narrow an
existing all-skills installation. `--skill '*'` restores all skills after a
selective install.

Replace `copilot` with `claude`, `codex`, or `cursor` in the commands; use a
comma-separated list for several targets (for example, `copilot,codex`).
Skills deploy directly and need no compilation step. See
[Install in a consuming project](#install-in-a-consuming-project) for full details.

## Automatic decision recording with Logiken

The [Logiken instruction](.apm/instructions/logiken.instructions.md) applies
across files when the project has the [Logiken MCP server](https://github.com/imanassi/logiken)
connected. No slash command is needed. Agents record every meaningful choice,
including ones they would otherwise make silently, with the alternatives they
considered and each one's pros and cons, before acting on it. They also record
who chose and why. You retain the choice unless you explicitly delegate it.
Approvals and review settings stay with you on the Logiken map; an agent can
only propose. Agents create a task only with its first decision and start
their own tasks.

Install the package in the consuming project. Copilot reads the installed
instruction directly. For Codex, compile it into `AGENTS.md` after installation
or updates. For example, to try both hosts from a local checkout, run

```bash
apm install /absolute/path/to/agent-lifecycle-skills --target codex,copilot
apm compile --target codex,copilot
```

Open a fresh session with Logiken connected. Try “Compare two ways to cache
these results. You may choose the approach for this cache.” Check the map for
the alternatives and the selection or pending proposal.

## Lifecycle skills

| Skill | Purpose | Trigger |
| --- | --- | --- |
| [`spec`](.apm/skills/spec/SKILL.md) | Shape an idea into an agreed, verifiable specification, then hand it to a fresh implementation session. | Explicit request for a spec, `/spec`, or `$spec`. |
| [`tdd`](.apm/skills/tdd/SKILL.md) | Implement a task or spec using proportionate verification and human review of expectations. | Explicit TDD request, `/tdd`, `$tdd`, or implementation of a spec requiring it. |
| [`review`](.apm/skills/review/SKILL.md) | Review scoped changes for evidence-backed defects without editing or publishing findings. | Explicit code/PR/diff review request, `/review`, or `$review`. |
| [`wrap`](.apm/skills/wrap/SKILL.md) | Preserve a session's intent, decisions, changes, and verification as a handover. | Explicit request to wrap up, `/wrap`, or `$wrap`. |

A spec is not a prerequisite for a small, clear task. Use the skills that fit the
work; `spec`, `review`, and `wrap` do not run automatically. `review` is read-only
by default, not an implementation gate or authorization to fix or post findings.

Generated documents are compact by default: ordinary specs target at most **600 body
words** (excluding frontmatter and the frozen Brief), and wraps **300** (excluding
frontmatter). These are targets, not hard caps or minimums. Keep all required sections,
contracts, acceptance criteria, verification evidence, and risks; cut repetition and
workflow boilerplate instead. The interview and human verification checkpoint are unchanged.
Project-owned format overrides still win; updating the package does not rewrite them
or existing documents.

## Repository structure

The lifecycle collection follows APM's [producer layout](https://microsoft.github.io/apm/producer/):
one root manifest and canonical primitives under `.apm/`. A marketplace,
per-skill manifests, and a custom build step are not needed.

```text
apm.yml
apm.lock.yaml
.apm/instructions/logiken.instructions.md
.apm/skills/
  spec/
    SKILL.md
    LICENSE
    references/
      spec-format.md
      tdd.md
    assets/
      spec.md
  tdd/
    SKILL.md
    LICENSE
    references/
      spec-format.md
    assets/
      spec.md
  review/
    SKILL.md
    LICENSE
  wrap/
    SKILL.md
    LICENSE
    references/
      spec-format.md
      session-format.md
    assets/
      spec.md
      session.md
docs/
  project-guidance.md
LICENSE
README.md
```

`references/` holds on-demand guidance; `assets/` holds output templates.
Each skill is self-contained, including any references reached through its
format guide. Shared spec defaults are bundled with `spec`, `tdd`, and `wrap`
so individual installs have no cross-skill file dependencies. `spec` also carries
a TDD fallback for its implementation handoff when `tdd` is not installed.
`review` needs only its SKILL.md and license; it follows the consuming project's
applicable instructions without requiring external architecture packages.

## Install in a consuming project

Install APM using its [installation guide](https://microsoft.github.io/apm/getting-started/installation/)
(`brew install apm` on macOS). The commands below use APM 0.35.0.
Run them from the project that will use the skills, not from this repository.

Once this package is merged and pushed to the repository's default branch:

```bash
# Install the collection for GitHub Copilot.
apm install imanassi/agent-lifecycle-skills --target copilot

# Or install only spec in a fresh project.
apm install imanassi/agent-lifecycle-skills --skill spec --target copilot

# Or install the independently usable review skill.
apm install imanassi/agent-lifecycle-skills --skill review --target copilot

# Select several skills and harnesses.
apm install imanassi/agent-lifecycle-skills \
  --skill spec --skill wrap --target copilot,claude,codex,cursor
```

`--skill` is additive: selecting another skill later keeps the previous selection.
Use `--skill '*'` to restore the whole collection. To remove a selected skill,
edit the dependency's `skills:` list in the consuming manifest and reinstall.

APM deploys to each selected harness's supported location. With APM 0.35.0,
Copilot, Codex, and Cursor use `.agents/skills/`; Claude uses `.claude/skills/`.
Let APM manage these copies instead of manually synchronizing them.

Commit the consuming project's `apm.yml` and `apm.lock.yaml`. APM persists the
selected `targets:` in that manifest. Teammates reproduce the installation with
`apm install --frozen`, or explicitly select their harness with `--target`.
Refresh the dependency deliberately with:

```bash
apm update imanassi/agent-lifecycle-skills --target copilot
```

For a release pin, append `#<tag-or-commit>` to the package coordinate. Use only
a tag or commit that has actually been published; `version:` alone does not
create a Git tag.

### Use a local checkout before publishing

From a separate consuming project, replace the path with this checkout:

```bash
apm install /absolute/path/to/agent-lifecycle-skills --target copilot
apm install /absolute/path/to/agent-lifecycle-skills --skill spec --target claude
```

Local paths are for development, not portable team dependencies. Switch to
`imanassi/agent-lifecycle-skills` when the package has been published.

If APM 0.35.0 fails while copying a Git fsmonitor socket from `.git/`, use a
disposable clean checkout or a package staging copy without Git metadata for
the local preview. Do not remove the working checkout's Git metadata or socket.

## Project conventions

Skills prefer the consuming project's existing `docs/specs/README.md`,
`docs/specs/_TEMPLATE.md`, `docs/sessions/README.md`, and
`docs/sessions/_TEMPLATE.md` where relevant. Otherwise they read their bundled
defaults. They write new documents into the consuming project's `docs/`, never
into the installed package, and do not overwrite customized formats.

Verification commands and tracker settings come from the consuming project's
`AGENTS.md`. Optionally adapt [project guidance](docs/project-guidance.md) into
that file. APM does not append this guidance automatically.

## Maintain and release

Edit `.apm/skills/<name>/SKILL.md` directly. Add deep context to `references/`
and templates to `assets/`, with relative links from the skill. Keep each skill
independently installable. When changing shared spec defaults, update the three
bundled copies in `spec`, `tdd`, and `wrap`; when changing the TDD procedure,
update the fallback in `spec/references/tdd.md` too.

Before publishing, run APM's native checks from this repository:

```bash
apm lock
apm compile --validate
apm pack --dry-run --target copilot
apm audit --file .apm/skills/spec/SKILL.md
apm audit --file .apm/skills/tdd/SKILL.md
apm audit --file .apm/skills/review/SKILL.md
apm audit --file .apm/skills/wrap/SKILL.md
```

Verify that a disposable install for Codex and Copilot delivers the Logiken
instruction in `.github/instructions/` and that compilation includes it in
`AGENTS.md`.

Also install the checkout into a disposable project, both as a whole collection
and with each `--skill` selection. Check that only the selected skills deploy
and that all their relative resources resolve. The full collection must deploy
`spec`, `tdd`, `review`, and `wrap`. Run `apm audit` in that project.
No generated agent-specific copies belong in this repository.

Bump `version:` in `apm.yml` for a release and publish a matching Git tag after
merging. Git-hosted installation needs only the authored package. For offline
distribution, APM can also produce an archive:

```bash
apm pack --archive --target copilot -o dist
```

The explicit pack target works around APM 0.35.0 writing an unsupported `minimal`
target into the bundle lockfile by default. Although this pack flag is deprecated,
it is needed with that version. The bundle still installs for Copilot, Claude,
Codex, and Cursor; consumers choose their own targets at install time.

Keep the generated producer `apm.lock.yaml` committed even though this package
currently has no dependencies. APM 0.35.0 uses its presence to embed an integrity
lockfile with file hashes in the archive; without it, bundle installation skips
integrity verification. Refresh it with `apm lock` when dependencies change.

## Migrating from `sync.sh`

This repository now uses APM's native producer layout instead of `sync.sh`,
`.agents/skills/` and `.claude/skills/` source copies, `migrate-wraps.py`, and
custom generation scripts.

For projects previously using `sync.sh`, back up any customized skill files before
removing the old `.agents/skills/{spec,tdd,wrap}` and `.claude/skills/{spec,tdd,wrap}`
deployments and `.agents/.agent-lifecycle-skills.manifest`, then install with APM.
Keep project-owned `AGENTS.md`, specs, wraps, and any intentionally customized
format overrides. Remove unedited `sync.sh` copies of
`docs/{specs,sessions}/{README,_TEMPLATE}.md` if you want the bundled APM defaults
(including compact word targets) to apply, since project files take precedence.
Optionally refresh `AGENTS.md` from [project guidance](docs/project-guidance.md)
for `/review` and compact-writing conventions. Do not run both installers against
the same destinations.

## License

MIT
