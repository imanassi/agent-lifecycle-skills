---
name: review
description: Review requested code, pull requests, or diffs for actionable, evidence-backed defects without changing files. Use ONLY when the user asks for a code, PR, or diff review, or explicitly invokes /review or $review. Never trigger on unrelated requests or as an automatic implementation gate.
---

# Review changes without changing them

This skill is self-contained and language-independent. It requires no other
skills or architecture package. Report findings in the conversation by default.

## Establish the review scope

- Identify the requested files, working changes, commit range, or pull request.
  Use the user's explicit scope and available repository/PR metadata to establish
  the comparison base and head. For a PR, use its actual base/head and diff
  semantics, not an assumed default branch. For staged or unstaged work, use the
  appropriate index/working-tree comparison instead of inventing a branch base.
- State the scope and resolved base/head or local change set. If ambiguity would
  materially change what is reviewed, ask one focused question before proceeding
  with that part. Do not silently guess a base or expand into a whole-repository
  audit. If metadata or files are unavailable, identify the blocked scope.
- Inspect relevant staged, unstaged, and untracked work without modifying it.
  Distinguish those changes from the requested committed diff; do not attribute
  an unrelated local edit to a PR. Read relevant untracked sources when included
  in the scope; do not sweep ignored files, caches, or secrets into the review.
  Record the reviewed revision or snapshot; if it changes materially, state
  which version the findings cover.
- Read applicable project and directory instructions, architecture conventions,
  and approved exceptions at their actual locations for the active harness.
  Do not assume one vendor's instruction directory or require external
  architecture packages. Resolve conventions from the consuming project,
  not from an imagined ideal architecture.
- Read linked requirements, contracts, or specs relevant to the change. Check
  their status and applicability; historical notes are context, not permission
  to expand scope or override the current request.

## Substantiate findings

- Review the requested changes and enough surrounding code to establish their
  effects. Follow actual data/control flow through relevant callers, consumers,
  contracts, configuration, and tests. Do not report a suspicious line without
  checking the guards, normalization, or error handling that may make it safe.
- Prioritize correctness, regressions, consequential architecture or contract
  violations, error handling, security-relevant defects encountered in scope,
  and meaningful verification gaps. This is not a claim of a comprehensive
  security audit.
- For each candidate, establish a supported triggering scenario, the observed
  or traceable behavior, and its consequence. Separate facts from assumptions.
  Verify that the expected behavior comes from the request, an applicable
  contract, or the project, rather than a preference invented by the reviewer.
- Compare against the base to distinguish introduced issues from pre-existing
  behavior. Report pre-existing problems only when the change makes them newly
  reachable or materially worse, explaining that connection. Exclude unrelated
  findings.
- Missing tests alone are not proof of a bug. Report a verification gap only
  when it leaves a concrete consequential changed behavior unverified or
  violates an established verification requirement. Label it as a gap, name the
  scenario/check needed, and do not claim the implementation fails without
  evidence.
- Consolidate repeated symptoms of one root cause. Exclude stylistic preferences,
  unrelated cleanup, hypothetical requirements, and low-confidence speculation.
  If a missing fact prevents a conclusion, ask or list the specific limitation
  rather than presenting it as a confirmed defect.

## Keep review read-only

- Do not edit or refactor files, add tests, format code, change configuration,
  install dependencies, or modify the index or Git history merely to review.
  Do not switch branches, stash, reset, or discard user work to get a clean tree.
- Use existing tests or static analysis only when useful, permitted, and safe.
  Inspect commands for side effects first; prefer focused non-fixing checks.
  Checks that write artifacts need an appropriate disposable environment or
  project-approved output location that preserves user files. Do not run
  mutating service calls, deployments, production operations, or checks requiring
  unsafe external effects. If prerequisites are absent, report the gap rather
  than installing tools or changing the project.
- Distinguish executed checks and observed results from source inspection,
  proposed checks, and unrun tests. A passing test supports only the behavior it
  exercises; a missing environment or fixture is not a product failure.
- Do not commit, push, create issues, post PR comments/reviews, approve, or merge
  unless the user separately requests that action. Do not silently publish
  findings or create review documents. A later request to fix findings is a
  distinct implementation action; review alone is not authorization to fix.

## Report actionable results

Use this impact-based scale; severity and confidence are separate:

| Severity | Meaning |
| --- | --- |
| High | A supported scenario causes severe impact, such as loss/corruption of important data, an exposed security boundary, a service outage, or a broken core workflow. State the actual scope and prerequisites; do not inflate severity from an imagined worst case. |
| Medium | A supported scenario produces incorrect behavior or a consequential contract violation with bounded impact or a practical workaround. |
| Low | A concrete, localized functional defect with limited impact that is still worth fixing; not style or speculative cleanup. |

For verification gaps, base severity on the specific unverified behavior and
known exposure, not on treating an unproven failure as certain. Mark confidence
**high** when a reproduction or a complete traced path establishes the finding,
or **medium** when strong evidence supports it but a named verification step is
unavailable. State any remaining assumptions; omit lower-confidence candidates
from findings.

Present findings first, sorted by severity, then confidence. For each, include:

- A short problem title, severity, and confidence.
- An actual repository-relative path and the smallest useful line range in the
  reviewed version. Prefer the changed line responsible for a diff finding;
  identify a surrounding-code location as context if needed. Never fabricate
  line numbers or links.
- The triggering input/state, consequence, and supporting evidence: relevant
  control flow, caller/contract, or an observed check. Explain why this change
  introduces or worsens the issue.
- A concise fix direction, not an unsolicited patch or refactoring plan.

Then briefly state the reviewed scope/revision, checks actually run and their
results, and relevant limitations. Use the user's requested output format when
provided while preserving these facts.

If there are no actionable findings, say so plainly, scoped to what was reviewed.
Do not invent findings or claim exhaustive correctness. If blockers prevented
review, say **review incomplete**, identify the unreviewed scope and missing
evidence, and report any completed findings separately; do not present a clean
result. Stop after the review unless a separate action was explicitly requested.
