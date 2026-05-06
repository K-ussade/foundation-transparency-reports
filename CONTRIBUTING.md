# Contributing

## Purpose

Public contributions should improve reporting clarity, source-note discipline, correction policy, artifact-status language, and public trust boundaries.

## Contribution Rules

| Area | Rule |
| --- | --- |
| Sensitive data | Do not submit donor private data, raw donor lists, student data, school private data, volunteer private data, customer data, secrets, logs, private telemetry, incident details, or sealed IP. |
| Reports | Do not add a report unless it is public-safe, sourced, status-labeled, and reviewed. |
| Metrics | Do not add impact, finance, release, safety, or program metrics without source and review status. |
| AI artifacts | Do not claim a model, dataset, or Space is released unless public cards, release notes, safety notes, companion links, and governance review status exist. |
| Entity voice | Use Foundation transparency voice. Do not write reports as company marketing or YOSOR product documentation. |
| Graphs | Update Mermaid maps when reporting workflow, release reporting, correction, or boundary behavior changes. |

## Pull Request Checklist

- [ ] The change is public-safe.
- [ ] Foundation independence remains clear.
- [ ] Private, sealed, donor, student, school, volunteer, customer, legal, incident, and secret material is excluded.
- [ ] Claims have source notes or status labels.
- [ ] Affected graphs and quality gates are updated.
- [ ] `scripts/validate-transparency.sh` passes.

## Security And Privacy

Do not report secrets, private records, sensitive incidents, or security-sensitive operational details in public issues. Use the private security path in `SECURITY.md`.
