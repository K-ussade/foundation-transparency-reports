# Quality Gate

## Purpose

This quality gate defines the minimum checks before public transparency-report changes are merged or published.

## Required Checks

| Gate | Required Outcome |
| --- | --- |
| Entity voice | Foundation transparency voice is preserved and not written as company marketing. |
| Boundary | Private, sensitive, sealed, donor, student, school, volunteer, customer, legal, incident, and secret material is excluded. |
| Source notes | Public claims have source notes or status labels. |
| Artifact status | GitHub and Hugging Face artifacts use planned/scaffolded/experimental/released/deprecated status accurately. |
| Governance authority | Human Foundation authority remains upstream of publication. |
| Correction path | Reports include correction or amendment path. |
| Graph consistency | Mermaid maps match reporting and release workflows. |
| Validation | `scripts/validate-transparency.sh` passes. |

## Done Means

Work is done when:

- required files are present;
- reports or templates are public-safe;
- Foundation independence is preserved;
- no private or sealed material is exposed;
- no unreleased AI artifact is claimed;
- relevant graphs are updated;
- validation passes.
