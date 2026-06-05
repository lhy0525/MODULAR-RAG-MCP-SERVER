# Codebase Map

This repository is organized around a modular RAG MCP server. Runtime secrets and local credentials should live in ignored local files, while committed files should be source code, tests, prompts, examples, and documentation.

## Runtime Entry Points

- `main.py`: MCP server entry point.
- `scripts/ingest.py`: document ingestion CLI.
- `scripts/query.py`: query CLI.
- `scripts/evaluate.py`: evaluation CLI.
- `scripts/start_dashboard.py`: Streamlit dashboard launcher.

## Source Layout

- `src/core`: shared contracts, settings, query engine, response assembly, and tracing.
- `src/ingestion`: document loading, chunking, transforms, embedding batches, and storage upserts.
- `src/libs`: provider adapters for LLMs, embeddings, rerankers, vector stores, loaders, splitters, and evaluators.
- `src/mcp_server`: MCP protocol wrapper and registered tools.
- `src/observability`: logging, dashboard pages/services, and evaluation runners.

## Tests

- `tests/unit`: fast unit coverage for individual modules.
- `tests/integration`: cross-component behavior and provider integration tests.
- `tests/e2e`: smoke and end-to-end workflows.
- `tests/fixtures`: generated sample documents and golden test data.

## Configuration

- `config/settings.example.yaml`: committed safe template.
- `config/settings.yaml`: ignored local runtime configuration.
- `config/test_credentials.yaml.example`: committed safe QA credential template.
- `config/test_credentials.yaml`: ignored local QA credentials.
- `config/prompts`: committed prompt templates used by transforms and reranking.

## Local And Generated Files

The following should not be committed:

- local credentials and settings
- virtual environments
- local data stores and SQLite databases
- Chroma/vector-store data
- logs, traces, coverage, pytest caches, and temporary test directories
- editor and agent-local settings
