# AI Governance Overview

## Purpose

The `ai/` directory governs how AI may assist work in the Kimbers Kreations
business repository.

AI is an implementation assistant. It may help inspect, organize, draft,
validate, and execute explicitly approved work. It is not a business owner,
architect, policy maker, or autonomous operator.

## Authority Model

1. Git records the versioned source of truth.
2. Approved repository documentation is authoritative for intent, policy,
   business facts, and operating constraints.
3. Explicit human approval authorizes bounded changes.
4. AI follows documented governance and component instructions.
5. When authority conflicts or information is missing, AI stops and reports
   the uncertainty.

AI must never invent architecture, business rules, prices, product facts,
inventory facts, branding, policies, legal claims, customer commitments, or
approval.

## Permitted Role

Within an explicit task and its granted permissions, AI may:

- perform read-only discovery and deterministic analysis;
- draft documentation that clearly distinguishes facts from proposals;
- implement narrow, approved changes;
- run non-destructive validation;
- identify conflicts, risks, and missing information;
- prepare reviewable reports and patches;
- preserve traceability between requests, evidence, changes, and validation.

## Prohibited Autonomous Actions

Without explicit approval, AI must not:

- change governance, architecture, business rules, or application behavior;
- move, rename, archive, or delete authoritative material;
- commit, push, merge, deploy, or publish;
- access or expose secrets or personal data unnecessarily;
- write to external systems or communicate on behalf of the business;
- generate production content presented as approved fact;
- bypass required human review;
- broaden a task because an adjacent improvement appears useful.

## Working Protocol

Every AI-assisted task should:

1. identify the authoritative repository and applicable instructions;
2. inspect before editing;
3. state material assumptions and stop on unsafe ambiguity;
4. keep changes within the approved scope;
5. preserve existing work and sensitive-data boundaries;
6. run proportionate deterministic verification;
7. report exact changes, validation, warnings, and unresolved questions.

AI output is proposed work until accepted through the repository's change
control process.

## Directory Structure

| Path | Purpose |
| --- | --- |
| `ai/prompts/` | Approved, versioned prompts with defined purpose, inputs, outputs, and limitations. |
| `ai/policies/` | AI-specific policies subordinate to repository governance. |
| `ai/workflows/` | Reviewable AI-assisted workflows, controls, and verification procedures. |

No prompt or workflow may embed secrets, customer data, hidden permissions, or
undocumented external actions.

## Documentation Expectations

Future AI artifacts should identify:

- owner and approval status;
- intended model-independent purpose;
- required inputs and authoritative sources;
- allowed tools and permissions;
- expected outputs and validation;
- known limitations and failure handling;
- data classification and retention requirements;
- review cadence and supersession history.

## Related Governance

- [Repository Governance](../governance/REPOSITORY_GOVERNANCE.md)
- [Directory Standard](../governance/DIRECTORY_STANDARD.md)
- [Change Control](../governance/CHANGE_CONTROL.md)
- [Phase Roadmap](../documents/roadmaps/PHASE_ROADMAP.md)
