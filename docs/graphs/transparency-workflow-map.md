# Transparency Workflow Map

## Purpose

This graph shows how public transparency reports move from report scope through source review, boundary review, publication, correction, and maintenance.

## Mermaid Diagram

```mermaid
flowchart TB
  subgraph authority["Foundation Authority"]
    human["Human governance and transparency authority"]:::authority
    governance["foundation-governance"]:::foundation
  end

  subgraph preparation["Report Preparation"]
    scope["Report scope"]:::workflow
    sources["Source notes"]:::workflow
    boundary["Boundary review"]:::risk
    draft["Public-safe report draft"]:::workflow
  end

  subgraph publication["Public Publication"]
    report["Published report"]:::foundation
    index["reports/README.md"]:::public
    correction["Correction or deprecation path"]:::workflow
  end

  human ==> scope
  governance --> scope
  scope --> sources
  sources --> boundary
  boundary --> draft
  draft ==> report
  report --> index
  report --> correction
  correction -. review update .-> human

  classDef authority fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef foundation fill:#fff3d7,stroke:#9a6b00,color:#463100;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
  classDef risk fill:#fff1f2,stroke:#be123c,stroke-width:2px,color:#5f0715;
```

## Interpretation Notes

- Reports start with human-approved scope and governance alignment.
- Source notes and boundary review precede public drafting.
- Published reports need correction, amendment, deprecation, or maintenance paths.

## Boundary Notes

- Private drafts, donor data, student data, private incidents, legal drafts, and sealed IP must not enter public reports.
- Public summaries of private decisions require explicit review.
- Generated report text inherits the boundary of its source material until reviewed.

## Follow-Up Actions

- Add first public report only after human review.
- Add correction records when public reports are amended.
- Update this map when report classes or review gates change.
