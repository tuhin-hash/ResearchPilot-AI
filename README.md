# ResearchPilot AI

An open-source, zero-cost AI-powered academic research assistant built with **Dify Cloud (Sandbox)**, **Google Gemini & Groq** (free-tier APIs), **Google Sheets & Apps Script**, **FastAPI**, and **Next.js**.

> **Status:** Phase 1 complete (Architecture, Provider Limits & Security Planning).

## Overview

ResearchPilot AI helps researchers and students analyze public academic papers, synthesize literature reviews, detect research gaps, compare methodologies across studies, and generate study quizzes and viva questions — with strict separation between **extracted paper evidence** and **AI-generated interpretations**.

## Architecture

- **AI & RAG Engine:** Dify Cloud (Sandbox) — Knowledge Base (`gemini-embedding-001`) + 5 core workflows (within ≤ 5 Dify Apps)
- **LLM Providers (Free Tier):** Google AI Studio (`gemini-2.5-flash` + `gemini-embedding-001`) & Groq (chat completions)
- **Persistence & Automation:** Private Google Sheets (`langgenius/google_sheets` OAuth 2.0) + Google Apps Script (`UrlFetchApp` + `PropertiesService`)
- **Backend API:** Python FastAPI (PDF validation, secure Dify API proxy, optional local Ollama offline eval)
- **Frontend UI:** Next.js + TypeScript + Tailwind CSS

### Documentation
- [System Architecture & Vertical Slice Strategy](docs/architecture.md)
- [Dify Cloud Limits, Providers & Google Sheets Auth](docs/providers-and-limits.md)
- [Integration & Security Plan](docs/security-and-integration.md)
- [Implementation Checklist](docs/implementation-checklist.md)

## Project Structure

```text
ResearchPilot-AI/
├── backend/        # FastAPI integration service
├── frontend/       # Next.js + TypeScript academic SaaS UI
├── workflows/      # Exported Dify workflow DSLs and documentation
├── evaluation/     # RAG & workflow evaluation suite (20+ test cases)
├── docs/           # Architecture, provider limits, security plan, checklist
└── docker/dify/    # Preserved self-hosted Dify reference (inactive)
```

## License

Open-source (MIT / details to be finalized).
