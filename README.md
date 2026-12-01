# AIRA AI

> Ask a question. Watch the system search, read, rank, and answer, one stage at a time.

AIRA AI (Autonomous Information Retrieval and Research Assistant) is a self-hosted research service. It searches the web, pulls the relevant passages out of what it finds, ranks them with a neural model running on your own machine, and streams a sourced answer to your browser while it works. Every account gets private, persistent research history.

Python 3.10+ · Flask · sentence-transformers · SQLite (WAL) · JWT · Server-Sent Events · MIT License

---

## The problem it solves

Most AI research tools return a finished answer with no visibility into how it was produced. AIRA takes the opposite approach:

- **Transparent.** Each stage of the pipeline reports its progress live, so you can see where time is being spent.
- **Local ranking.** Relevance scoring runs on a local embedding model, with no third-party ranking service in the loop.
- **Sourced.** Answers are assembled from retrieved passages and carry references back to their sources.
- **Private.** Research history is scoped to the signed-in user at the query level.

---

## Fact sheet

| | |
| :-- | :-- |
| **Runtime** | Python 3.10 or newer |
| **Server** | Flask (WSGI), default port 5000 |
| **Ranking model** | `sentence-transformers/all-MiniLM-L6-v2`, run locally on CPU or CUDA |
| **Transport** | Server-Sent Events for live progress and partial answers |
| **Storage** | SQLite in Write-Ahead Logging mode |
| **Auth** | JWT signed with HS256, with database-backed revocation |
| **Password hashing** | PBKDF2-SHA256 via Werkzeug |
| **Exports** | PDF, Markdown, ZIP archive of full history |
| **Client** | Browser UI with voice dictation via the Web Speech API |
| **License** | MIT |

---

## What happens when you ask a question

Following one query from start to finish is the quickest way to understand the system.

**1. The request is authenticated.**
The server validates your JWT and checks its identifier against the revocation table. Revoked or invalid tokens stop here.

**2. The agent starts a research run.**
`research_agent.py` takes over and chooses how aggressive to be based on the mode you picked (Quick, Normal, or Deep).

**3. The web is searched in parallel.**
`research_engine.py` fires several queries concurrently and fetches the pages they surface. The client is told the search stage has begun.

**4. Pages become passages.**
Boilerplate is stripped, canonical text is isolated, and each document is split into passage-sized chunks.

**5. Passages are ranked by meaning, not keywords.**
The query and every passage are embedded with the local bi-encoder, and cosine similarity decides which passages are most relevant. Deep mode applies a stricter similarity threshold than Quick.

**6. The answer is assembled.**
The top passages are combined into a structured extractive summary with references. Partial frames stream to the browser as they are produced.

**7. The session is saved.**
The finished run is written to SQLite under your `user_id`, ready for follow-ups, comparison, or export.

If a source fails along the way, the agent's fallback pipelines keep the run going instead of aborting it.

---

## Choosing a mode

| Mode | Choose it when | Trade-off |
| :-- | :-- | :-- |
| **Quick** | You want a fast overview from primary sources. | Lowest latency, least coverage. |
| **Normal** | You want a dependable general answer. | Balanced depth across varied domains. |
| **Deep** | You need thorough coverage and can wait. | Largest corpus, deepest parsing, strictest relevance threshold, longest runtime. |

---

## Beyond a single answer

**Follow-ups.** The follow-up endpoint keeps the context of the session, so you can ask about a specific part of a result without restating everything.

**Comparisons.** Give it two topics and it runs two research pipelines in parallel, then presents the results side by side in a structured comparison.

**Voice.** Dictate queries using your browser's built-in speech recognition. Audio handling happens in the browser through the Web Speech API.

**Exports.** Download a single session as PDF or Markdown, or pull your entire history as one ZIP archive organized by session.

---

## Run it

```bash
git clone https://github.com/harinaathb/AIRA-AI.git
cd AIRA-AI

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
python server.py
```

Open `http://localhost:5000`, register an account, and submit a query.

Two things to know before the first run:

- **The first launch downloads the embedding model** and caches it locally. Expect a noticeable delay once; later starts are fast.
- **Install the PyTorch build that matches your hardware** (CPU or CUDA) if the default from `requirements.txt` does not suit your machine.

---

## Endpoints

Everything except registration and login requires a valid, non-revoked token. Query parameters and payload shapes for each route are defined in `server.py`.

### Accounts

| Route | Purpose |
| :-- | :-- |
| `POST /api/auth/register` | Create an account. The password is hashed before storage. |
| `POST /api/auth/login` | Verify credentials and receive access and refresh tokens. |
| `POST /api/auth/logout` | Revoke the current token by recording its identifier in the blacklist. |
| `GET /api/auth/me` | Return the user behind the current session token. |

### Research

