# AIRA AI

**Autonomous Information Retrieval and Research Assistant**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-WSGI-000000?style=flat-square&logo=flask&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Inference-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL_Mode-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-JWT_HS256-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Streaming](https://img.shields.io/badge/Streaming-SSE-4B5563?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

AIRA AI is a multi-user research platform that performs concurrent web retrieval, local neural passage reranking, and multi-stage answer synthesis, streaming each stage of progress to the client in real time over Server-Sent Events (SSE). Authentication uses stateless JWTs with database-backed revocation, and all persisted data is isolated per user.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Architecture](#architecture)
4. [Research Modes](#research-modes)
5. [Technology Stack](#technology-stack)
6. [Repository Layout](#repository-layout)
7. [Getting Started](#getting-started)
8. [API Reference](#api-reference)
9. [Security Model](#security-model)
10. [Production Deployment Guidance](#production-deployment-guidance)
11. [Operations and Troubleshooting](#operations-and-troubleshooting)
12. [Known Limitations](#known-limitations)
13. [Contributing](#contributing)
14. [License](#license)

---

## Overview

AIRA AI decomposes the research lifecycle into discrete, observable stages instead of relying on a single opaque model call. A query passes through acquisition, preprocessing, semantic reranking, synthesis, streaming, and persistence. Each stage emits its own event, so clients can show accurate progress and users can see how an answer was assembled.

Supported workflows:

- Single-query research in Quick, Normal, or Deep mode
- Context-aware follow-up questions within a session
- Parallel side-by-side comparison of two topics
- Voice-driven query entry through the browser
- Export of results as PDF, Markdown, or a full-history ZIP archive

---

## Features

| Capability | Description |
| :-- | :-- |
| Multi-source retrieval | Concurrent, multi-query web search with extraction of HTML content from authoritative sources. |
| Neural reranking | Local bi-encoder (`sentence-transformers/all-MiniLM-L6-v2`) embeds queries and passages; cosine similarity selects the top-k. |
| Real-time streaming | Stage transitions and partial synthesis frames are delivered over SSE. |
| Follow-up reasoning | Session state is retained so users can explore specific source segments. |
| Comparative analysis | Parallel research pipelines produce a structured comparison of two topics. |
| Voice input | Speech-to-text dictation using the browser-native Web Speech API. |
| Report export | Formatted PDF reports, Markdown documents, and hierarchical ZIP archives. |
| Multi-user isolation | JWT authentication, token blacklisting, and `user_id`-scoped data access. |

---

## Architecture

### System Components

```mermaid
flowchart TD
    Client["Browser Client"]

    subgraph Frontend["Frontend (static/ and templates/)"]
        UI["index.html / login.html"]
        AppJS["app.js: state manager, SSE handler, Web Speech API"]
    end

    subgraph Backend["Backend (Flask WSGI)"]
        Server["server.py: routing and SSE endpoints"]
        Auth["auth.py: JWT, password hashing, blacklist"]
        Agent["research_agent.py: lifecycle, iterative loop, fallbacks"]
        Engine["research_engine.py: scraping, embeddings, reranking"]
        Exporter["exporter.py: PDF, Markdown, sanitisation"]
        DB["database.py: tenant-scoped queries"]
    end

    subgraph Resources["External and Local Resources"]
        Web[("Public web: search and source pages")]
        Model[("all-MiniLM-L6-v2 bi-encoder")]
        SQLite[("SQLite (WAL): users, history, token blacklist")]
    end

    Client --> UI --> AppJS
    AppJS -->|"REST and SSE"| Server
    Server --> Auth
    Server --> Agent
    Server --> Exporter
    Server --> DB
    Agent --> Engine
    Engine -->|"Concurrent queries"| Web
    Engine -->|"Encode and score"| Model
    Auth --> SQLite
    DB --> SQLite
    Exporter --> DB
```

### Research Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant API as Flask Server
    participant Auth as Auth Layer
    participant Agent as Research Agent
    participant Engine as Research Engine
    participant DB as SQLite (WAL)

    User->>API: GET /api/research/stream
    API->>Auth: Validate JWT and check JTI blacklist
    Auth-->>API: Authenticated user_id
    API->>Agent: Start research (query, mode)

    Agent->>Engine: Concurrent multi-query web search
    Engine-->>Agent: Raw HTML payloads
    API--)User: SSE: search stage

    Agent->>Engine: Clean text and chunk into passages
    Engine->>Engine: Embed query and passages
    Engine->>Engine: Cosine-similarity rerank, select top-k
    API--)User: SSE: ranking stage

    Agent->>Agent: Synthesize answer with references
    API--)User: SSE: partial synthesis frames
    Agent->>DB: Persist session scoped to user_id
    API--)User: SSE: completion
```

### Pipeline Stages

| Stage | Responsibility |
| :-- | :-- |
| Acquisition | Executes concurrent multi-query web searches and extracts unstructured HTML from authoritative endpoints. |
| Preprocessing | Removes boilerplate, isolates canonical text, and splits documents into discrete passages. |
| Embedding and reranking | Computes dense vectors with the local bi-encoder and scores passages against the query by cosine similarity. |
| Synthesis | Aggregates top-scoring passages, structures references, and produces an extractive summary. |
| Streaming | Pushes stage transitions and partial frames to the client over SSE. |
| Persistence | Stores sessions, comparisons, and follow-up threads scoped to the authenticated `user_id`. |

---

## Research Modes

| Mode | Intended Use | Behavior |
| :-- | :-- | :-- |
| Quick | Rapid overviews | Prioritizes latency and primary sources. |
| Normal | General research | Balanced depth with passage extraction across diverse domains. |
| Deep | Thorough investigation | High-recall exploration, larger corpora, deeper parsing, and stricter cosine-similarity thresholds. |

---

## Technology Stack

| Layer | Technology | Role |
| :-- | :-- | :-- |
| Language | Python 3.10+ | Application runtime |
| Web framework | Flask (WSGI) | Routing and SSE endpoints |
| Embeddings | sentence-transformers, `all-MiniLM-L6-v2` | Dense passage and query encoding |
| ML runtime | PyTorch (CPU or CUDA) | Encoder inference |
| Database | SQLite, WAL mode | Users, research history, token blacklist |
| Authentication | JWT (HS256), Werkzeug security | Token issuance and PBKDF2-SHA256 password hashing |
| Transport | Server-Sent Events | Live progress and partial answers |
| Frontend | HTML, CSS, JavaScript | Research interface and authentication portal |
| Voice | Web Speech API | Client-side speech-to-text |

---

## Repository Layout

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

---

## Getting Started

### Prerequisites

- Python 3.10 or higher
- A PyTorch build compatible with your hardware (CPU or CUDA-enabled GPU)
- Outbound internet access for web retrieval and the initial model download

### Installation

```bash
git clone https://github.com/harinaathb/AIRA-AI.git
cd AIRA-AI

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Running Locally

```bash
python server.py
```

The application is served at `http://localhost:5000`. On first launch, the `sentence-transformers/all-MiniLM-L6-v2` weights are downloaded and cached locally; subsequent starts are significantly faster.

### Verifying the Installation

1. Open `http://localhost:5000` and register a new account.
2. Submit a query in Quick mode.
3. Confirm that stage updates stream into the interface and that the session appears in your history.

---

## API Reference

All endpoints other than registration and login require a valid, non-revoked JWT.

### Authentication

| Method | Endpoint | Description |
| :-- | :-- | :-- |
| `POST` | `/api/auth/register` | Registers a user with hashed password storage. |
| `POST` | `/api/auth/login` | Validates credentials and returns signed access and refresh JWTs. |
| `POST` | `/api/auth/logout` | Revokes the active token by adding its JTI to the blacklist. |
| `GET` | `/api/auth/me` | Validates the session token and returns the authenticated user. |

### Research and Streaming

| Method | Endpoint | Description |
| :-- | :-- | :-- |
| `GET` | `/api/research/stream` | SSE stream executing the multi-stage research workflow. |
| `GET` | `/api/followup/stream` | SSE stream executing contextual follow-up reasoning. |
| `POST` | `/api/compare` | Parallel pipeline execution for comparative topic analysis. |
| `GET` | `/api/stages` | Returns the enumeration of research progression milestones. |

### History and Export

| Method | Endpoint | Description |
| :-- | :-- | :-- |
| `GET` | `/api/history` | Paginated research history scoped to the caller. |
| `GET` | `/api/history/export-zip` | ZIP archive of all of the caller's session reports. |
| `GET` | `/api/export/pdf/` | Formatted PDF report for a given session. |
| `GET` | `/api/export/markdown/` | Structured Markdown report for a given session. |

---

## Security Model

| Control | Implementation |
| :-- | :-- |
| Token signing | JWTs signed with HMAC-SHA256 (`HS256`) using a persistent secret key. |
| Token revocation | Sign-out stores the token identifier (`jti`) in an indexed blacklist table in `auth.db`; revoked tokens are rejected on subsequent requests. |
| Password storage | PBKDF2 with SHA-256 via Werkzeug security primitives. Plaintext passwords are never stored. |
| Data isolation | All database operations use parameterized queries scoped to the authenticated `user_id`. |

Operational security recommendations:

- Keep the JWT signing key secret, unique per environment, and out of version control.
- Rotate the signing key if exposure is suspected. Rotation invalidates all outstanding tokens.
- Serve the application over HTTPS only.

---

## Production Deployment Guidance

The built-in development server started by `python server.py` is not intended for production traffic. The following practices are recommended for production environments.

**Process model**

- Run the Flask application under a production WSGI server rather than the development server.
- Because each worker loads the embedding model into memory, size worker counts against available RAM.
- Long-lived SSE connections occupy a worker for the duration of a request. Use a worker model that supports concurrent connections (threaded or async workers) and set request timeouts that exceed your longest Deep-mode run.

**Reverse proxy**

- Terminate TLS at a reverse proxy.
- Disable response buffering for the streaming routes (`/api/research/stream`, `/api/followup/stream`), otherwise events are held back and the UI will appear frozen until completion.
- Set proxy read timeouts high enough for long-running streams.

**Data and persistence**

- Store the SQLite database files (including `auth.db`) on durable, persistent storage.
- Schedule regular backups. With WAL mode enabled, use SQLite's online backup mechanism or copy the database together with its WAL and shared-memory files.
- Pre-download the embedding model during image or release build so the first request does not trigger a network fetch.

**Observability**

- Capture application and proxy logs centrally.
- Monitor memory use (model residency), request latency per research mode, and SSE connection counts.

---

## Operations and Troubleshooting

| Symptom | Likely cause | Resolution |
| :-- | :-- | :-- |
| Slow first startup | Embedding model is being downloaded and cached. | Wait for the download to finish; later starts reuse the cache. |
| Model download fails | No outbound access or a proxy restriction. | Verify network and proxy settings, then restart the server. |
| PyTorch installation errors | Build does not match the platform. | Install the correct build from the official PyTorch selector before installing the remaining requirements. |
| Stages appear all at once | A proxy is buffering SSE responses. | Disable buffering on the streaming routes. |
| Voice input unavailable | Browser lacks Web Speech API support or microphone permission. | Use a supported Chromium-based browser and grant microphone access. |
| Port already in use | Another process is bound to port 5000. | Stop the conflicting process or change the port in `server.py`. |
| Unexpected sign-outs | Token revoked, expired, or signing key changed. | Sign in again; confirm the signing key is persistent across restarts. |

---

## Known Limitations

- Answer quality depends on the availability and content of public web sources at query time.
- Synthesis is extractive: it assembles and summarizes retrieved passages rather than generating unsourced content.
- SQLite is well suited to single-node deployments. Horizontal scaling across multiple application nodes would require migrating to a client-server database.
- Voice input depends on browser support for the Web Speech API.

---

## Contributing

Contributions are welcome.

1. Fork the repository and create a feature branch from `main`.
2. Make focused changes with clear commit messages.
3. Verify the application runs locally and that affected flows (authentication, streaming, export) still work.
4. Open a pull request describing the change and its motivation.

Please report bugs and feature requests through the repository's issue tracker.

---

## License

Distributed under the [MIT License](https://opensource.org/licenses/MIT).

Maintained by [harinaathb](https://github.com/harinaathb).
