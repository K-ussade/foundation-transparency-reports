# Artifact Status Policy

## Purpose

This policy standardizes how transparency reports describe GitHub repositories, Hugging Face models, datasets, and Spaces.

## Artifact Statuses

| Status | Meaning |
| --- | --- |
| Planned | Name, purpose, and review path are documented; no public artifact is claimed. |
| Scaffolded | Public repo exists with README, card, template, or safety notes; no release claim unless stated. |
| Experimental | Limited reviewed artifact exists for evaluation with explicit limitations. |
| Released | Public artifact has approved card, safety notes, release notes, companion links, and review status. |
| Deprecated | Artifact remains visible only with replacement, sunset, or archival context. |

## Reporting Rules

- Report GitHub repositories and Hugging Face artifacts by status.
- Do not describe planned artifacts as released.
- Do not imply model weights, datasets, demos, or benchmarks exist because a name is reserved.
- Link to cards, release notes, safety notes, and companion repos when an artifact is released.
- State limitations and review status for experimental artifacts.

## Hugging Face Release Criteria

A Hugging Face model, dataset, or Space may be reported as released only when it has:

- a public Hugging Face repository;
- an appropriate model card, dataset card, or Space README;
- release notes;
- safety and limitations notes;
- GitHub companion link;
- Foundation context link;
- governance review status.
