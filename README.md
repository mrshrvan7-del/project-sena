# Project SENA

Senior Expert Neural Auditor: an LLM call-auditing platform with a three-stage reasoning pipeline and self-critique scoring.

> **Case study only.** This repository describes the design and my contribution. It contains no employer source code, data or call recordings.

**Portfolio write-up:** [saravanashrutheesh.me/project/project-sena](https://saravanashrutheesh.me/project/project-sena/) · **Built by** [Saravana Shrutheesh M](https://saravanashrutheesh.me/)

## What it does

- **Three-stage reasoning:** every audit goes through Reason, Critique and Finalize, so the model checks its own first answer before it is scored.
- **Self-critique scoring:** each result carries an explanation and a check of its own reasoning.
- **Local fine-tuning:** a local Phi-3.5 Mini model was fine-tuned with QLoRA on an 8 GB GPU.

## Architecture (high level)

```mermaid
graph LR
    A[Call transcript] --> B[Reason]
    B --> C[Critique]
    C --> D[Finalize]
    D --> E[Scored audit with explanation]
    F[(MongoDB)] --- E
    G[Celery workers and Redis] --> B
```

## Stack

FastAPI, MongoDB, Celery, Redis, Phi-3.5 Mini, QLoRA.
