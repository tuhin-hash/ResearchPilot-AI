# Integration & Security Plan

## 1. Secret & Credential Boundaries

| Secret / Credential | Storage Location | Never Stored In |
| :--- | :--- | :--- |
| `DIFY_API_KEY_*`, `DIFY_DATASET_ID` | `backend/.env` (gitignored) | Frontend code, Git, Google Sheets |
| Gemini & Groq API Keys | Dify Cloud Workspace Settings | Frontend, `backend/.env` (unless local eval), Git |
| Google OAuth Client ID & Secret | Dify Cloud `langgenius/google_sheets` plugin config | Git, frontend, spreadsheets |
| Apps Script `DIFY_API_KEY` | `PropertiesService.getScriptProperties()` | `.gs` source code, spreadsheet cells, Git |

## 2. Backend Security Controls (FastAPI)
- **File Validation:** Accept `.pdf` only; verify MIME type (`application/pdf`) and `%PDF-` magic bytes; enforce max file size (e.g., 5–10 MB) to protect Dify's 50 MB KB quota.
- **Input Validation:** Pydantic schemas for all request bodies; reject empty queries, oversized prompts, and invalid workflow modes with HTTP `400`/`422`.
- **Rate-Limit & Error Handling:** Gracefully handle HTTP `429` from Dify/Gemini/Groq and `502`/`504` upstream timeouts without leaking internal stack traces or API keys.
- **CORS:** Restrict allowed origins to the configured Next.js frontend origin (`http://localhost:3000` in local dev).

## 3. Google Sheets & Apps Script Security
- Keep `ResearchPilot_DB` **Private** (restricted to your Google account). Never use "Anyone with the link" or "Publish to web".
- Store `DIFY_API_KEY` only in `PropertiesService.getScriptProperties()`.
- Use `UrlFetchApp.fetch` with `muteHttpExceptions: true` and `https://api.dify.ai/v1/...` over TLS.
- Respect Apps Script's **6-minute execution limit** by chunking any batch operations.

## 4. Data Privacy & Grounding Rules
- **Public Papers Only:** Because Gemini's free tier permits model improvement review on free inputs, use only public/open-access research PDFs.
- **Anti-Hallucination & Citation Rule:** Every workflow prompt must instruct the LLM to separate **Extracted Evidence (with paper title/chunk reference)** from **AI-Generated Interpretation**, and to state clearly when evidence is missing rather than inventing citations, authors, or page numbers.
