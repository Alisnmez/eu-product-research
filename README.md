![EU Product Research — engineering portfolio](docs/portfolio-banner.svg)

# EU Product Research — evidence-first evaluation prototype

**Python · automated validation · evidence quality · GitHub Actions**

An independent research-tooling project that organizes candidate product opportunities and evaluates the supporting evidence. It is not a sales forecasting product and does not access or modify DalamanWay.

## Engineering approach

```mermaid
flowchart LR
  A[Approved data sources] --> B[Evidence registry]
  B --> C[Evaluation and criteria]
  C --> D[Quality gate]
  D --> E[Research queue and health report]
```

- Explicit criteria and unknown values rather than invented sales or profitability.
- Separation between discovery, evidence validation and opportunity evaluation.
- Automated checks for criteria integrity, deduplication, source handling, pipeline behavior and research health.
- Scheduled GitHub Actions workflow for research diagnostics.

## Code tour

- [Research methodology](RESEARCH_METHOD.md)
- [Criteria](criteria.py)
- [Evidence registry](evidence_registry.py)
- [Quality gate](quality_gate.py)
- [Opportunity pipeline](opportunity_pipeline.py)
- [Tests](tests)
- [Workflow](.github/workflows/research.yml)

## Local verification

```bash
python -m unittest discover -s tests -v
python engine.py status
```

Only enable data sources where access and use are permitted. Fetched pages are not equivalent to verified product candidates.

## Scope and status

The research specification targets 2,000 unique candidate families across 25+ problem domains and 60 criteria. These are **research targets**, not verified results. This repository is a research prototype; a persistent live collection and validated commercial findings are not claimed. No new deployment or spending is required to review the code.


[Ali Sönmez — engineering portfolio](https://github.com/Alisnmez/Alisnmez)
