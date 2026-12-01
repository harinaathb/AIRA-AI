# AIRA AI

**Autonomous Information Retrieval and Research Assistant**

A self-hosted research service that searches the web, ranks what it finds with a neural model running on your own hardware, and streams a sourced answer to the browser as it is built. Each user gets private, persistent research history.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-WSGI-000000?style=flat-square&logo=flask&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CPU%20%7C%20CUDA-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Model](https://img.shields.io/badge/Model-all--MiniLM--L6--v2-FFB000?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-WAL-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-JWT%20HS256-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Transport](https://img.shields.io/badge/Transport-SSE-4B5563?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)

[Overview](#overview) · [Quick Start](#quick-start) · [Architecture](#architecture) · [API](#api-reference) · [Security](#security) · [Deployment](#deployment) · [Troubleshooting](#troubleshooting)

---

## Contents

1. [Overview](#overview)
2. [At a Glance](#at-a-glance)
3. [Quick Start](#quick-start)
4. [How a Query Is Processed](#how-a-query-is-processed)
5. [Architecture](#architecture)
6. [Research Modes](#research-modes)
7. [Capabilities](#capabilities)
8. [Design Decisions](#design-decisions)
9. [API Reference](#api-reference)
10. [Security](#security)
11. [Deployment](#deployment)
12. [Operations](#operations)
13. [Troubleshooting](#troubleshooting)
14. [Performance Notes](#performance-notes)
15. [Limitations](#limitations)
16. [FAQ](#faq)
17. [Repository Guide](#repository-guide)
18. [Development and Contributing](#development-and-contributing)
19. [Reporting Security Issues](#reporting-security-issues)
20. [License](#license)

---

## Overview

Most AI research tools hand back a finished answer and hide how it was produced. AIRA is built around the opposite principle: every stage of the work is separate, observable, and reported to the client as it happens.

| Principle | What it means in practice |
| :-- | :-- |
| **Transparent** | Search, ranking, synthesis, and persistence each emit their own progress event over Server-Sent Events. |
| **Local ranking** | Relevance scoring runs on an embedding model on your own machine. No third-party ranking service is involved. |
| **Sourced** | Answers are assembled from retrieved passages and carry references to where they came from. |
| **Private by construction** | Every stored record is tied to a `user_id`, and every query against stored data is scoped to the authenticated caller. |
| **Resilient** | Fallback pipelines keep a run alive when an individual source fails. |

---

## At a Glance

| | |
| :-- | :-- |
| Language and runtime | Python 3.10 or newer |
| Web layer | Flask (WSGI), development port 5000 |
| Ranking model | `sentence-transformers/all-MiniLM-L6-v2` on PyTorch (CPU or CUDA) |
| Live transport | Server-Sent Events |
| Persistence | SQLite in Write-Ahead Logging mode |
| Authentication | JWT (HS256) with database-backed revocation |
| Password hashing | PBKDF2-SHA256 through Werkzeug |
| Exports | PDF, Markdown, and ZIP archive of full history |
| Voice input | Browser Web Speech API |
| License | MIT |

---

## Quick Start

### Requirements

- Python 3.10 or newer
- A PyTorch build that matches your hardware (CPU or CUDA)
- Outbound internet access for web retrieval and the one-time model download

### Install and run

```bash
git clone https://github.com/harinaathb/AIRA-AI.git
cd AIRA-AI

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
python server.py
```

Open `http://localhost:5000`.

### First-run checklist

1. Wait for the embedding model to download and cache. This happens once, so the first start is noticeably slower than later ones.
2. Register an account on the login page.
3. Submit a query in Quick mode.
4. Confirm stage updates stream into the interface and the finished session appears in your history.
5. Export the session as PDF or Markdown to confirm the export path works.

If all five steps work, the install is healthy.

---

## How a Query Is Processed

Following a single request from start to finish is the fastest way to understand the system.

| Step | Stage | What happens |
| :-: | :-- | :-- |
| 1 | **Authenticate** | The server validates the JWT and checks its identifier against the revocation table. Invalid or revoked tokens are rejected here. |
| 2 | **Plan** | The research agent starts a run and configures its depth from the selected mode. |
| 3 | **Acquire** | Several queries run concurrently and the pages they surface are fetched. The client receives the search-stage event. |
| 4 | **Preprocess** | Boilerplate is stripped, canonical text is isolated, and each document is split into passage-sized chunks. |
| 5 | **Rerank** | The query and every passage are embedded with the local bi-encoder. Cosine similarity selects the top-k passages. |
| 6 | **Synthesize** | Top passages are aggregated into a structured extractive summary with references. Partial frames stream to the client as they are produced. |
| 7 | **Persist** | The completed session is written to SQLite under the caller's `user_id`, ready for follow-ups, comparison, and export. |

If a source fails, times out, or returns unusable content, the agent's fallback pipelines continue the run instead of aborting it.

---

## Architecture

### Components

```mermaid
flowchart TD
    Browser["Browser"]

    subgraph Client["Client (static/, templates/)"]
        Pages["index.html, login.html"]
        AppJS["app.js: state, SSE handling, voice input"]
    end

    subgraph Server["Application (Flask WSGI)"]
        Routes["server.py: routing and SSE endpoints"]
        Auth["auth.py: JWT, hashing, revocation"]
        Agent["research_agent.py: lifecycle and fallbacks"]
        Engine["research_engine.py: scraping, embeddings, reranking"]
        Export["exporter.py: PDF, Markdown, sanitisation"]
        Data["database.py: tenant-scoped queries"]
    end

    subgraph Backing["Backing Resources"]
        Web[("Public web")]
        Model[("all-MiniLM-L6-v2")]
        Store[("SQLite WAL: users, history, blacklist")]
    end

    Browser --> Pages --> AppJS
    AppJS -->|"REST and SSE"| Routes
    Routes --> Auth
    Routes --> Agent
    Routes --> Export
    Routes --> Data
    Agent --> Engine
    Engine -->|"concurrent fetch"| Web
    Engine -->|"encode and score"| Model
    Auth --> Store
    Data --> Store
    Export --> Data
```

### Research request sequence

```mermaid
sequenceDiagram
    autonumber
    actor U as Browser
    participant S as Flask server
    participant A as Auth
    participant G as Research agent
    participant E as Research engine
    participant D as SQLite (WAL)

    U->>S: GET /api/research/stream
    S->>A: Validate JWT, check jti blacklist
    A-->>S: user_id
    S->>G: Start run (query, mode)
    G->>E: Concurrent multi-query search
    E-->>G: HTML payloads
    S--)U: SSE: search stage
    G->>E: Clean, chunk, embed, rerank
    E-->>G: Top-k passages
    S--)U: SSE: ranking stage
    G->>G: Synthesize with references
    S--)U: SSE: partial synthesis frames
    G->>D: Persist session for user_id
    S--)U: SSE: complete
```

### Request flow for authentication and revocation

```mermaid
flowchart LR
    Req["Incoming request"] --> Parse["Parse and verify JWT signature"]
    Parse -->|"invalid or expired"| Reject["Reject"]
    Parse -->|"valid"| Check["Look up jti in blacklist"]
    Check -->|"found"| Reject
    Check -->|"not found"| Allow["Proceed with user_id"]
    Logout["Logout"] --> Write["Insert jti into blacklist"]
```

---

## Research Modes

| Mode | Choose it when | Behavior | Trade-off |
| :-- | :-- | :-- | :-- |
| **Quick** | You need a fast overview. | Prioritizes latency and primary sources. | Lowest latency, narrowest coverage. |
| **Normal** | You want a dependable general answer. | Balanced depth with passage extraction across varied domains. | Moderate latency and coverage. |
| **Deep** | You need thorough, high-recall research. | Larger corpus, deeper parsing, stricter cosine-similarity threshold. | Highest coverage, longest runtime, most memory. |

---

## Capabilities

### Streaming research
Each run reports its stages live, so users see real progress rather than a spinner, and operators can see where time is spent.

### Follow-up reasoning
The follow-up endpoint preserves session context. Users can drill into a specific part of a result without restating the original question.

### Comparative analysis
Two topics are researched in parallel pipelines and presented side by side as a structured comparison.

### Voice input
Queries can be dictated using the browser's built-in speech recognition through the Web Speech API. Audio handling happens in the browser.

### Exports
| Format | Scope |
| :-- | :-- |
| PDF | One formatted report per session |
| Markdown | One structured document per session |
| ZIP | Hierarchical archive of the caller's entire history |

### Per-user history
Paginated history scoped to the signed-in user, persisted across sessions.

---

## Design Decisions

**Staged pipeline instead of a single model call.** Separating acquisition, preprocessing, ranking, and synthesis makes each step inspectable, testable, and replaceable. It also makes honest progress reporting possible.

**Local bi-encoder reranking.** Keyword matching misses passages that are relevant in meaning but not in wording, and hosted rerankers add cost, latency, and a data-sharing dependency. A compact local model gives semantic ranking with predictable latency and no external service.

**Server-Sent Events instead of WebSockets.** Research progress flows in one direction, from server to client. SSE delivers that over ordinary HTTP, works with standard infrastructure, and avoids the connection-management complexity of a full-duplex channel.

**Revocable JWTs.** A pure stateless token cannot be invalidated before it expires, which makes sign-out cosmetic. Recording the `jti` of logged-out tokens in an indexed blacklist table restores real revocation while keeping per-request validation cheap.

**Tenant scoping at the query layer.** Isolation is enforced in the data-access code through parameterized queries filtered by `user_id`, rather than relying on the caller to remember to filter.

**SQLite in WAL mode.** Streaming runs write while other requests read. Write-Ahead Logging allows readers to proceed during a write, and SQLite removes any external database dependency for single-node deployments.

**Extractive synthesis.** Answers are built from retrieved passages, which keeps output grounded in sources and makes every claim traceable.

---

## API Reference

All routes except registration and login require a valid, non-revoked token. Exact parameter names and payload shapes for each route are defined in `server.py`.

### Accounts

| Method | Route | Description |
| :-: | :-- | :-- |
| `POST` | `/api/auth/register` | Creates an account. The password is hashed before storage. |
| `POST` | `/api/auth/login` | Verifies credentials and returns signed access and refresh tokens. |
| `POST` | `/api/auth/logout` | Revokes the active token by recording its `jti` in the blacklist. |
| `GET` | `/api/auth/me` | Validates the session token and returns the authenticated user. |

### Research

| Method | Route | Description |
| :-: | :-- | :-- |
| `GET` | `/api/research/stream` | Runs the multi-stage research workflow and streams progress over SSE. |
| `GET` | `/api/followup/stream` | Runs a context-aware follow-up and streams the reasoning over SSE. |
| `POST` | `/api/compare` | Researches two topics in parallel and returns a structured comparison. |
| `GET` | `/api/stages` | Returns the enumeration of research progression milestones. |

### History and exports

| Method | Route | Description |
| :-: | :-- | :-- |
| `GET` | `/api/history` | Returns paginated research history for the caller. |
| `GET` | `/api/history/export-zip` | Returns a ZIP archive of every session report for the caller. |
| `GET` | `/api/export/pdf/` | Returns a formatted PDF report for a session. |
| `GET` | `/api/export/markdown/` | Returns a structured Markdown report for a session. |

### Conventions

- Streaming routes respond with `text/event-stream` and remain open for the duration of a run.
- Non-streaming routes exchange JSON, except export routes, which return files.
- Authentication failures, including revoked tokens, are rejected before any research work begins.

---

## Security

### Controls

| Concern | Control |
| :-- | :-- |
| Token forgery | JWTs are signed with HMAC-SHA256 (`HS256`) using a persistent secret key. |
| Stolen or leaked session token | Logout stores the token's `jti` in an indexed blacklist table in `auth.db`. Revoked tokens are rejected on later requests. |
| Credential exposure | Passwords are stored only as PBKDF2-SHA256 hashes through Werkzeug security primitives. |
| Cross-user data access | All database operations use parameterized queries scoped to the authenticated `user_id`. |
| SQL injection | Parameterized queries throughout the data layer. |

### Operator responsibilities

- Keep the signing key secret, unique per environment, and out of version control.
- Treat a suspected key leak as an incident. Rotating the key invalidates every outstanding token.
- Serve the application over HTTPS only.
- Restrict filesystem permissions on the SQLite files, including `auth.db`.
- Keep dependencies updated and review them for known vulnerabilities on a regular schedule.
- Remember that the service fetches arbitrary public web pages on behalf of users. Run it with network egress appropriate to your environment, and avoid placing it on a network segment with access to internal services you would not want it to reach.

---

## Deployment

The command `python server.py` starts a development server and is not intended for production traffic.

### Production checklist

| Area | Recommendation |
| :-- | :-- |
| **WSGI server** | Run under a production WSGI server rather than the built-in one. |
| **Workers** | Each worker loads the embedding model, so size worker count against available memory. |
| **Concurrency model** | SSE requests stay open for the whole run. Use threaded or async workers rather than one-request-at-a-time workers. |
| **Timeouts** | Set worker and proxy timeouts above your longest Deep-mode run. |
| **TLS** | Terminate TLS at a reverse proxy. |
| **Proxy buffering** | Disable response buffering on streaming routes, or events arrive in one lump at the end. |
| **Storage** | Keep SQLite files, including `auth.db`, on durable persistent storage. |
| **Backups** | Back up on a schedule. With WAL mode, include the WAL and shared-memory files, or use SQLite's online backup. |
| **Model cache** | Pre-download the embedding model at build time so no request waits on a network fetch. |
| **Single node** | SQLite is a single-node store. Do not run multiple application nodes against one database file on a network filesystem. |

### Example: Gunicorn

This assumes the Flask application object in `server.py` is named `app`. Adjust the import path if yours differs.

```bash
pip install gunicorn

gunicorn server:app \
  --workers 2 \
  --threads 8 \
  --worker-class gthread \
  --timeout 600 \
  --bind 0.0.0.0:5000
```

Keep `--workers` low, since every worker holds its own copy of the model in memory. Increase `--threads` to serve more concurrent streams per worker.

### Example: Nginx reverse proxy

```nginx
server {
    listen 443 ssl;
    server_name your.domain.example;

    # ssl_certificate and ssl_certificate_key configured here

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location ~ ^/api/(research|followup)/stream {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 600s;
        add_header X-Accel-Buffering no;
    }
}
```

### Example: Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Pre-download the embedding model so the first request is not delayed
RUN python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')"

COPY . .

EXPOSE 5000
CMD ["gunicorn", "server:app", "--workers", "2", "--threads", "8", "--worker-class", "gthread", "--timeout", "600", "--bind", "0.0.0.0:5000"]
```

Mount a volume for the SQLite files so data survives container restarts.

---

## Operations

### What to monitor

| Signal | Why it matters |
| :-- | :-- |
| Memory per worker | The embedding model stays resident. Growth indicates a leak or too many workers. |
| Latency per research mode | Deep runs take longest. A shift in Quick latency usually points to network or source problems. |
| Open SSE connections | Shows concurrent load and whether workers are saturated. |
| Authentication failure rate | A spike can indicate revoked-token reuse or a signing-key mismatch. |
| Database file size | WAL files can grow under sustained writes. |

### Routine tasks

- Back up the database on a schedule and test restores.
- Periodically prune old sessions according to your retention policy.
- Review logs for repeated source failures that may indicate blocked or changed sites.
- Update dependencies and re-run the first-run checklist after each upgrade.

---

## Troubleshooting

| Symptom | Likely cause | Resolution |
| :-- | :-- | :-- |
| Results appear all at once instead of streaming | A proxy is buffering the event stream. | Disable buffering on the streaming routes. |
| Very slow first start | The embedding model is downloading. | Wait for it to finish. Later starts reuse the cache. |
| Model download fails | No outbound access or a restrictive proxy. | Fix network or proxy settings and restart. |
| PyTorch installation errors | The build does not match the platform. | Install the right build from the official PyTorch selector, then the remaining requirements. |
| Voice input does nothing | Unsupported browser or no microphone permission. | Use a Chromium-based browser and grant microphone access. |
| Repeated unexpected sign-outs | Token expired or revoked, or the signing key changed between restarts. | Sign in again and ensure the key persists across restarts. |
| Streams cut off mid-run | A proxy or worker timeout is shorter than the run. | Raise timeouts above the longest Deep-mode run. |
| Out-of-memory kills | Too many workers each holding the model. | Reduce worker count and use threads for concurrency. |
| Port 5000 already in use | Another process holds the port. | Stop it, or change the port in `server.py`. |
| `database is locked` errors | Heavy concurrent writes, or the database is on a network filesystem. | Keep the database on local storage and reduce write contention. |

---

## Performance Notes

- **First request cost.** Model loading is the largest one-time cost. Pre-download and warm the model at startup in production.
- **Mode selection.** Latency and memory grow from Quick to Normal to Deep because larger corpora mean more passages to embed and rank.
- **Hardware.** A CUDA-capable GPU speeds up embedding, which matters most in Deep mode. CPU is sufficient for light use.
- **Concurrency.** Prefer threads over additional worker processes, since every extra process duplicates the model in memory.
- **Network.** Retrieval time is dominated by remote source response times, so network quality directly affects end-to-end latency.

---

## Limitations

- Answer quality depends on what the public web offers at the moment of the query.
- Synthesis is extractive. The system assembles and summarizes retrieved passages and does not write from outside its sources.
- SQLite suits a single node. Scaling across multiple application nodes would require migrating to a client-server database.
- Voice input depends on browser support for the Web Speech API.
- Some sites block automated retrieval, which can reduce coverage for certain topics.

---

## FAQ

**Does my data leave my machine?**
Queries are sent to the public web to retrieve sources, and pages are fetched from those sources. Ranking and synthesis run locally, and stored history stays in your own SQLite database.

**Do I need a GPU?**
No. CPU works. A GPU makes embedding faster, mainly in Deep mode.

**Can I use a different embedding model?**
The ranking model is defined in `research_engine.py`. Swapping it requires changing that code and confirming the new model's output works with the similarity scoring.

**Can multiple people use one instance?**
Yes. Accounts are separate, and each user's history is isolated by `user_id`.

**What happens when I log out?**
Your token's identifier is added to the blacklist, so it stops working immediately even if it has not yet expired.

**Can I run it behind a corporate proxy?**
Yes, provided the server can reach the public web and download the embedding model once. Configure outbound proxy settings for the Python environment as your network requires.

---

## Repository Guide

```
AIRA-AI/
|-- auth.py              # Authentication, password hashing, JWT governance
|-- database.py          # Schemas, migrations, tenant-scoped query execution
|-- exporter.py          # PDF generation, Markdown serialisation, character sanitisation
|-- research_agent.py    # Agent lifecycle, iterative loop, fallback pipelines
|-- research_engine.py   # Web scraping, sentence-transformer embeddings, reranking
|-- server.py            # Flask WSGI application, routing layer, SSE endpoints
|-- requirements.txt     # Python dependencies
|-- static/
|   |-- app.js           # Client logic, state manager, SSE handler
|   |-- style.css        # Responsive design system, tokens, themes
|   +-- aira_icon.jpg    # Branding asset
+-- templates/
    |-- index.html       # Primary research interface
    +-- login.html       # Sign-in and registration portal
```

| File | Owns |
| :-- | :-- |
| `server.py` | HTTP routing, SSE endpoints, wiring |
| `research_agent.py` | Research lifecycle, orchestration, fallback behavior |
| `research_engine.py` | Scraping, passage extraction, embeddings, reranking |
| `auth.py` | Password hashing, JWT issuance and validation, revocation |
| `database.py` | Schemas, migrations, tenant-scoped queries |
| `exporter.py` | PDF and Markdown rendering, character sanitisation |

Suggested reading order for new contributors: `server.py`, then `research_agent.py`, then `research_engine.py`.

---

## Development and Contributing

### Workflow

1. Fork the repository and create a branch from `main`.
2. Set up a virtual environment and install dependencies as described in [Quick Start](#quick-start).
3. Make focused changes with clear commit messages.
4. Exercise every flow you touched: sign-in and sign-out, streaming in each mode, follow-ups, comparison, and exports.
5. Open a pull request describing what changed and why.

### Pull request expectations

- One logical change per pull request.
- No secrets, keys, or database files committed.
- Changes to authentication, revocation, or data access must preserve tenant isolation and be called out explicitly in the description.
- Update this README when behavior, routes, or setup steps change.

### Reporting bugs and requesting features

Use the repository issue tracker. For bugs, include your Python version, operating system, CPU or GPU, the research mode used, and the relevant log output.

---

## Reporting Security Issues

Do not open a public issue for a suspected vulnerability. Contact the maintainer privately through the contact options on the [maintainer's GitHub profile](https://github.com/harinaathb) and include a description, reproduction steps, and potential impact. Allow reasonable time for a fix before any public disclosure.

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).

Maintained by [harinaathb](https://github.com/harinaathb).
