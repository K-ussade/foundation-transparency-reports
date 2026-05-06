# Release Reporting Map

## Purpose

This graph shows how transparency reports should reference GitHub companion repositories and Hugging Face artifacts without overstating release status.

## Mermaid Diagram

```mermaid
flowchart LR
  subgraph github["GitHub Companion Repositories"]
    governance["foundation-governance"]:::foundation
    modelCards["foundation-model-cards<br/>planned"]:::release
    datasetCards["foundation-dataset-cards<br/>planned"]:::release
    spaces["foundation-spaces<br/>planned"]:::release
    safety["civic-ai-safety-notes<br/>planned"]:::foundation
  end

  subgraph hf["Hugging Face Artifacts"]
    models["Models<br/>planned until cards and review exist"]:::release
    datasets["Datasets<br/>planned until cards and review exist"]:::release
    hfspaces["Spaces<br/>planned until README and review exist"]:::release
  end

  subgraph reports["Transparency Reports"]
    status["Artifact status table"]:::workflow
    releaseReport["Release transparency report"]:::foundation
    correction["Correction or deprecation notice"]:::workflow
  end

  governance --> status
  modelCards -. card and notes required .-> status
  datasetCards -. card and notes required .-> status
  spaces -. demo README required .-> status
  safety -. safety limits required .-> status
  models -. released only after review .-> status
  datasets -. released only after review .-> status
  hfspaces -. released only after review .-> status
  status --> releaseReport
  releaseReport --> correction

  classDef foundation fill:#fff3d7,stroke:#9a6b00,color:#463100;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- Transparency reports can reference planned artifacts, but status must be explicit.
- Released Hugging Face artifacts require cards, notes, review status, and GitHub companion links.
- Corrections are part of release reporting, not an afterthought.

## Boundary Notes

- Reports must not include unreleased weights, private training corpora, private evaluations, or sealed methods.
- Planned names are not evidence of released artifacts.
- Safety notes and limitation statements are required before public reliance is invited.

## Follow-Up Actions

- Link model, dataset, and Space card repositories after they are scaffolded.
- Add release transparency reports only after actual releases occur.
- Update the artifact status policy before first experimental release.
