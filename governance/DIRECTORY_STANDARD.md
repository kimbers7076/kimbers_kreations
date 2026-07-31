# Directory Standard

## Purpose

This standard defines the responsibility and allowed scope of every
top-level directory in the Kimbers Kreations repository. It prevents
business records, operational knowledge, automation, and application code
from becoming indistinguishable.

Owners listed below are roles. Named people or delegated stewards must be
recorded separately when approved.

## Top-Level Directory Register

| Directory | Purpose | Owner | Contents | Allowed files | Relationships | Future expansion |
| --- | --- | --- | --- | --- | --- | --- |
| `.git/` | Version-control metadata for the business repository. | Git, under repository-owner control | Objects, refs, logs, and local Git configuration. | Git-managed files only; no manual business records. | Records repository history. The website component has its own bounded Git repository. | Hosting and branch protections may be documented after approval. |
| `ai/` | Govern AI use within the business repository. | AI governance owner | AI overview, approved prompts, policies, and workflows. | Markdown, structured prompt text, schemas, and non-secret workflow configuration. | Must follow `governance/` and may support every governed domain. | Evaluations, model-use registers, and approved automation controls. |
| `archive/` | Retain superseded or inactive records without presenting them as current. | Records steward | Dated, clearly labeled historical material. | Non-secret records with provenance and supersession context. | Receives material retired from governed directories. | Retention schedules and archive indexes. |
| `automation/` | Define approved repeatable business-repository automation. | Automation steward | Workflow definitions, runbooks, schedules, and automation configuration. | Scripts, Markdown, YAML, JSON, and tests appropriate to an approved workflow. | Implements controls from `governance/` and `ai/workflows/`; may invoke tools in `scripts/`. | CI orchestration, validation pipelines, and scheduled operational checks. |
| `business/` | Hold approved business-level definitions and operating rules. | Business owner | Business identity, policies, service definitions, and operating constraints. | Primarily Markdown and approved structured data. | Governs domain content in `products/`, `inventory/`, and `marketing/`. | Approved operating manuals and policy registers. |
| `documents/` | Store cross-cutting reports, roadmaps, standards, and audit evidence. | Repository steward | Roadmaps, standards, reports, and migration/audit records. | Markdown, text reports, and justified non-secret supporting artifacts. | Summarizes or governs work across all directories without replacing domain sources. | Report indexes, templates, and lifecycle metadata. |
| `governance/` | Define authority, control changes, and preserve decisions. | Repository owner | Governance rules, decision logs, change records, handoffs, and indexes. | Markdown and approved governance templates. | Has repository-wide authority subject to explicit owner decisions. | Review registers, approval templates, and stewardship assignments. |
| `inventory/` | Define and document governed inventory information and processes. | Inventory steward | Inventory schemas, procedures, sanitized templates, and approved records suitable for Git. | Markdown and approved structured data that contains no customer, payment, or secret information. | Uses product definitions from `products/`; operational system-of-record decisions require approval. | Reconciliation standards, import/export schemas, and controlled integrations. |
| `kimbers_kreations_website/` | Provide the official website and future online storefront component. | Website maintainers | Django/Wagtail source, tests, component documentation, and component Git history. | Files allowed by the website repository's own governance and `.gitignore`. | Implements approved business content and repository governance; it does not define the entire business. | Website capabilities only through approved phases and component architecture decisions. |
| `knowledge/` | Preserve curated explanatory knowledge by domain. | Knowledge stewards | Architecture, business, AI, product, marketing, operations, and other domain knowledge. | Markdown and carefully sourced non-secret reference material. | Supports governed decisions but does not override `governance/` or approved `business/` records. | Domain indexes, provenance metadata, and review schedules. |
| `marketing/` | Hold approved marketing plans, messaging, and campaign records. | Marketing steward | Channel plans, approved copy, asset registers, and performance definitions. | Markdown, approved structured data, and links to governed assets. | Must use approved facts from `business/` and `products/`. | Campaign calendars, brand standards, and channel-specific playbooks. |
| `migrations/` | Stage and document controlled information migration work. | Migration steward | Raw inputs, extracted material, verified outputs, and migration records. | Non-secret source files, manifests, checksums, and audit documentation. | Feeds governed destinations only after validation and approval. It is distinct from application database migrations. | Repeatable import tools, validation schemas, and retention rules. |
| `products/` | Hold approved product-domain definitions independent of a specific application. | Product steward | Product taxonomy, attribute definitions, templates, and approved product records suitable for Git. | Markdown and approved structured data; no invented facts, prices, or availability. | Supplies definitions to `inventory/`, `marketing/`, and the website. | Catalog governance, identifiers, lifecycle states, and data-exchange schemas. |
| `references/` | Preserve source material used to support decisions and documentation. | Records or research steward | Research, screenshots, images, and source notes with provenance. | Lawfully retained, non-secret artifacts with attribution and usage context. | Supports `knowledge/`, `documents/`, and governed decisions. | Citation indexes, licensing metadata, and review dates. |
| `scripts/` | Store focused repository utility scripts. | Technical steward | Small maintenance, validation, and reporting utilities. | Reviewable scripts with usage documentation and safe defaults. | May support `automation/`; must not bypass `governance/` or component controls. | Script tests, shared libraries, and command documentation. |

## Cross-Cutting File Rules

Allowed content must be:

- attributable to an approved source or clearly marked as a proposal;
- placed in the narrowest authoritative directory;
- reviewable without hidden external context;
- free of secrets, credentials, payment data, and unnecessary personal data;
- named consistently and linked instead of duplicated where practical.

Generated caches, virtual environments, coverage databases, local container
data, editor settings, and machine-specific files are not authoritative
repository content.

## Directory Relationships

```text
governance
├── controls business, knowledge, AI, automation, and components
business
├── informs products
├── informs inventory
└── informs marketing
knowledge and references
└── support decisions and documentation
ai and automation
└── implement approved, reviewable assistance
kimbers_kreations_website
└── implements one governed business component
documents and archive
└── preserve plans, audits, standards, and history
```

## Adding or Repurposing Directories

A new top-level directory or a material change in directory purpose requires:

1. a documented need;
2. an accountable owner or steward;
3. defined allowed and prohibited content;
4. relationship analysis with existing authoritative directories;
5. repository-owner approval;
6. an update to this standard and related indexes.

See [Repository Governance](REPOSITORY_GOVERNANCE.md) and
[Change Control](CHANGE_CONTROL.md).
