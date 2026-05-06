# 218 Network Foundation Transparency Reports

## Purpose

This repository is the public transparency-report scaffold for the 218 Network Foundation. It defines report formats, source-note rules, correction policy, release-status language, public/private boundaries, and report workflow maps.

This repository does not contain completed transparency reports yet. Reports are published here only after human Foundation governance review.

## Repository Status

| Field | Value |
| --- | --- |
| Status | Scaffolded |
| Entity owner | 218 Network Foundation |
| Authority | Foundation governance and transparency authority |
| Canonical source | GitHub public scaffold for approved public reports; private inputs and drafts must stay outside this repo |
| GitHub role | Public transparency reporting source |
| Hugging Face role | Links to released Hugging Face artifacts only when cards, safety notes, release notes, and governance review status exist |
| Public surface | Foundation accountability, publication, release, safety, and impact reporting |

## Relationship To Governance

| Repository | Relationship |
| --- | --- |
| [`foundation-governance`](https://github.com/K-ussade/foundation-governance) | Defines governance authority, publication policy, independence path, and boundary rules. |
| `foundation-transparency-reports` | Publishes reviewed public reports based on those governance and publication rules. |

## First Files

| Path | Role |
| --- | --- |
| `reports/README.md` | Report index and status rules. |
| `templates/transparency-report.md` | Public report template with boundary and artifact-status sections. |
| `docs/reporting-standard.md` | Required sections, source rules, and review gates. |
| `docs/source-note-policy.md` | How public sources and private exclusions are handled. |
| `docs/correction-policy.md` | Corrections, amendments, deprecations, and takedowns. |
| `docs/artifact-status-policy.md` | Planned/scaffolded/experimental/released/deprecated language for AI artifacts. |
| `docs/public-private-boundary.md` | Explicit allowed and forbidden material. |
| `docs/quality-gate.md` | Required checks before publication. |
| `docs/graphs/` | Mermaid maps for transparency workflow and release reporting. |

## Public Boundary

Allowed:

- public transparency report templates;
- reviewed public transparency reports;
- public governance references;
- public release status summaries;
- public safety review summaries;
- public correction and maintenance notes;
- links to released artifacts with public cards and review status.

Forbidden:

- raw donor lists;
- donor private data;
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

## Non-Claims

This scaffold does not claim that transparency reports, audits, models, datasets, Spaces, impact metrics, grants, or release reviews have been completed. It creates the public reporting structure that will be used when reviewed public material exists.

## Validation

Run:

```bash
scripts/validate-transparency.sh
```

## First Milestone

Transparency reports v0.1 is complete when the report template, reporting standard, correction policy, artifact status policy, boundary document, quality gate, and Mermaid maps are reviewed by human Foundation authority.
