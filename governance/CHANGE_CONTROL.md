# Change Control

## Purpose

This policy defines how human contributors and AI assistants may change the
Kimbers Kreations business repository. It applies to documentation,
structured business records, automation, and governed technical components.

The default posture is conservative: inspect first, change only the approved
scope, verify deterministically, and preserve a reviewable history.

## Authority

The repository owner approves governance and repository-wide direction.
Business owners or delegated domain stewards approve business facts and
operational rules. Technical maintainers approve implementation within
already accepted architecture.

AI is an implementation assistant. It has no independent authority to make
business, architecture, legal, security, financial, or production decisions.

## What AI May Do Automatically

Within an explicit, bounded user request, AI may:

- inspect repository files and Git state without changing them;
- inventory, compare, classify, and report deterministic findings;
- create requested non-sensitive documentation and missing directory
  structure;
- make narrowly specified edits whose intended result is unambiguous;
- run non-destructive formatting, linting, type, test, and integrity checks;
- identify uncertainty, conflicts, and missing approvals;
- prepare a change plan, patch, or report for human review.

These permissions do not authorize unsolicited expansion of scope, external
communication, deployment, commit, push, or destructive operations.

## What Requires Explicit Approval

Explicit approval is required before:

- changing business rules, product facts, inventory meaning, pricing,
  policies, marketing claims, or branding;
- selecting or changing architecture, dependencies, data models, APIs, or
  hosting strategy;
- changing application behavior beyond a specifically approved task;
- creating, moving, renaming, archiving, or deleting authoritative records;
- modifying secrets, credentials, access controls, or production
  configuration;
- running data migrations or writing to external systems;
- starting a production-affecting process or deploying;
- committing, merging, rebasing, tagging, or pushing Git history;
- introducing AI automation that can act without per-run review.

Approval for one action does not imply approval for materially different or
follow-on actions.

## What Requires Human Review

Human review is mandatory for:

| Area | Required review focus |
| --- | --- |
| Governance and standards | Authority, conflicts, long-term consequences |
| Business, product, inventory, and marketing content | Accuracy and owner approval |
| Legal, privacy, security, finance, and payments | Qualified review and risk acceptance |
| Architecture and dependencies | Compatibility, portability, maintenance, and accepted decisions |
| Automation and AI workflows | Permissions, failure modes, observability, and rollback |
| Customer or production data | Necessity, minimization, authorization, and retention |
| Release or deployment | Verification evidence, rollback readiness, and accountable approval |

AI-generated content remains proposed until a responsible human approves it.

## Change Procedure

1. **Establish scope.** Identify the objective, authoritative sources,
   prohibited actions, and required approvals.
2. **Inspect current state.** Read applicable governance, status, architecture,
   and component instructions before editing.
3. **Plan proportionally.** Record affected paths, validation, risks, and
   rollback considerations.
4. **Make the smallest change.** Avoid refactoring, cleanup, or formatting
   outside scope.
5. **Verify.** Run checks appropriate to the affected component and inspect
   the final diff and Git status.
6. **Document.** Update required reports, decisions, indexes, and status
   records without duplicating authoritative content.
7. **Review.** Obtain the required human approval.
8. **Commit only when authorized.** Keep the commit focused and attributable.

## Commit Requirements

A commit should occur only when:

- the change is complete for its stated scope;
- required validation has passed or exceptions are documented;
- the diff contains no unrelated changes or sensitive data;
- documentation and decisions are consistent with the implementation;
- required human review is complete;
- the user or repository workflow authorizes the commit.

Commits should represent one coherent purpose. Generated caches, virtual
environments, local configuration, credentials, and transient reports must
not be committed unless a specific governance rule declares them
authoritative records.

AI must not commit or push merely because checks pass.

## Branch Strategy

The business repository currently has no established committed branch policy.
Changing or renaming its existing branch requires explicit approval.

When the repository owner adopts a branch strategy, the recommended baseline
is:

- one protected authoritative branch, conventionally `main`;
- short-lived branches for bounded work;
- descriptive branch names such as `docs/...`, `governance/...`,
  `phase/...`, or `fix/...`;
- review before merge for governed or externally visible changes;
- no long-lived branch used as an undocumented alternate source of truth.

This recommendation does not itself authorize a branch rename, commit, or
remote change.

## Documentation Requirements

Material changes must document:

- objective and scope;
- authoritative inputs and approvals;
- affected paths;
- decisions and assumptions;
- validation commands and results;
- known warnings or incomplete work;
- follow-up owner and status when applicable.

Architecture decisions belong in the relevant decision record or ADR system.
Business decisions belong in approved business or governance records.
Historical evidence belongs in `documents/`, `migrations/`, or `archive/` as
defined by the [Directory Standard](DIRECTORY_STANDARD.md).

## Related Documents

- [Repository Governance](REPOSITORY_GOVERNANCE.md)
- [Directory Standard](DIRECTORY_STANDARD.md)
- [AI Governance Overview](../ai/README.md)
- [Phase Roadmap](../documents/roadmaps/PHASE_ROADMAP.md)
