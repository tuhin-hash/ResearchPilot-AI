# ResearchPilot AI — Implementation Checklist

## Phase 1: Architecture & Planning (Current — Completed)
- [x] Verify Dify Cloud Sandbox limits (200 one-time credits, 5 apps, 50 docs / 50 MB KB, 5,000 API calls/mo)
- [x] Verify `langgenius/google_sheets` OAuth 2.0 authentication vs. service-account plugin
- [x] Verify Gemini (chat + `gemini-embedding-001`) and Groq (chat-only) free-tier compatibility and data-use terms
- [x] Document architecture, security plan, and vertical-slice-first roadmap

## Phase 2: External Accounts & Vertical Slice Foundation (Manual Setup + First Slice)
- [ ] Create Dify Cloud Sandbox workspace and add Gemini + Groq free-tier API keys
- [ ] Create Dify Knowledge Base using `gemini-embedding-001`
- [ ] Create private `ResearchPilot_DB` Google Sheet (5 tabs)
- [ ] Configure Google Cloud OAuth 2.0 Client + authorize `langgenius/google_sheets` in Dify Cloud
- [ ] Build & test **Workflow 1: Research Paper Analyzer** in Dify Cloud and export DSL to `workflows/`
- [ ] Build minimal **FastAPI** vertical slice (`POST /papers/upload`, `POST /workflows/analyze`)
- [ ] Build minimal **Next.js** vertical slice UI to upload 1 public PDF, run Paper Analyzer, display evidence-backed output, and verify log row in `Workflow_Logs`

## Phase 3: Remaining Four Workflows (Fitting Within <= 5 Dify Apps)
- [ ] Build & export **Workflow 2: Literature Review Generator**
- [ ] Build & export **Workflow 3: Research Gap Detector** (labeling gaps as hypotheses)
- [ ] Build & export **Workflow 4: Research Quiz & Viva Generator**
- [ ] Build & export **Workflow 5: Research Paper Comparison**
- [ ] Integrate **AI Research Chat** (within the 5-app Sandbox cap via Chatflow/Router)

## Phase 4: Google Apps Script Automation
- [ ] Add `apps-script/` `.gs` scripts using `PropertiesService` and `UrlFetchApp`
- [ ] Implement spreadsheet-triggered logging/batch evaluation helpers (chunked under 6-min limit)

## Phase 5: Full FastAPI Backend & Next.js Academic SaaS UI
- [ ] Complete FastAPI endpoints, validation, error handling, and OpenAPI docs
- [ ] Build all 9 Next.js pages (dark navy + violet theme, skeletons, empty/error states, downloadable reports)

## Phase 6: Testing, Evaluation & Documentation
- [ ] Create 20+ evaluation questions in `evaluation/` and `Eval_Questions`
- [ ] Measure Precision@K, citation accuracy, groundedness, hallucination handling, and latency
- [ ] Run TypeScript checks, ESLint, Next.js production build, and pytest
- [ ] Finalize `README.md` with architecture diagram, evaluation results, and screenshots
