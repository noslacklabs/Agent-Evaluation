# Agent Evaluator

A standalone full-stack agent evaluation application built with FastAPI, React, DeepEval, and SQLite. It runs on its own, with no dependency on the AI Cowork core platform.

## Features

- DeepEval custom, agentic, RAG, multi-turn, and MCP metric catalog
- REST, WebSocket, Python package, manifest, OpenAI-compatible, framework, Langflow, Azure OpenAI, and Microsoft Foundry onboarding
- CSV, JSONL, and XLSX evaluation datasets and downloadable templates
- Encrypted connector credentials
- Visual score dashboard and PDF report export
- Gemini or another supported LLM-as-a-judge provider

## Quick start on Windows

1. Copy `.env.example` to `.env` and add the judge-provider API key. The startup script creates the file automatically if it is missing.
2. Run `start.bat`.
3. Open `http://127.0.0.1:5173`.

The API runs at `http://127.0.0.1:8002`; interactive API documentation is available at `/docs`.

## Evaluate a Langflow flow

Choose the **Langflow** connection type and give it:

- `base_url`: where Langflow runs, for example `http://127.0.0.1:7860`
- `flow_id`: the flow to call
- an API key, if your Langflow server asks for one (stored encrypted)

The evaluator calls the flow with a separate session for each question and reads its answer, tool calls, and token usage. Streaming is not supported. Flows built with the blocks in [agent-configurator](https://github.com/noslacklabs/agent-configurator) work the same way.

## Settings

All settings are in `.env`; [`.env.example`](.env.example) lists them.

| Variable | Use |
|---|---|
| `GOOGLE_API_KEY`, `GEMINI_MODEL_NAME`, `USE_GEMINI_MODEL`, `DEEPEVAL_JUDGE_MODEL` | The judge model |
| `FRONTEND_ORIGIN`, `VITE_EVALUATOR_API_URL` | Addresses of the frontend and the API |
| `EVALUATOR_ENCRYPTION_KEY` | Key for stored credentials; generated locally if empty |
| `EVALUATOR_MAX_UPLOAD_BYTES`, `EVALUATOR_AGENT_TIMEOUT_SECONDS`, `EVALUATOR_PYTHON_TIMEOUT_SECONDS` | Limits |

## Manual setup

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r ..\requirements.txt
uvicorn main:app --reload --port 8002
```

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

## Dataset requirements

Only `question` or `input` is universally required. Question plus `ground_truth` is enough for compatible reference metrics. RAG grounding metrics additionally need `retrieval_context`, tool metrics need their corresponding tool fields, and conversational metrics need `turns`.

Templates:

- `GET /api/datasets/template.csv`
- `GET /api/datasets/template.jsonl`
- `GET /api/datasets/template.xlsx`

## Tests and builds

```powershell
cd backend
.venv\Scripts\python.exe -m unittest discover -s tests -v

cd ..\frontend
npm run build
```

## Keep out of Git

Never commit `.env`, `backend/data`, uploaded agent packages, or generated credentials. They are already covered by `.gitignore`.