| Route | Purpose |
| :-- | :-- |
| `GET /api/research/stream` | Run the full research workflow and stream its stages over SSE. |
| `GET /api/followup/stream` | Ask a context-aware follow-up and stream the reasoning over SSE. |
| `POST /api/compare` | Research two topics in parallel and return a structured comparison. |
| `GET /api/stages` | List the research progression milestones the client can expect. |

### History and exports

| Route | Purpose |
| :-- | :-- |
| `GET /api/history` | Page through your past research sessions. |
| `GET /api/history/export-zip` | Download every session report as one ZIP archive. |
| `GET /api/export/pdf/` | Download a formatted PDF report for a session. |
| `GET /api/export/markdown/` | Download a Markdown report for a session. |

---

## Codebase guide

| File | Owns |
| :-- | :-- |
| `server.py` | HTTP routing, SSE endpoints, wiring everything together |
| `research_agent.py` | The research lifecycle: iteration, orchestration, fallback behavior |
| `research_engine.py` | Scraping, passage extraction, embeddings, reranking |
| `auth.py` | Password hashing, JWT issuance and validation, revocation |
| `database.py` | Schemas, migrations, tenant-scoped queries |
| `exporter.py` | PDF and Markdown rendering, character sanitisation |
| `static/app.js` | Client state, SSE handling, voice input |
| `static/style.css` | Design tokens, responsive layout, themes |
| `templates/index.html` | The research interface |
| `templates/login.html` | Sign-in and registration |

A useful reading order for new contributors: `server.py`, then `research_agent.py`, then `research_engine.py`.

---

## Threat model

| Risk | Mitigation |
| :-- | :-- |
| Stolen or leaked session token | Logout blacklists the token's `jti`; revoked tokens are rejected on later requests. |
| Database exposure | Passwords are stored only as PBKDF2-SHA256 hashes. |
| One user reading another's research | All queries are parameterized and scoped to the authenticated `user_id`. |
| SQL injection | Parameterized queries throughout the data layer. |
| Forged tokens | Tokens are signed with HS256 using a persistent secret key. |

Your responsibilities as an operator:

- Keep the signing key secret, unique per environment, and out of version control.
- Treat a suspected key leak as an incident: rotate the key, which invalidates every outstanding token.
- Serve the app over HTTPS only.
- Protect the SQLite files, including `auth.db`, with appropriate filesystem permissions.

---

## Deploying for real use

The command `python server.py` starts a development server. For production:

1. **Use a production WSGI server** instead of the built-in one. Each worker loads the embedding model, so size your worker count against available memory.
2. **Pick a worker type that handles long-lived connections.** SSE requests stay open for the full length of a run, so threaded or async workers are a better fit than one-request-at-a-time workers.
3. **Put a reverse proxy in front** to terminate TLS. Turn off response buffering for `/api/research/stream` and `/api/followup/stream`, or events will arrive in one lump at the end. Raise read timeouts above your longest Deep-mode run.
4. **Persist the database directory** on durable storage and back it up on a schedule. With WAL mode, back up the database together with its WAL and shared-memory files, or use SQLite's online backup.
5. **Bake the embedding model into your build** so the first request never waits on a download.
6. **Watch memory, per-mode latency, and open SSE connections.** These are the metrics that tell you when to scale.

---

## When something goes wrong

**The page loads but results appear all at once.**
A proxy is buffering the event stream. Disable buffering on the streaming routes.

**The first start takes a long time.**
The embedding model is downloading. This only happens once.

**The model download fails.**
Check outbound network access and proxy settings, then restart.

**PyTorch fails to install.**
Install the build matching your OS and hardware from the official PyTorch instructions, then install the remaining requirements.

**Voice input does nothing.**
Use a Chromium-based browser and grant microphone permission. Support for the Web Speech API varies by browser.

**You keep getting signed out.**
The token may have expired or been revoked, or the signing key may have changed between restarts. Make sure the key persists.

**Port 5000 is taken.**
Stop the other process or change the port in `server.py`.

---

## Boundaries

Being clear about what AIRA is not helps you decide whether it fits:

- Answer quality depends on what the public web offers at the moment you ask.
- Synthesis is extractive. The system assembles and summarizes retrieved passages and does not write from outside its sources.
- SQLite suits a single node. Running multiple application nodes would require moving to a client-server database.
- Voice input requires browser support.

---

## Contributing

1. Fork the repository and branch from `main`.
2. Keep changes focused, with clear commit messages.
3. Run the app locally and exercise the flows you touched: sign-in, streaming, and export in particular.
4. Open a pull request explaining what changed and why.

Bugs and feature requests belong in the issue tracker.

---

## License

MIT. See the [license text](https://opensource.org/licenses/MIT).

Maintained by [harinaathb](https://github.com/harinaathb).
