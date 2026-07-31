# mini-agent

A lightweight AI agent application built with **FastAPI, LangChain/LangGraph, and Next.js**.

mini-agent follows three core ideas:

- **Files as memory**
- **Skills as instructions**
- **Observable tool execution**

The project allows developers to inspect and edit the agent's identity, user profile, long-term memory, skills, and workspace files instead of hiding all behavior inside application code or a database.

> **Project status: Beta / Local Development Prototype**
>
> mini-agent is intended for personal learning, AI agent prototyping, and trusted local environments. It does not yet provide production-grade sandboxing, complete multi-tenant isolation, or full security hardening. Do not expose the current version directly to the public internet.

![mini-agent interface](./PRD/img.png)

## Features

- **AI agent chat** using an OpenAI-compatible model API
- **SSE streaming** for responses, tool calls, and tool execution results
- **File-based memory** using editable Markdown files
- **Agent Skills** defined through independent `SKILL.md` files
- **Built-in tools** for shell commands, Python execution, web fetching, local file reading, and knowledge-base search
- **Persistent conversations** using the LangGraph PostgreSQL Checkpointer
- **User and session management** with registration, login, session creation, renaming, and deletion
- **Visual file editing** through Monaco Editor
- **Basic RAG support** using LlamaIndex and documents stored in the local `knowledge/` directory

## Design Principles

### File-First Memory

The agent's main context is stored in readable and editable Markdown files:

- `SOUL.md`: Core behavior, values, and personality
- `IDENTITY.md`: Agent identity and role
- `USER.md`: User profile and preferences
- `AGENTS.md`: Agent behavior and memory-management instructions
- `MEMORY.md`: Long-term memory
- `SKILLS_SNAPSHOT.md`: Index of currently available skills

These files are combined into the agent's system prompt when the backend starts.

### Skills as Instructions

Skills are not hard-coded directly into the main agent workflow. Each skill is stored under `backend/skills/` and described through a `SKILL.md` file.

The agent can identify a suitable skill from the skill snapshot, read its instructions, and then use the available core tools to complete the task.

### Observable Tool Use

The frontend receives streamed events through Server-Sent Events and displays agent output, tool calls, and tool results. This makes it easier to understand how the agent completes tasks and to debug its behavior.

## Architecture

```mermaid
flowchart LR
    U[Browser] --> F[Next.js Frontend]
    F -->|REST / SSE| B[FastAPI Backend]

    B --> A[LangChain Agent]
    A --> L[OpenAI-compatible LLM]
    A --> T[Core Tools]
    A --> M[Markdown Memory]
    A --> S[Agent Skills]
    A --> R[LlamaIndex RAG]

    B --> P[(PostgreSQL)]
    B --> C[(Redis)]

    T --> SH[Shell]
    T --> PY[Python REPL]
    T --> WEB[Web Fetch]
    T --> FILE[File Reader]
```

## Technology Stack

### Backend

- Python 3.10+
- FastAPI
- LangChain
- LangGraph
- LangGraph PostgreSQL Checkpointer / Store
- LlamaIndex
- PostgreSQL
- Redis

### Frontend

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Monaco Editor
- Lucide React

## Project Structure

```text
mini-agent/
├── PRD/
│   ├── Mini OpenClaw Development Requirements Document (PRD).md
│   └── img.png
├── backend/
│   ├── api/
│   │   ├── login.py
│   │   └── user.py
│   ├── memory/
│   │   └── MEMORY.md
│   ├── skills/
│   │   ├── docker-desktop_windows_operation_guide/
│   │   ├── get_weather/
│   │   └── summarization_skill/
│   ├── tools/
│   │   ├── core_tools.py
│   │   ├── memory_manager.py
│   │   └── skills_manager.py
│   ├── utils/
│   │   ├── config.py
│   │   ├── db_init.py
│   │   ├── logger.py
│   │   └── middleware.py
│   ├── workspace/
│   │   ├── AGENTS.md
│   │   ├── IDENTITY.md
│   │   ├── SOUL.md
│   │   └── USER.md
│   ├── app_t.py
│   ├── requirements.txt
│   └── SKILLS_SNAPSHOT.md
├── frontend/
│   ├── src/app/
│   ├── next.config.js
│   └── package.json
├── .env.example
└── README.md
```

## Quick Start

### 1. Prerequisites

Install the following software:

- Python 3.10 or later
- Node.js 18 or later
- PostgreSQL 14 or later
- Redis 6 or later
- An OpenAI-compatible model service

You can use Docker Desktop to start PostgreSQL and Redis quickly:

