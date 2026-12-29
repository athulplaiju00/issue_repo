---
name: issue-repo
description: Context and working rules for the issue_repo project, a FastAPI RAG backend that stores system issues in Oracle ADW, vectorizes them with embeddings, and answers questions through a chat endpoint. Use when working on any file in this repo (routers, embeddings, services, models) or when asked about its APIs, data flow, or how to run it.
---

# issue_repo

Python FastAPI backend for Retrieval-Augmented Generation over system issues (tickets).

## Product overview

Aspire Systems' knowledge repository lets users add new issues and track them with filters for status, affected module, issue ID and description text. Each issue, with its title and description, is stored as an OpenAI embedding in Oracle vector storage. Users can view summary metrics across all issues and browse the module and submodule lists that organize them.

When a user asks a question about existing issues in natural language, the system retrieves the most relevant content from the backend vectors and presents it in clear, step-by-step format. If nothing relevant is found, the system checks the web and responds in the same step-by-step format.

Responses to users should always use the step-by-step format, including answers from the web fallback.

## Layout

- `app/main.py`: FastAPI app entry point. Configures CORS and includes all routers.
- `app/router/issues.py`: CRUD for issues, Excel (.xlsx) bulk upload, and background vectorization of new issues.
- `app/router/embedding.py`: `/chat` (full RAG loop), `/search_issues` (semantic retrieval), `/store_vectors` (force vectorization).
- `app/router/filemanage.py`: file attachments linked to issues.
- `app/router/user.py`: authentication and user context.
- `embeddings/embeddings.py`: issue embeddings (text-embedding-ada-002, 1536 dimensions), with a concurrency semaphore, exponential backoff, and commit-per-insert checkpointing so runs can resume.
- `embeddings/embeddingsfiles.py`: vectorization of uploaded PDF and Word documents.
- `embeddings/embeddingsweb.py`: vectorization of scraped web pages.
- `services/ai_service.py`: `ask_ai(question)`, the single wrapper for LLM completions.
- `services/tls.py`, `services/fusion_service.py`, `services/filemanagement.py`, `services/user_service.py`: TLS handling, result fusion, file helpers, user lookups.
- `models/issue_queries.py`: SQL for Oracle Autonomous Data Warehouse (main issue tracker plus a metadata reference schema).

## Data flow

1. Issues are inserted through `POST /issues` or `POST /issues/bulk-upload`.
2. Vectorization runs in the background for new issues.
3. `/search_issues` runs a vector search in Oracle 23ai.
4. `/chat` passes the retrieved issues as context to the LLM through `ask_ai`.

## Running locally

```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 5025
```

Local development uses port 5025. Deployment uses HTTPS with certificates passed on the command line. Do not hardcode certificate paths in code.

## Working rules

- Never commit credentials, API keys, database passwords, or certificate material. A recent commit removed hardcoded secrets, so keep it that way and read them from environment variables or a config file that is git-ignored.
- All outbound LLM and embedding calls go through the enterprise proxy in `ai_service.py` and `embeddings/`. Keep proxy and TLS settings in those modules, not scattered across routers.
- Keep route handlers thin. Put database work in `models/issue_queries.py` and logic in `services/` or `embeddings/`.
- Before changing embedding behavior, keep the 1536-dimension vector size and the checkpointing logic. Changing either requires re-vectorizing stored issues.
- After any change, start the app and check that it imports cleanly before reporting success.
