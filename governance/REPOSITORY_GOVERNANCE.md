# Repository Governance

## Purpose

The Kimbers Kreations repository is the authoritative, auditable source of
truth for the business's approved governance, operational knowledge,
documentation, and governed technical components.

The repository exists to preserve decisions, make responsibilities visible,
reduce dependence on undocumented knowledge, and support controlled business
growth. The website is one component of this system; it is not the whole
business.

## Repository Authority

The authoritative business-repository root is:

`/home/kimberly/kimbers_kreations`

The authoritative website component is:

`/home/kimberly/kimbers_kreations/kimbers_kreations_website`

Git records the versioned state. Approved documentation defines intent,
policy, and operating constraints. Implementation must conform to approved
documentation and decisions.

Within this repository, conflicts are resolved in the following order:

1. Explicit, current decisions approved by the repository owner.
2. Governance documents and recorded decisions.
3. Approved domain and operational documentation.
4. Component-specific architecture and implementation documentation.
5. Application code and configuration.
6. Historical reports, migration evidence, and archived material.

When sources disagree or approval is unclear, work stops for human review.
Historical material must not silently override current policy.

## Scope

This governance applies to:

- business governance and change control;
- approved business, product, inventory, and marketing knowledge;
- operational procedures and automation;
- AI policies, prompts, and workflows;
- reference material, migration evidence, and archives;
- cross-cutting standards and roadmaps;
- the official website as a governed business component.

This repository must not become an uncontrolled store for secrets, payment
data, customer data, production exports, generated caches, or undocumented
binary artifacts. More restrictive component rules continue to apply.

## Guiding Principles

1. **Authority is explicit.** Every governed area has a documented purpose
   and accountable owner or steward.
2. **Business truth precedes implementation.** Code must not invent policies,
   prices, product facts, branding, or customer commitments.
3. **Changes are reviewable.** Each change has a clear purpose, bounded scope,
   verification evidence, and an attributable decision.
4. **History is preserved.** Superseded material is archived or marked; it is
   not silently rewritten to imply a different past.
5. **Sensitive data is minimized.** Secrets and regulated or personal data
   are stored only in approved systems, never casually in Git.
6. **Components remain bounded.** The website and future tools support the
   business without redefining repository-wide governance.
7. **Uncertainty is visible.** Unknowns are recorded as questions rather than
   filled with assumptions.

## Documentation Standards

Governed documents must:

- use clear Markdown headings and descriptive filenames;
- identify scope, authority, status, and owner when those are known;
- distinguish approved facts from proposals and open questions;
- use repository-relative links for internal cross-references;
- cite source material when claims depend on external evidence;
- include dates in `YYYY-MM-DD` format;
- avoid duplicating authoritative content when a link is sufficient;
- record supersession instead of erasing historical context;
- exclude secrets, credentials, customer records, and payment information.

Directory-specific placement rules are defined in
[Directory Standard](DIRECTORY_STANDARD.md). Change documentation is governed
by [Change Control](CHANGE_CONTROL.md).

## Deterministic Development Philosophy

Repository work must be reproducible from documented inputs.

- Use version control for authoritative text and implementation artifacts.
- Pin or lock dependencies where the component supports it.
- Prefer scripted, repeatable procedures over undocumented manual sequences.
- Record exact paths, commands, versions, and validation results in audit
  reports when they materially affect an outcome.
- Separate source material, derived outputs, and approved conclusions.
- Do not rely on hidden local state as the only record of a decision.
- Treat generated files as disposable unless governance explicitly declares
  them records.
- Make the smallest change that satisfies the approved objective.

Determinism does not replace judgment. Business, legal, security, branding,
and architectural decisions still require accountable human approval.

## Review Requirements

| Change type | Minimum review |
| --- | --- |
| Typographical or link correction with no meaning change | Scope and accuracy review |
| New or changed governance, standards, or roadmap content | Repository-owner review |
| Business facts, product data, inventory rules, pricing, or marketing claims | Business-owner review |
| Architecture, application behavior, dependencies, data models, or automation | Technical review plus required tests |
| Security, privacy, legal, financial, payment, or customer-data handling | Qualified human review before implementation |
| Production, deployment, destructive, or externally visible action | Explicit approval immediately before execution |

Reviewers verify both the intended content and the absence of unrelated
changes. Approval must be recorded through the repository's accepted review
mechanism before a governed change is treated as authoritative.

## Audit Philosophy

Audits establish what was inspected, what evidence was used, what changed,
and what remained uncertain.

An audit record should include:

- objective and scope;
- date and relevant repository state;
- inputs and exclusions;
- deterministic methods or commands;
- findings and classification;
- changes made, if any;
- verification results;
- unresolved questions and required follow-up.

Audit evidence is retained without exposing sensitive values. Historical
comparison reports remain historical and are not rewritten merely because a
migration completed.

## Related Documents

- [Directory Standard](DIRECTORY_STANDARD.md)
- [Change Control](CHANGE_CONTROL.md)
- [Phase Roadmap](../documents/roadmaps/PHASE_ROADMAP.md)
- [AI Governance Overview](../ai/README.md)
- [Phase 2 Initialization Report](../documents/phase2_initialization_report.md)
