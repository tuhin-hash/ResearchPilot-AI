# ResearchPilot AI

An open-source, zero-cost AI-powered academic research assistant built with **Dify Community Edition**, **Ollama** (local LLM & embeddings), **RAG**, **FastAPI**, and **Next.js**.

> **Status:** Project initialization in progress (Phase 1–2).

## Overview

ResearchPilot AI helps researchers and students analyze academic papers, synthesize literature reviews, detect research gaps, compare methodologies across studies, and generate study quizzes and viva questions — running 100% locally on consumer hardware with strict citation grounding.

## Planned Architecture

- **LLM & Embeddings:** Ollama (`llama3.2:3b` + local embedding model)
- **Orchestration & RAG:** Dify Community Edition (self-hosted via Docker Compose)
- **Backend API:** Python FastAPI (secure Dify integration, validation, file handling)
- **Frontend UI:** Next.js + TypeScript + Tailwind CSS

## Project Structure

```text
ResearchPilot-AI/
├── backend/        # FastAPI integration service
├── frontend/       # Next.js + TypeScript academic SaaS UI
├── docker/dify/    # Self-hosted Dify Community Edition configuration
├── workflows/      # Exported Dify workflow DSLs and documentation
├── evaluation/     # RAG & workflow evaluation suite (20+ test cases)
└── docs/           # Architecture diagrams, setup guides, screenshots
```

## License

Open-source (details to be finalized).
