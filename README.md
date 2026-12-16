# Agentic Workflow

A visual workflow builder for composing logic and AI tasks into versioned graphs. Build a workflow in the browser, queue a run, and inspect each node's output and logs as the worker executes it.

## What you can build

- **Visual workflows** with manual triggers, conditional branches, and output nodes.
- **AI pipelines** for generation, classification, summarization, and structured extraction through OpenRouter.
- **Repeatable runs** against immutable workflow versions, with execution history, cancellation, and per-node logs.
- **Usage tracking** for model, token counts, latency, and provider-reported cost when available.

## Architecture

~~~mermaid
flowchart LR
    UI["React + React Flow"] --> API["Express REST API"]
    API --> DB[("PostgreSQL / Prisma")]
    API --> Q[("Redis / BullMQ")]
    Q --> W["Workflow worker"]
    W --> DB
    W --> AI["FastAPI inference service"]
    AI --> OR["OpenRouter"]
~~~

The API validates the graph, records a pending execution, and queues the run. The worker follows graph dependencies, runs independent nodes with bounded concurrency, and persists results as nodes finish. Conditional nodes select the next branch. On retry, the worker can reuse completed node results. Clients can provide an idempotency key when requesting a run.

## Run locally

**Prerequisites:** Git and Docker with the Compose plugin. Start Docker before running the stack.

~~~powershell
git clone https://github.com/messuuu/agentic-workflow-project.git
cd agentic-workflow-project
Copy-Item .env.example .env
~~~

On macOS or Linux, use `cp .env.example .env`. The sample values are for local development. Set `AI_ENGINE_API_KEY` to a long random value shared by the worker and AI engine. For live AI nodes, also set `OPENROUTER_API_KEY` and `OPENROUTER_DEFAULT_MODEL` in `.env`. Keep that file out of Git.

~~~sh
docker compose up --build
~~~

1. Open the editor at [localhost:5173](http://localhost:5173) and register a local account.
2. Create a workflow with a **Manual Trigger** connected to **Log Output**.
3. Save and run it with a JSON input such as `{"message":"hello workflow"}`. Inspect the resulting node output. This first run requires no provider key.

Compose applies database migrations before starting the API. If startup stalls, inspect `docker compose ps` and `docker compose logs backend backend-migrate worker ai-engine`. API liveness and dependency readiness are available at [port 3000 /health](http://localhost:3000/health) and [port 3000 /ready](http://localhost:3000/ready).

## API at a glance

| Method and path | Purpose |
| --- | --- |
| `POST /api/v1/auth/login` | Start an authenticated session |
| `POST /api/v1/workflows` | Create a workflow |
| `POST /api/v1/workflows/:id/versions` | Save a graph version |
| `POST /api/v1/workflows/:id/validate` | Validate a graph and return its execution order |
| `POST /api/v1/workflows/:id/execute` | Queue the latest saved version and return `202 Accepted` |
| `GET /api/v1/executions/:id` | Inspect a run and its node results |
| `GET /api/v1/executions/:id/logs` | Read execution logs |
| `POST /api/v1/executions/:id/cancel` | Request run cancellation |

## Development reference

| Directory | Responsibility |
| --- | --- |
| `frontend/` | React editor, authentication screens, and execution views |
| `backend/` | Express API, Prisma migrations, graph scheduler, and BullMQ worker |
| `ai-engine/` | FastAPI inference endpoints, versioned prompts, and provider integration |
| `docs/` | API, storage, workflow, and AI service documentation |

Existing checks include `npm ci && npm test` from `backend/`, `npm ci && npm run build` from `frontend/`, and `uv run --extra dev pytest` from `ai-engine/` with Python 3.12 and uv available.

- [API specification](docs/api-spec.md)
- [Database schema](docs/database-schema.md)
- [Workflow engine](docs/workflow-engine.md)
- [AI engine setup and examples](docs/ai-engine.md)
- [Implementation and verification history](PROJECT_STATUS.md)

The HTTP integration node is listed in the registry but has no working executor yet. Live OpenRouter behavior depends on the configured model and account. Queue delivery is at least once, so future nodes that cause external side effects should use stable idempotency keys.

Earlier project history is preserved from [Partha-png/agentic-workflow](https://github.com/Partha-png/agentic-workflow).
