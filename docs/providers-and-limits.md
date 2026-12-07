# Dify Cloud Limits, Model Providers & Google Sheets Authentication

## 1. Dify Cloud Sandbox (Free Plan) Constraints

| Resource | Sandbox Limit | Impact & Design Mitigation |
| :--- | :--- | :--- |
| **Message Credits** | **200 one-time credits** | Only for Dify-hosted models. **Mitigation:** Configure BYO free-tier API keys (Gemini + Groq) immediately so workflows continue at \$0 after credits expire. |
| **Apps** | **Max 5 Apps** | 5 workflows + 1 chat = 6 apps. **Mitigation:** Combine AI Research Chat + Paper Analyzer into 1 Chatflow with conditional routing (or use a Master Router workflow), keeping total apps ≤ 5. |
| **Workspace / Team** | **1 Workspace, 1 Member** | Single-developer portfolio workspace (sufficient). |
| **Knowledge Base** | **50 documents, 50 MB total** | **Mitigation:** Curate 10–25 concise public PDFs; enforce per-file size caps in FastAPI (e.g., ≤ 5 MB/PDF). |
| **Knowledge API Rate** | **10 requests / minute** | **Mitigation:** Avoid polling loops; cache document metadata in Google Sheets. |
| **API Calls & Triggers** | **5,000 API calls/mo**, **3,000 triggers/mo** (max 2 triggers/workflow) | **Mitigation:** Batch evaluation runs and avoid redundant retries. |
| **Log Retention** | **30 days** | **Mitigation:** Persist workflow execution logs permanently in Google Sheets (`Workflow_Logs`). |

---

## 2. Model Provider Verification (Chat vs. Embeddings)

### Google Gemini (Google AI Studio — Free Tier)
- **Compatibility:** Supports **both Chat and Embeddings** in Dify Cloud.
- **Chat Models:** `gemini-2.5-flash` (and Flash-Lite variants where available).
  - Typical free-tier caps: **~5–15 RPM**, **250,000 TPM**, **~20–500 RPD** (project-wide; resets midnight Pacific Time; verify exact live quota in Google AI Studio).
- **Embedding Model:** `gemini-embedding-001` (separate from chat quota).
  - Typical free-tier caps: **~100 RPM**, **~30,000 TPM**, **~1,000 RPD**, up to **2,048 input tokens**, configurable dimensions (`768`, `1536`, `3072`).
- **Google Free-Tier Data-Use Terms (CRITICAL):**
  - On the **Free Tier** (no linked Google Cloud billing), **Google may collect and use API inputs, prompts, outputs, and feedback to review, train, and improve Google products and ML models**.
  - **Policy for ResearchPilot AI:** Only upload **public, open-access academic papers** (e.g., arXiv). Never upload confidential, unpublished, or personally identifiable documents.

### Groq (GroqCloud — Free Tier)
- **Compatibility:** Supports **Chat / Text Generation ONLY** via Dify's Groq / OpenAI-compatible provider (`https://api.groq.com/openai/v1`).
- **Embeddings:** **Not supported.** Groq does not provide an `/embeddings` endpoint; RAG embeddings must come from Gemini (`gemini-embedding-001`).
- **Typical Free-Tier Caps:** Organization-wide limits around **10–30 RPM**, **100–1,000 RPD**, **~8,000 TPM**, **~200,000 TPD** depending on the active model in Groq Console.
- **Role in ResearchPilot AI:** Fast secondary/backup LLM for structured extraction, comparisons, and quiz generation.

### Local Ollama (`D:\OllamaModels`, `llama3.2:3b`)
- **Dify Cloud Compatibility:** Cannot connect directly to `127.0.0.1:11434` without public tunneling. We **will not** expose Ollama publicly.
- **Role:** Kept strictly local (`127.0.0.1:11434`) for optional offline/local evaluation scripts without consuming cloud quotas.

---

## 3. Google Sheets Authentication: `langgenius/google_sheets` (OAuth 2.0) vs. Service Account

| Criterion | `langgenius/google_sheets` (Official Marketplace Plugin) | Older Service-Account Plugin |
| :--- | :--- | :--- |
| **Auth Mechanism** | **OAuth 2.0** (Google Cloud Web Client ID + Client Secret) | Static Service Account JSON private key |
| **Dify Cloud Support** | Native `https://` OAuth callback URL (`.../console/api/oauth/plugin/langgenius/google_sheets/google_sheets/tool/callback`) | Requires pasting full private JSON key into plugin config |
| **Required Google APIs** | **Google Sheets API** + **Google Drive API** | Google Sheets API (+ optional Drive API) |
| **Secret Hygiene** | No long-lived private JSON key file stored on disk | Static private key file must be guarded |
| **Operational Caveat** | OAuth consent screen in "Testing" mode expires refresh tokens after ~7 days (requires periodic re-auth unless published/verified) | No 7-day token expiry, but older/unofficial plugin path |

**Recommendation:** Use the official **`langgenius/google_sheets` plugin with OAuth 2.0** on Dify Cloud Sandbox. It is the officially supported, actively maintained Dify plugin and avoids managing static Service Account JSON keys.
