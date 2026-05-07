# Model Card System Map

## Purpose

This graph maps model-card templates to future model release review.

## Mermaid Diagram

```mermaid
flowchart LR
    cards["foundation-model-cards<br/>published / scaffolded"]:::public
    safety["civic-ai-safety-notes"]:::public
    hfIndex["foundation-huggingface-index"]:::public
    review["Model release review"]:::workflow
    model["Future HF model<br/>planned then released"]:::release

    cards --> review
    safety --> review
    hfIndex --> review
    review --> model

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Model cards are release companions, not weights or endpoints.
- Release review connects cards, safety, and index status.

## Boundary Notes

- Private corpora, weights, eval internals, and sealed methods are excluded.
- Planned models remain planned.

## Follow-Up Actions

- Add concrete card instances only after review.
- Keep model names synchronized with HF index.
