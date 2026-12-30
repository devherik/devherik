# Herik Colares

Software engineer based in Minas Gerais, Brazil. B.S. in Computer Science (2026).

I build backend systems and desktop tools in Go and Python, work with AI agent harnesses and MCP servers, and care about how the frontend looks and behaves once the API works. Currently building at [Olive Labs](https://olivelabs.cloud).

[dev.herik@gmail.com](mailto:dev.herik@gmail.com) · [LinkedIn](https://www.linkedin.com/in/herik-colares) · [Olive Labs](https://olivelabs.cloud)

---

## Selected Work

- **[Folior](https://folior.io)** — A quiet, AI-free writing desk for fiction writers in Portuguese. Built around human authorship, local encryption, sentence-rhythm metrics, and character/place notes anchored directly to the manuscript. No AI reads or writes inside the text.
- **[jun](https://github.com/devherik/jun)** — Local-first desktop AI agent harness split into a Go sidecar daemon (`jun-daemon`) and a Flutter desktop client talking over loopback gRPC. Owns the ReAct loop, Gemini and Ollama calls, MCP server lifecycles, human-in-the-loop approvals, and SQLite FTS5 retrieval.
- **[go-agent-test](https://github.com/devherik/go-agent-test)** — Native Go agent implementation using the Google GenAI SDK, structured around Clean Architecture, dependency inversion, and TDD with mocked infrastructure adapters.
- **[frontend-react-showcase](https://github.com/devherik/frontend-react-showcase)** — React SPA demonstrating dual authentication (credentials and Microsoft SSO via MSAL), backend-validated sessions, hydration on reload, and route guards.
- **[data-ingest-microsservice](https://github.com/devherik/data-ingest-microsservice)** — Python data ingestion and routing microservice with flexible JSON payloads, metadata enrichment, and Clean Architecture boundaries.
- **[leet-code-go](https://github.com/devherik/leet-code-go)** — Ongoing workbench for algorithms, Go/Python concurrency primitives (`sync.RWMutex`, `WaitGroup`, `asyncio.Lock`), and design patterns.

---

## How I Build

- **Plan first, ship in small steps.** When working with AI agents, I run a gated loop: plan, step list, test-first implementation, and human review before moving on. Target ≤ 200 changed lines per step; out-of-scope discoveries go to a parking lot instead of sneaking into the diff.
- **Clear boundaries, simple defaults.** Clean and Hexagonal Architecture keep domain rules decoupled from frameworks and LLM SDKs. I default to no-ORM repositories, validate at system boundaries with Zod or Pydantic, and only add an interface when it earns its place.
- **Deterministic systems around non-deterministic models.** Models drift and fail; the software around them shouldn't. I rely on structured outputs, explicit tool guardrails, approval gates, token budgets, and audit logs—including HTTP-based FastMCP servers with Entra ID (OAuth2) and MariaDB-backed access checks.
- **Interfaces deserve care too.** A screen is more than a JSON dump. I keep presentation separate from domain logic, account for empty, loading, error, and edge states instead of only the happy path, and favor restrained typography over generic UI templates.

---

## Stack

| Area | Tools |
|---|---|
| Backend | Go (Gin, GenAI SDK), Python (FastAPI, FastMCP) |
| Frontend & Desktop | React, TypeScript, Zustand, Zod, Flutter (Dart) |
| AI & Retrieval | MCP, Agno, agent loops & guardrails, RAG, PgVector, ChromaDB, SQLite FTS5 |
| Data | PostgreSQL, SQL Server (`pyodbc`, raw SQL), MariaDB, SQLite |
| Infra & Auth | Docker, Docker Compose, Nginx, Linux (Ubuntu, Fedora), Entra ID (OAuth2) |
| Spoken Languages | Portuguese (native), English (fluent) |

---

Open to conversations about backend architecture, AI product engineering, and developer tools. Reach me at [dev.herik@gmail.com](mailto:dev.herik@gmail.com).
