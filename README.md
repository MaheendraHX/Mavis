# Mavis

A personal AI assistant with a FastAPI backend and a React front end. Mavis answers from the
live web, reads files and images, keeps conversation history, and can edit code in a sandboxed
workspace — with every change proposed, verified and reversible.

The hosted demo is currently offline while the next version is rebuilt. The backend and front
end in this repository are the working implementation.

## What it does

**Conversation** — `/chat` for complete responses, `/chat/stream` for token streaming, with
history persisted per conversation and listed via `/conversations`.

**Reading** — PDFs, DOCX and PPTX through `pypdf`, `python-docx` and `python-pptx`; images;
and arbitrary URLs, extracted with `trafilatura` and `beautifulsoup4`.

**Research** — web search through DuckDuckGo, plus an optional Serper key for better results.

**A sandboxed coding workspace** — `/coding/*` and `/temporary-projects/*` expose a
propose → apply → verify → rollback cycle. The model never writes to disk directly: it produces
a proposal with a TTL, which is applied and verified on request, and can be rolled back.

**Owner-only tools** — PC control and code workspace access are both disabled by default and
gated behind an owner passkey, so a public deployment cannot reach them.

**Operations** — usage quotas (guest message limit, per-minute request cap), monitoring events,
and optional Telegram alerts.

**Voice mode** — `main.py` is a separate local script that runs Mavis in the terminal with
speech input and output via `sounddevice` and `pyttsx3`. It is not part of the deployed service.

## Architecture

```
api.py                       FastAPI app: chat, files, URLs, coding workspace, auth, quotas
memory.py                    Conversation storage and history
usage_store.py               Guest quotas and rate limits (SQLite or Postgres)
coding_workspace.py          Owner's source workspace: propose / apply / verify / rollback
temporary_project_workspace.py  Ephemeral project sandboxes and downloads
monitoring_store.py          Event log and alert dispatch
telegram_alerts.py           Telegram notification transport
voice.py                     Speech input and output helpers
pc_control.py                Guarded desktop commands (off by default)
url_reader.py                URL fetching and text extraction
file_reader.py               PDF / DOCX / PPTX parsing
web_search.py                DuckDuckGo search
tools.py                     Shared tool definitions
main.py                      Local terminal + voice client
frontend/                    React (TanStack Start, Vite, Tailwind v4, Radix UI)
```

Roughly 4,900 lines of Python across the backend modules.

## Providers

Gemini 2.5 Flash is the primary model. Groq is retained as a fallback for transient errors and
rate limits, selected with `MODEL_PROVIDER`.

## Running locally

Backend (Python 3.12):

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then fill in the keys below
uvicorn api:app --reload --port 8000
```

Front end:

```bash
npm run setup                    # installs frontend dependencies
cd frontend && npm run dev
```

## Configuration

Set in `.env` for local use, or as environment variables on the host:

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Primary provider credentials |
| `MODEL_PROVIDER` | `gemini` or `groq` |
| `GROQ_API_KEY`, `GROQ_MODEL`, `GROQ_BACKUP_MODEL` | Fallback provider |
| `ALLOWED_ORIGINS` | CORS allowlist for the front end |
| `DATABASE_URL` | Postgres URL for durable quotas; falls back to SQLite |
| `GUEST_MESSAGE_LIMIT`, `PUBLIC_REQUESTS_PER_MINUTE` | Public demo limits |
| `OWNER_PASSKEY`, `OWNER_SESSION_TTL_SECONDS`, `SESSION_SECRET` | Owner authentication |
| `PC_CONTROL_ENABLED`, `CODE_WORKSPACE_ENABLED` | Both default to `false` |
| `CODE_PROPOSAL_TTL_SECONDS`, `TEMP_PROJECT_TTL_SECONDS` | Proposal and sandbox expiry |
| `SERPER_API_KEY` | Optional search provider |

Never commit `.env`. `.env.example` lists every variable the app reads.

## Tests

The tests are plain scripts rather than a test runner:

```bash
python test_mavis_core.py
python test_deployment_smoke.py
python test_coding_workspace.py
python test_temporary_project_workspace.py
```

CI (`.github/workflows/`) compiles the backend sources, runs the provider/quota/access and
deployment smoke tests, and lints the active chat components on the front end.

## Deployment

`render.yaml` defines the backend service: builds with `pip install -r requirements.txt`, runs
`uvicorn api:app`, health-checks `/health`. The front end deploys to Vercel.

Provider keys and the owner passkey are set on the host, never in the repository.

## Known limitations

- The public deployment disables PC control and the code workspace on purpose.
- Guest sessions are capped by message count and request rate.
- The hosted demo is offline at the moment; `mavis-gamma.vercel.app` serves a status page.
- `main.py` (terminal and voice mode) is local-only and unmaintained relative to the web API.
