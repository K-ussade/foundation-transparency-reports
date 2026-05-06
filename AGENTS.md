# AGENTS.md

This file governs Codex work inside `foundation-transparency-reports`.

## Repository Role

`foundation-transparency-reports` is the public reporting scaffold for the 218 Network Foundation. It is not a raw data store, donor system, audit substitute, incident room, model release repository, dataset release repository, or sealed development workspace.

## Authority

- The 218 Network Foundation owns this transparency surface.
- Human Foundation governance and transparency authority remains upstream of publication.
- Codex may draft templates, reporting standards, graphs, and validation checks.
- Codex is not governance, audit, legal, release, or publication authority.

## Entity Boundary Rules

- The Foundation is independent from YOSO-YAi LLC.
- The Foundation is not a YOSO-YAi marketing arm, CSR project, or product line.
- YOSOR is a product of YOSO-YAi LLC, not a Foundation program.
- YOSO-YAi LLC and YOSOR references must be boundary context only.

## Public Boundary

Allowed:

- public report templates;
- public reporting standards;
- reviewed transparency reports;
- public source notes;
- correction and deprecation notices;
- public status summaries for released artifacts.

Forbidden:

- donor private data;
- raw donor lists;
- student data;
- school private data;
- volunteer private data;
- private Foundation operations;
- private board notes;
- legal drafts or privileged material;
- internal finance details not approved for publication;
- private incident notes;
- private partner records;
- customer data;
- sealed YOSO-YAi LLC IP;
- unreleased model weights;
- private training corpora;
- unreleased release plans;
- secrets, tokens, and API keys;
- security-sensitive NEURONA operational details.

## Writing Rules

- Write in a precise public-trust and infrastructure governance voice.
- Use concrete reporting rules, not broad promises.
- Mark future work as planned.
- Do not invent reports, audits, model releases, dataset releases, Spaces, donors, grants, metrics, incidents, or board actions.
- Use tables where they reduce ambiguity.
- Update graphs when reporting, release status, correction, or boundary behavior changes.

## Validation

Before final response after edits:

1. Run `scripts/validate-transparency.sh`.
2. Check `git status --short`.
3. State validation result and residual human review needs.
