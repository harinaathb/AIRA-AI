# AIRA AI

**Autonomous Information Retrieval and Research Assistant**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

AIRA AI is a research agent that searches the web, ranks the results by meaning using a local neural model, and streams a sourced answer to your browser as it works. It supports follow-up questions, side-by-side topic comparison, voice input, and secure multi-user accounts.

## Features

- **Multi-source web search:** runs several queries concurrently and extracts text from the pages it finds.
- **Semantic reranking:** embeds passages with `sentence-transformers/all-MiniLM-L6-v2` and ranks them by cosine similarity to your question.
- **Live streaming:** progress and partial answers are sent to the browser using Server-Sent Events (SSE).
- **Three research modes:** Quick, Normal, and Deep.
- **Follow-up questions:** continue a session without restating the original question.
- **Topic comparison:** research two topics in parallel and view the results side by side.
- **Voice input:** dictate queries using the browser's Web Speech API.
- **Exports:** download results as PDF, Markdown, or a ZIP of your full history.
- **Secure accounts:** JWT authentication with token revocation on logout, and per-user data isolation.

## How It Works

```mermaid
flowchart LR
    Q["Query"] --> S["Web search"]
    S --> C["Clean and chunk text"]
    C --> R["Embed and rerank"]
    R --> Y["Synthesize answer"]
    Y --> T["Stream to browser (SSE)"]
    Y --> D[("Save to SQLite")]
```

1. **Search:** multiple queries run concurrently and pages are fetched.
2. **Clean:** boilerplate is removed and the text is split into passages.
3. **Rerank:** the query and passages are embedded and scored by cosine similarity.
4. **Synthesize:** the top passages are combined into an answer with references.
5. **Stream and save:** each stage is streamed live, and the finished session is stored under your account.

## Research Modes

| Mode   | Description                                                          |
| ------ | -------------------------------------------------------------------- |
| Quick  | Fast overview that prioritizes speed and primary sources.            |
| Normal | Balanced depth across a variety of web sources.                      |
| Deep   | Broader search, deeper parsing, and stricter relevance thresholds.   |

## Tech Stack

| Area           | Technology                                   |
| -------------- | -------------------------------------------- |
| Backend        | Python, Flask                                |
| Embeddings     | sentence-transformers, PyTorch               |
| Database       | SQLite (WAL mode)                            |
| Authentication | JWT (HS256), Werkzeug PBKDF2-SHA256 hashing  |
| Streaming      | Server-Sent Events                           |
| Frontend       | HTML, CSS, JavaScript, Web Speech API        |

## Project Structure

```
AIRA-AI/
|-- auth.py              # Authentication, password hashing, JWT handling
|-- database.py          # Database schemas and user-scoped queries
|-- exporter.py          # PDF and Markdown export
|-- research_agent.py    # Research workflow and fallback logic
|-- research_engine.py   # Web scraping, embeddings, reranking
|-- server.py            # Flask app, routes, SSE endpoints
|-- requirements.txt     # Python dependencies
|-- static/
|   |-- app.js           # Client logic and SSE handling
|   |-- style.css        # Styling and themes
|   +-- aira_icon.jpg    # App icon
+-- templates/
    |-- index.html       # Main research interface
    +-- login.html       # Sign in and registration
```

## Getting Started

### Prerequisites

- Python 3.10 or higher
- A PyTorch build compatible with your hardware (CPU or CUDA)
- Internet access for web search and the first-time model download

### Installation

```bash
git clone https://github.com/harinaathb/AIRA-AI.git
cd AIRA-AI

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Run

```bash
python server.py
```

Open **http://localhost:5000**, create an account, and start researching.

> The first launch downloads and caches the embedding model, so it takes longer than later runs.

## API Reference

### Authentication

| Method | Endpoint             | Description                                        |
| ------ | -------------------- | -------------------------------------------------- |
| POST   | `/api/auth/register` | Create an account                                  |
| POST   | `/api/auth/login`    | Sign in and receive access and refresh tokens      |
| POST   | `/api/auth/logout`   | Sign out and revoke the current token              |
| GET    | `/api/auth/me`       | Get the currently signed-in user                   |

### Research

| Method | Endpoint               | Description                                     |
| ------ | ---------------------- | ----------------------------------------------- |
| GET    | `/api/research/stream` | Run a research query and stream progress (SSE)  |
| GET    | `/api/followup/stream` | Ask a follow-up question and stream the answer  |
| POST   | `/api/compare`         | Compare two topics side by side                 |
| GET    | `/api/stages`          | List the research stages                        |

### History and Export

| Method | Endpoint                  | Description                              |
| ------ | ------------------------- | ---------------------------------------- |
| GET    | `/api/history`            | Get your research history                |
| GET    | `/api/history/export-zip` | Download all sessions as a ZIP archive   |
| GET    | `/api/export/pdf/`        | Export a session as PDF                  |
| GET    | `/api/export/markdown/`   | Export a session as Markdown             |

All endpoints except register and login require authentication.

## Security

- Tokens are signed with HMAC-SHA256 (HS256).
- On logout, the token's `jti` is stored in a blacklist table so it can no longer be used.
- Passwords are hashed with PBKDF2-SHA256 and never stored in plain text.
- All database queries are parameterized and scoped to the signed-in user's `user_id`.

## Troubleshooting

| Problem                    | Solution                                                                      |
| -------------------------- | ----------------------------------------------------------------------------- |
| First start is slow        | The embedding model is downloading. This only happens once.                   |
| Model download fails       | Check your internet connection or proxy settings, then restart the server.    |
| PyTorch install fails      | Install the build that matches your system from the official PyTorch site.    |
| Voice input does not work  | Use a Chromium-based browser and allow microphone access.                     |
| Port 5000 is in use        | Stop the other process or change the port in `server.py`.                     |

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
