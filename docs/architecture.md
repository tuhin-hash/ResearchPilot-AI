# ResearchPilot AI — System Architecture (Dify Cloud Edition)

## 1. Architectural Overview

ResearchPilot AI uses a **zero-cost, modular cloud-orchestrated architecture** built around **Dify Cloud (Sandbox)**, **Google Sheets**, **Google Apps Script**, **FastAPI**, and **Next.js**.

### Clear Separation of Responsibilities
To avoid duplicating logic across services, each layer has a strict single responsibility:

| Layer | Responsibility | Does NOT Do |
| :--- | :--- | :--- |
| **Next.js + TypeScript + Tailwind** | Academic SaaS UI, PDF upload UX, workflow triggers via FastAPI, report display & export | Never stores API keys or calls Dify/Google Sheets directly |
| **FastAPI Backend** | Input/PDF validation (MIME, size, empty checks), secure Dify Cloud API proxy, upload orchestration, optional local Ollama offline eval | Does not duplicate spreadsheet automation or workflow prompts |
| **Dify Cloud (Sandbox)** | Knowledge Base indexing/RAG, LLM & embedding orchestration, 5 core AI workflows, citation-grounded generation | Does not serve public frontend assets or bypass FastAPI auth |
| **Google Sheets (`ResearchPilot_DB`)** | Structured persistence for paper metadata, research notes, workflow execution logs, evaluation questions & results | Never published publicly; never stores API keys |
| **Google Apps Script** | Optional spreadsheet-triggered automation (`onEdit`, custom menus, scheduled batch jobs via `UrlFetchApp` + `PropertiesService`) | Does not duplicate FastAPI's user-facing PDF upload or UI proxy |

---

## 2. Component Integration Diagram

```mermaid
flowchart LR
    UI["Next.js + Tailwind UI\n(No Secrets)"] -->|"REST / JSON"| API["FastAPI Backend\n(backend/.env)"]
    API -->|"/v1/datasets & /v1/workflows/run"| DIFY["Dify Cloud (Sandbox)\nKnowledge Base + <=5 Apps"]
    DIFY -->|"BYO Free API Keys"| LLM["Free Cloud Models\nGemini (Chat + Embed) & Groq (Chat)"]
    DIFY -->|"langgenius/google_sheets\n(OAuth 2.0)"| SHEETS["Google Sheets\n(Private ResearchPilot_DB)"]
    GAS["Google Apps Script\n(PropertiesService + UrlFetchApp)"] -->|"Optional Sheet / Time Triggers"| DIFY
    GAS <-->|"SpreadsheetApp"| SHEETS
    API -.->|"Optional Local Eval Only\n(127.0.0.1:11434)"| OLLAMA["Local Ollama\n(llama3.2:3b)"]
```

---

## 3. Google Sheets Schema (`ResearchPilot_DB`)

1. **`Papers_Metadata`**: `paper_id`, `title`, `authors`, `year`, `venue`, `dify_doc_id`, `indexing_status`, `uploaded_at`
2. **`Research_Notes`**: `note_id`, `paper_id`, `section`, `extracted_facts`, `ai_interpretation`, `citations`, `created_at`
3. **`Workflow_Logs`**: `run_id`, `workflow_name`, `query_summary`, `status`, `latency_ms`, `provider_model`, `timestamp`
4. **`Eval_Questions`**: `eval_id`, `question`, `expected_paper_ids`, `expected_key_facts`, `category`
5. **`Eval_Results`**: `eval_run_id`, `eval_id`, `precision_at_k`, `citation_accuracy`, `groundedness`, `hallucination_flag`, `latency_ms`, `timestamp`

---

## 4. Vertical-Slice-First Delivery Strategy

Before building all 5 workflows and full UI pages, we will validate **one complete end-to-end vertical slice**:
1. Upload **one public academic PDF** (e.g., open-access arXiv paper) through FastAPI.
2. Index it in a **Dify Cloud Knowledge Base** (using `gemini-embedding-001`).
3. Execute the **Research Paper Analyzer** workflow in Dify Cloud.
4. Return structured output clearly separating **extracted facts** (with source references) from **AI-generated interpretations**.
5. Display the result in a minimal **Next.js** page.
6. Log the workflow run in **Google Sheets** via `langgenius/google_sheets`.

Only after this vertical slice is verified end-to-end will we implement the remaining four workflows (Literature Review Generator, Research Gap Detector, Paper Comparison, and Quiz/Viva Generator), Apps Script automation, and the full 9-page UI.

---

## 5. Preserved Reference Files

The `docker/dify/` directory from the initial self-hosted preparation milestone is preserved untouched in Git history as a local-deployment reference. No Docker containers or volumes are active in this architecture.
