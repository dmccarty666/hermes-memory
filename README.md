# Hermes Memory

**Hermes Local Memory** — hybrid retrieval (FTS5 + Qdrant), dream worker, session management, and multi-agent audit pipeline for the Hermes AI agent system.

## Project Overview

- **Type**: AI Infrastructure / Memory System
- **Owner**: David McCarty
- **Phase**: 6 complete — Memory hardening done, all gates passed (2026-05-24)

## Quick Start

```bash
# Install
pip install -e .

# Run memory system
python -m hermes_memory.cli

# Run dream worker (nightly embedding pipeline)
python -m hermes_memory.dream
```

## Documentation

- `PROJECT.md` — Project overview, goals, and structure
- `TASKLIST.md` — Active tasks and roadmap
- `EPICS.md` — Feature epics with user stories
- `TDD.md` — Technical architecture and design
- `prd.md` — Product requirements
- `Plan.md` — Execution plan
- `souls/` — SOUL agent definitions (hm-orchestrator, hm-auditor, hm-developer, etc.)

## Architecture

- **FTS5** — Full-text search on session transcripts
- **Qdrant** — Vector DB for semantic search
- **Dream Worker** — Nightly sequential embedding pipeline
- **Auditor** — Phase-gate quality checks between milestones