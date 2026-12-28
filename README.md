# Healthcare LLM Retrieval and Evaluation Harness

> Synthetic-data learning project built to prepare for a JD. Not production, no real user/patient/player data.

Prototypes a privacy-aware retrieval assistant over synthetic healthcare help-centre articles, with grounded answers, citations, refusal on low confidence, and an evaluation harness for faithfulness and latency.

## Architecture
```mermaid
flowchart LR
  A[Synthetic data] --> B[Features / retrieval]
  B --> C[Model / agent]
  C --> D[Evaluation harness]
  D --> E[Metrics + monitoring]
```

## Run
`python3 main.py` and `python3 -m unittest -v`

## Metrics and monitoring
Accuracy/calibration or faithfulness/latency tracked per run; drift, error slices and failure cases logged for review. Human approval before any consequential action.

Tech: Python, LLM, RAG, Prompting, Evaluation