```bash
docker run -d \
  --name mini-agent-postgres \
  -e POSTGRES_PASSWORD=1234 \
  -e POSTGRES_DB=mini_openclaw \
  -p 5432:5432 \
  postgres:16

docker run -d \
  --name mini-agent-redis \
  -p 6379:6379 \
  redis:7
```

The backend currently uses the following default database connection:

```text
postgresql://postgres:1234@127.0.0.1:5432/mini_openclaw?sslmode=disable
```

> The password above is intended only for local development. Do not use default credentials in a public or production environment.

### 2. Clone the Repository

```bash
git clone <your-repository-url>
cd mini-agent
```

### 3. Configure the Model

Copy the environment variable template.

#### Windows PowerShell

```powershell
Copy-Item .env.example .env
```

#### macOS / Linux

```bash
cp .env.example .env
```

Edit `.env` in the project root:

```env
MODEL=your-model-name
BASE_URL=https://your-openai-compatible-endpoint/v1
API_KEY=your-api-key
```

You can connect mini-agent to OpenAI or another OpenAI-compatible service such as LiteLLM or an Ollama-compatible gateway. Set `BASE_URL` to the appropriate endpoint.

### 4. Start the Backend

Create a virtual environment and install the dependencies.

#### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

cd backend
python -m pip install --upgrade pip
pip install -r requirements.txt tiktoken

$env:PYTHONPATH = "..;."
python -m uvicorn app_t:app --host 127.0.0.1 --port 8002 --reload
```

#### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate

cd backend
python -m pip install --upgrade pip
pip install -r requirements.txt tiktoken

export PYTHONPATH="..:."
python -m uvicorn app_t:app --host 127.0.0.1 --port 8002 --reload
```

After the backend starts, open:

- API: `http://127.0.0.1:8002`
- Swagger UI: `http://127.0.0.1:8002/docs`
- ReDoc: `http://127.0.0.1:8002/redoc`

> The repository currently contains both `app.py` and `app_t.py`. Use `app_t.py` because it includes the PostgreSQL checkpointer, Redis-backed login state, and streamed tool events.

### 5. Start the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

Next.js proxies `/api/*` requests to `http://localhost:8002/api/*` through `frontend/next.config.js`.

## Usage

### Register and Sign In

After opening the frontend, you can register a new account or use one of the local demo accounts created by the backend:

| Username | Password |
|---|---|
| `admin` | `1234` |
| `user1` | `654321` |

These accounts are for local testing only. Remove them and implement secure password hashing before any public deployment.

### Manage Conversations

After signing in, you can:

1. Create a new conversation.
2. Switch between conversations from the sidebar.
3. Rename or delete an existing conversation.
4. Restore conversation state through the PostgreSQL checkpointer.

### Edit Agent Configuration and Memory

The file editor allows you to view and modify:

- `workspace/SOUL.md`
- `workspace/IDENTITY.md`
- `workspace/USER.md`
- `workspace/AGENTS.md`
- `memory/MEMORY.md`

Save the file after editing. The current system prompt is built when the backend starts, so restarting the backend is recommended after changing prompt-related files.

## Built-In Tools

| Tool | Purpose |
|---|---|
| `terminal` | Run shell commands on the backend host |
| `python_repl` | Execute Python code |
| `fetch_url` | Fetch a web page and convert it to Markdown |
| `read_file` | Read files from the backend workspace |
| `search_knowledge_base` | Query the local vector knowledge base |

> `terminal`, `python_repl`, and `fetch_url` are high-risk tools. The current version does not provide a true container-level sandbox or a complete outbound network policy. Enable them only in a trusted local environment.

## Add a Custom Skill

Create a new skill directory under `backend/skills/`:

```text
backend/skills/my_skill/
└── SKILL.md
```

Example `SKILL.md`:

```markdown
---
name: my_skill
description: Describe the problem this skill can solve.
---

# My Skill

## When to Use

Explain when the agent should use this skill.

## Execution Steps

1. Read the required input.
2. Call the allowed tools.
3. Validate the result.
4. Return a structured response.

## Notes

- Describe important limitations.
- Do not store API keys or passwords in this file.
```

Restart the backend after adding or changing a skill. `SkillsManager` will rescan the skills directory and regenerate `backend/SKILLS_SNAPSHOT.md`.

The repository currently includes three example skills:

- Docker Desktop operations on Windows
- Weather lookup instructions
- Conversation summarization through a local LiteLLM service

Some example skills require additional API keys or locally running services. Read the corresponding `SKILL.md` file for configuration details.

## Use the Local Knowledge Base

The RAG tool reads documents from `knowledge/` in the backend working directory and persists its index under `storage/`.

```text
backend/
├── knowledge/
│   ├── document-a.pdf
│   ├── notes.md
│   └── guide.txt
└── storage/
```

To use it:

1. Place documents in `backend/knowledge/`.
2. Restart the backend so the index can be rebuilt.
3. Ask a question related to the documents.
4. The agent can call `search_knowledge_base` to retrieve relevant content.

The current implementation provides basic vector retrieval. It does not yet include BM25, hybrid retrieval, reranking, or complete source citation tracking.

## Main API Endpoints

Protected endpoints require the following headers:

```http
X-Token: <login-token>
X-User-Id: <user-id>
```

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/login` | Sign in |
| `DELETE` | `/api/logout` | Sign out |
| `POST` | `/api/user/register` | Register a user |
| `GET` | `/api/user/info` | Get user information |
| `POST` | `/api/chat` | Send a message with SSE streaming support |
| `GET` | `/api/history/{session_id}` | Get conversation history |
| `GET` | `/api/sessions` | List conversations |
| `POST` | `/api/sessions` | Create a conversation |
| `DELETE` | `/api/sessions/{session_id}` | Delete a conversation |
| `POST` | `/api/sessions/{session_id}/rename` | Rename a conversation |
| `GET` | `/api/skills/list` | List available skills |
| `GET` | `/api/files` | Read Memory, Workspace, or Skill files |
| `POST` | `/api/files` | Save file changes |

Open Swagger UI at `http://127.0.0.1:8002/docs` for complete request and response schemas.

## Security Notes and Known Limitations

The current version is a development prototype with the following limitations:

1. **No secure sandbox:** Shell and Python tools run in the backend host environment.
2. **Trusted users only:** File editing, network access, and tool permissions do not yet have fine-grained access control.
3. **Incomplete multi-user isolation:** Memory, Workspace, Skills, and the knowledge base currently use shared global directories.
4. **Insecure password handling:** The example implementation handles passwords in plain text and must not be used with real user data.
5. **Incomplete resource ownership checks:** Server-side identity binding and session ownership validation must be strengthened before multi-user deployment.
6. **No complete SSRF protection:** Do not expose the service to untrusted users on a host that can access private network resources.
7. **System prompts are not rebuilt per request:** Restart the backend after editing prompt-related Markdown files.
8. **Basic RAG only:** Incremental indexing, deletion synchronization, citations, hybrid retrieval, and evaluation are not yet implemented.

Do not deploy mini-agent directly to the public internet until container isolation, password hashing, per-user storage, session ownership validation, outbound network controls, and audit logging have been implemented.

## Troubleshooting

### The Backend Cannot Connect to PostgreSQL

Check whether PostgreSQL is running:

```bash
docker ps
```

If you are not using the default connection, set `DB_URL` before starting the backend.

#### Windows PowerShell

```powershell
$env:DB_URL = "postgresql://user:password@127.0.0.1:5432/mini_openclaw?sslmode=disable"
```

#### macOS / Linux

```bash
export DB_URL="postgresql://user:password@127.0.0.1:5432/mini_openclaw?sslmode=disable"
```

### Redis Connection Fails

The backend currently uses:

```text
host: localhost
port: 6379
database: 6
```

Make sure Redis is running and listening on port `6379`.

### `No module named tiktoken`

Install the missing package:

```bash
pip install tiktoken
```

### The Frontend Opens but API Requests Fail

Verify that:

- The backend is running at `127.0.0.1:8002`.
- The frontend is running at `localhost:3000`.
- The proxy configuration in `frontend/next.config.js` has not been changed.
- PostgreSQL, Redis, and the configured model endpoint are available.

### Skill or Memory Changes Do Not Take Effect

The agent loads its system prompt when the backend starts. Save the file, restart the backend, and then create or continue a conversation.

## Roadmap

- [ ] Store passwords with Argon2id or bcrypt
- [ ] Bind authenticated users to server-side request context
- [ ] Add session ownership validation
- [ ] Isolate Memory, Skills, Workspace, and the knowledge base for each user
- [ ] Move Shell and Python execution into restricted containers or isolated workers
- [ ] Add tool policies, timeouts, resource limits, and confirmation workflows
- [ ] Build the system prompt dynamically for each request
- [ ] Add conversation summarization and long-term memory extraction
- [ ] Implement hybrid retrieval, reranking, and source citations
- [ ] Add Docker Compose and database migrations
- [ ] Add unit tests, integration tests, CI/CD, and observability

## Contributing

Issues and pull requests are welcome.

Before contributing:

1. Clearly describe the problem or feature.
2. Do not commit `.env` files, API keys, passwords, or personal memory files.
3. Add security tests for changes involving authentication, file access, or tool execution.
4. Make sure both the frontend and backend can build and start successfully.

---

mini-agent is designed to make an AI agent's memory, skills, tools, and execution process visible, editable, and understandable.
