# Ceci — AI Assistant for São Paulo Public Transport

**3rd place, FIAP Next 2025.**

Ceci is an LLM-powered assistant for São Paulo public transport, built as part of the Acessi project at FIAP. It answers questions about lines, stations, fares, transfers and service disruptions, with semantic guardrails that keep the conversation scoped to urban mobility.

## What it does

- Conversational answers in 5 languages (pt/en/es/fr/it)
- Retrieval-augmented generation over transport knowledge, with cached embeddings
- Tool calling through an MCP-style orchestration layer (routes, FAQ, PDF reports)
- Semantic guardrails for scope control
- Real-time streaming responses over WebSocket
- Automatic technical report generation for transport managers

## Architecture

```text
React frontend (WebSocket client)
        │
FastAPI backend (app.py)
  ├─ WebSocket streaming (/ws/ceci)
  ├─ LLM orchestrator + tool calling
  ├─ RAG index (text-embedding-3-large)
  ├─ Intent routing and guardrails
  └─ Report generation (PDF)
```

Key modules: `orchestrator.py` (agent coordination), `rag_index.py` (retrieval), `smart_router.py` and `intent.py` (routing), `prompt_builder.py`, `nlp_processor.py`, `services/` (domain tools), `tests/run_use_case_tests.py` (use-case tests).

## Stack

Python 3.12 · FastAPI · OpenAI API · MCP · RAG · WebSocket · Docker · Azure

## Running locally

```bash
pip install -r requirements.txt
python app.py
```

Deployment notes for Azure/VM are in `DEPLOY_VM.md` and `azure-deploy.yml`. Project strategy presentation: `APRESENTACAO_ESTRATEGIA.md`.

## Team

- **Vinícius Ruggeri** — AI architecture: LLM engine, MCP orchestration, project vision
- **Barbara Bonome** — front-end and database architecture
- **Beatriz** — back-end (Java) and legacy system integration

FIAP · Next 2025
