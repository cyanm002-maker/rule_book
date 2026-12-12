# RegLens: Ask RBI/SEBI Regulations, Get Answers With Proof

> A Retrieval-Augmented Generation (RAG) assistant that answers plain-English questions about RBI and SEBI regulations and **cites the exact document and page** for every answer.

![status](https://img.shields.io/badge/status-in%20development-yellow)
![python](https://img.shields.io/badge/python-3.11-blue)
![fastapi](https://img.shields.io/badge/backend-FastAPI-009688)
![next](https://img.shields.io/badge/frontend-Next.js-black)
![docker](https://img.shields.io/badge/deploy-Docker-2496ED)

**Live demo:** `https://your-app-link-here`  |  **Demo video:** `https://your-video-link-here`

> ⚠️ **Disclaimer:** RegLens is a search-and-explain tool over public documents. It does **not** provide legal or financial advice. Always verify answers against the cited source document.

---

## Table of Contents

1. [What problem does this solve?](#1-what-problem-does-this-solve)
2. [What does RegLens do?](#2-what-does-reglens-do)
3. [Why RAG and not just ChatGPT?](#3-why-rag-and-not-just-chatgpt)
4. [System architecture](#4-system-architecture)
5. [How it works, step by step](#5-how-it-works-step-by-step)
6. [Evaluation](#6-evaluation)
7. [Tech stack](#7-tech-stack)
8. [Repository structure](#8-repository-structure)
9. [API contract](#9-api-contract)
10. [Database schema](#10-database-schema)
11. [Getting started (local)](#11-getting-started-local)
12. [Deployment](#12-deployment)
13. [Team and responsibilities](#13-team-and-responsibilities)
14. [Roadmap](#14-roadmap)
15. [Limitations](#15-limitations)

---

## 1. What problem does this solve?

Financial regulations are published as long, dense PDFs: RBI circulars, master directions, SEBI regulations. A small business owner, fintech startup, bank employee, or student who asks *"What is the RBI's rule on digital lending recovery agents?"* has to search through dozens of documents and read legalese to find one answer.

## 2. What does RegLens do?

A user types a question in plain English. The system:

1. **Finds** the most relevant passages across all indexed regulatory documents.
2. **Writes** a clear answer based *only* on those passages.
3. **Shows citations** (document name, page number, source text) so the user can verify it.

In finance and law, an answer without a source is useless, and a wrong answer is dangerous. Citations are the core feature of this product.

### Key features

- Hybrid retrieval (semantic vector search + BM25 keyword search)
- Cross-encoder reranking for precision
- Grounded generation with a strict "answer only from context" policy
- Citation panel that highlights the source text and page
- Login, chat history, and thumbs up/down feedback
- Document upload endpoint for adding new circulars
- A reproducible evaluation harness (recall@5, faithfulness, latency, cost)

## 3. Why RAG and not just ChatGPT?

A plain LLM can hallucinate. It may invent a circular number or quote a rule that doesn't exist. RegLens retrieves **real text first** and only then lets the LLM answer from it. If the answer isn't in the retrieved text, the system says it doesn't know.

| | Plain LLM | RegLens (RAG) |
|---|---|---|
| Source of truth | Model memory | Indexed official PDFs |
| Citations | Often fabricated | Real doc + page |
| Up to date | Frozen at training cutoff | Re-ingest new circulars anytime |
| Verifiable | No | Yes, via citation panel |

---

## 4. System architecture

### 4.1 High-level system diagram

```mermaid
flowchart LR
    subgraph Client["Browser"]
        UI["Next.js Frontend<br/>Chat UI + Citation Panel"]
    end

    subgraph Backend["FastAPI Backend"]
        AUTH["Auth / Users"]
        API["REST API<br/>POST /ask, /chats, /feedback, /documents"]
        RAG["RAG Pipeline<br/>(retrieve, rerank, generate)"]
    end

    subgraph Data["Data Layer (PostgreSQL)"]
        PG[("App tables<br/>users, chats, messages, feedback")]
        VEC[("pgvector<br/>chunks + embeddings + metadata")]
    end

    subgraph Models["Models"]
        EMB["Embedding model"]
        RR["Cross-encoder reranker"]
        LLM["LLM API"]
    end

    UI -->|HTTPS / JSON| API
    API --> AUTH
    API --> PG
    API --> RAG
    RAG --> EMB
    RAG --> VEC
    RAG --> RR
    RAG --> LLM
    LLM -->|grounded answer| RAG
    RAG -->|answer + sources| API
    API -->|answer + citations| UI
```

**Reading the diagram:** the user only ever talks to the Next.js frontend. The frontend calls the FastAPI backend, which handles auth and chat storage in PostgreSQL and delegates every question to the RAG pipeline. The pipeline searches the vector store, reranks results, then asks the LLM to write an answer from the retrieved chunks. The answer comes back with its sources.

### 4.2 Offline ingestion pipeline (run once, re-run for new documents)

```mermaid
flowchart LR
    A["RBI / SEBI websites"] --> B["Download PDFs"]
    B --> C["Extract text per page<br/>PyMuPDF / pdfplumber"]
    C --> D["Clean text<br/>remove headers, footers, page noise"]
    D --> E["Chunk<br/>300-500 words, ~50 word overlap"]
    E --> F["Embed each chunk<br/>embedding model"]
    F --> G[("Store in pgvector<br/>text + vector + metadata")]
    E --> H["Build BM25 keyword index"]
    G --- H
```

Each chunk is stored with metadata: `document_name`, `page_number`, `issue_date`, `source_url`, `chunk_id`. This metadata is what makes citations possible.

### 4.3 Online query pipeline (every user question)

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Next.js Frontend
    participant BE as FastAPI Backend
    participant V as Vector Search (pgvector)
    participant K as BM25 Search
    participant R as Cross-Encoder Reranker
    participant L as LLM

    U->>FE: "What is the RBI rule on recovery agents?"
    FE->>BE: POST /ask {question, chat_id}
    BE->>BE: Embed the question
    par Hybrid retrieval
        BE->>V: top-k by semantic similarity
        BE->>K: top-k by keyword match
    end
    V-->>BE: ~20 candidates
    K-->>BE: ~20 candidates
    BE->>BE: Merge + deduplicate (Reciprocal Rank Fusion)
    BE->>R: score (question, chunk) pairs
    R-->>BE: best 4-5 chunks
    BE->>L: prompt = instructions + chunks + question
    L-->>BE: answer with [1], [2] markers
    BE->>BE: Save message + sources to PostgreSQL
    BE-->>FE: {answer, sources[]}
    FE-->>U: Answer + clickable citations
```

### 4.4 Deployment architecture

```mermaid
flowchart TB
    User["User Browser"] -->|HTTPS| Proxy["Reverse proxy<br/>Caddy / Nginx + TLS"]

    subgraph Host["Cloud VM or container platform (Docker Compose)"]
        Proxy --> FE["frontend<br/>Next.js container :3000"]
        Proxy --> BE["backend<br/>FastAPI container :8000"]
        BE --> DB[("db<br/>postgres + pgvector :5432<br/>persistent volume")]
    end

    BE -->|HTTPS| LLMAPI["External LLM API"]
    CI["GitHub Actions<br/>test, build, push images"] -->|deploy| Host
```

---

## 5. How it works, step by step

### Part 1: Ingestion (offline)

| Step | What happens | Tools |
|---|---|---|
| 1. Collect | Download PDFs from the RBI and SEBI websites | `requests`, manual download |
| 2. Extract | Pull text page by page, keeping page numbers | `PyMuPDF`, `pdfplumber` |
| 3. Chunk | Split into ~300-500 word pieces with overlap so ideas are not cut in half | custom splitter |
| 4. Embed | Convert each chunk into a vector capturing its meaning | `sentence-transformers` |
| 5. Store | Save vectors + metadata (document, page, date) | PostgreSQL + `pgvector` |

### Part 2: Answering a question (online)

1. **Embed the question** with the same embedding model used at ingestion.
2. **Hybrid retrieval** fetches the top ~20 candidates using two methods together:
   - **Vector search** finds chunks with similar *meaning*, even if the words differ.
   - **BM25 keyword search** finds *exact terms* like "KYC" or "Section 35A", which vector search can miss.
   - Results are merged with Reciprocal Rank Fusion.
3. **Rerank.** A cross-encoder reads the question together with each candidate and re-scores them. The best 4-5 are kept.
4. **Generate.** The chunks and question go to an LLM with this instruction:
   > *"Answer only from this context. If the answer isn't there, say you don't know. Cite sources."*
5. **Return** the answer plus citations to the frontend.

### Prompt template (simplified)

```text
You are a regulatory research assistant. Answer the question using ONLY the
context below. Each context passage has an ID like [1], [2].

Rules:
- Cite passage IDs after every claim, e.g. "... must be disclosed [2]."
- If the context does not contain the answer, reply exactly:
  "I could not find this in the indexed documents."
- Do not give legal or financial advice.

Context:
[1] (RBI Master Direction on Digital Lending, p. 12) ...
[2] (RBI Circular, p. 4) ...

Question: {question}
```

---

## 6. Evaluation

This is what separates RegLens from a typical demo: **we measure whether it works.**

### Test set

A hand-built set of **50-60 questions**. For each, we manually write the correct answer and record which document and page contains it (`eval/testset.jsonl`).

```json
{"id": 1, "question": "...", "gold_answer": "...", "gold_doc": "...", "gold_page": 12}
```

### Metrics

| Metric | Question it answers |
|---|---|
| **Recall@5** | Did the correct chunk appear in the top 5 results? |
| **Faithfulness** | Did the answer stick to the sources, or make things up? |
| **Latency** | How long does one question take (p50 / p95)? |
| **Cost per question** | Embedding + LLM spend per answer |

### Experiment results

> Replace the placeholders below with your real measured numbers. The values shown are examples of the format, not actual results.

| Version | Recall@5 | Faithfulness | p50 latency | Cost / query |
|---|---|---|---|---|
| Basic vector search | _TBD_ | _TBD_ | _TBD_ | _TBD_ |
| + Hybrid (BM25) | _TBD_ | _TBD_ | _TBD_ | _TBD_ |
| + Reranker | _TBD_ | _TBD_ | _TBD_ | _TBD_ |

### Run the evaluation

```bash
python -m eval.run --config configs/baseline.yaml
python -m eval.run --config configs/hybrid.yaml
python -m eval.run --config configs/hybrid_rerank.yaml
python -m eval.report            # prints the comparison table
```

---

## 7. Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (React), TypeScript, Tailwind CSS |
| Backend | FastAPI, Pydantic, SQLAlchemy, Alembic |
| Database | PostgreSQL 16 + `pgvector` |
| PDF parsing | PyMuPDF, pdfplumber |
| Embeddings | `sentence-transformers` (e.g. `BAAI/bge-small-en-v1.5`) |
| Keyword search | `rank_bm25` |
| Reranker | Cross-encoder (e.g. `cross-encoder/ms-marco-MiniLM-L-6-v2`) |
| LLM | Configurable via env var (Claude, OpenAI, Gemini, or similar) |
| Auth | JWT (access token) with password hashing (bcrypt) |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Reverse proxy | Caddy (automatic HTTPS) or Nginx |

> Model names are suggestions. Pin exact versions in `requirements.txt` and `package.json`.

---

## 8. Repository structure

```text
reglens/
├── README.md
├── docker-compose.yml
├── .env.example
├── docs/
│   └── architecture.png
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── alembic/                 # DB migrations
│   └── app/
│       ├── main.py              # FastAPI entrypoint
│       ├── api/                 # routes: ask, auth, chats, feedback, documents
│       ├── core/                # config, security
│       ├── db/                  # models, session
│       └── rag/                 # AIML-owned pipeline
│           ├── ingest.py        # PDF -> chunks -> embeddings -> DB
│           ├── chunking.py
│           ├── retrieval.py     # vector + BM25 + fusion
│           ├── rerank.py
│           ├── generate.py      # prompt + LLM call
│           └── pipeline.py      # ask(question) -> answer + sources
├── eval/
│   ├── testset.jsonl
│   ├── run.py
│   ├── metrics.py               # recall@k, faithfulness
│   └── report.py
├── data/
│   └── raw_pdfs/                # downloaded RBI/SEBI documents
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/                     # chat UI, citation panel, auth pages
└── .github/workflows/ci.yml
```

---

## 9. API contract

The shared boundary between the AIML and fullstack work is one endpoint.

### `POST /ask`

**Request**

```json
{
  "question": "What is the RBI rule on digital lending recovery agents?",
  "chat_id": "optional-uuid"
}
```

**Response**

```json
{
  "answer": "Recovery agents must ... [1]. Borrowers must be informed ... [2].",
  "sources": [
    {
      "id": 1,
      "document": "RBI Master Direction - Digital Lending",
      "page": 12,
      "text": "The exact passage text shown in the citation panel...",
      "score": 0.91,
      "url": "https://www.rbi.org.in/..."
    }
  ],
  "latency_ms": 2140
}
```

### Other endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Create account, get JWT |
| GET | `/chats` | List the user's conversations |
| GET | `/chats/{id}` | Get messages in a chat |
| POST | `/feedback` | Thumbs up/down on an answer |
| POST | `/documents` | Upload a new PDF for ingestion (admin only) |
| GET | `/health` | Health check for deployment |

Interactive docs are auto-generated at `/docs` (Swagger UI).

---

## 10. Database schema

```mermaid
erDiagram
    USERS ||--o{ CHATS : owns
    CHATS ||--o{ MESSAGES : contains
    MESSAGES ||--o{ FEEDBACK : receives
    DOCUMENTS ||--o{ CHUNKS : split_into
    MESSAGES }o--o{ CHUNKS : cites

    USERS {
        uuid id PK
        string email
        string password_hash
        timestamp created_at
    }
    CHATS {
        uuid id PK
        uuid user_id FK
        string title
        timestamp created_at
    }
    MESSAGES {
        uuid id PK
        uuid chat_id FK
        string role
        text content
        jsonb sources
        timestamp created_at
    }
    FEEDBACK {
        uuid id PK
        uuid message_id FK
        smallint rating
        text comment
    }
    DOCUMENTS {
        uuid id PK
        string name
        string source_url
        date issue_date
        string issuer
    }
    CHUNKS {
        uuid id PK
        uuid document_id FK
        int page_number
        text content
        vector embedding
    }
```

---

## 11. Getting started (local)

### Prerequisites

- Docker and Docker Compose
- Python 3.11+ and Node.js 20+ (only if running without Docker)
- An API key for your chosen LLM provider

### 1. Clone and configure

```bash
git clone https://github.com/<your-username>/reglens.git
cd reglens
cp .env.example .env
```

Edit `.env`:

```env
# Database
POSTGRES_USER=reglens
POSTGRES_PASSWORD=change_me
POSTGRES_DB=reglens
DATABASE_URL=postgresql+psycopg://reglens:change_me@db:5432/reglens

# Auth
JWT_SECRET=generate_a_long_random_string
JWT_EXPIRE_MINUTES=60

# Models
EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
RERANKER_MODEL=cross-encoder/ms-marco-MiniLM-L-6-v2
LLM_PROVIDER=anthropic          # or openai, gemini
LLM_API_KEY=your_key_here
LLM_MODEL=your_model_name

# Retrieval settings
RETRIEVE_TOP_K=20
RERANK_TOP_N=5
CHUNK_WORDS=400
CHUNK_OVERLAP=50

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 2. Start everything

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API docs | http://localhost:8000/docs |

### 3. Ingest documents

Put PDFs in `data/raw_pdfs/`, then:

```bash
docker compose exec backend python -m app.rag.ingest --path data/raw_pdfs
```

### 4. Ask a question

Open http://localhost:3000, sign up, and ask:
*"What are the rules on recovery agents under the digital lending directions?"*

---

## 12. Deployment

RegLens is containerised, so it runs anywhere Docker runs. Two common options are below.

### `docker-compose.yml` (reference)

```yaml
services:
  db:
    image: pgvector/pgvector:pg16
    restart: unless-stopped
    env_file: .env
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER}"]
      interval: 5s
      retries: 10

  backend:
    build: ./backend
    restart: unless-stopped
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8000:8000"
    command: >
      sh -c "alembic upgrade head &&
             uvicorn app.main:app --host 0.0.0.0 --port 8000"

  frontend:
    build: ./frontend
    restart: unless-stopped
    env_file: .env
    depends_on:
      - backend
    ports:
      - "3000:3000"

volumes:
  pgdata:
```

### Option A: Single VM (simplest, full control)

Works on any VPS (AWS EC2/Lightsail, DigitalOcean, Hetzner, Oracle Cloud free tier, etc.). Use a machine with at least 2 vCPU and 4 GB RAM because the embedding and reranker models run in memory.

```bash
# 1. On the server: install Docker
curl -fsSL https://get.docker.com | sh

# 2. Get the code and config
git clone https://github.com/<your-username>/reglens.git && cd reglens
cp .env.example .env && nano .env      # set production secrets

# 3. Start the stack
docker compose up -d --build

# 4. Load documents
docker compose exec backend python -m app.rag.ingest --path data/raw_pdfs
```

**Add HTTPS with Caddy.** Point your domain's DNS A record to the server, then add this service to `docker-compose.yml`:

```yaml
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
    depends_on:
      - frontend
      - backend
```

`Caddyfile`:

```text
reglens.yourdomain.com {
    handle /api/* {
        reverse_proxy backend:8000
    }
    handle {
        reverse_proxy frontend:3000
    }
}
```

Caddy obtains and renews the TLS certificate automatically. Add `caddy_data:` under `volumes:`. Set `NEXT_PUBLIC_API_URL=https://reglens.yourdomain.com/api` and make sure FastAPI is mounted with that prefix (or strip it in Caddy).

### Option B: Managed platforms (split deployment)

| Component | Where | Notes |
|---|---|---|
| Frontend | Vercel | Set `NEXT_PUBLIC_API_URL` to the backend URL |
| Backend | Render / Railway / Fly.io (Docker) | Needs enough RAM for the models |
| Database | Managed Postgres with the `pgvector` extension (Neon, Supabase, Railway) | Run `CREATE EXTENSION vector;` once |

Set the same environment variables from `.env` in each platform's dashboard, and configure CORS in FastAPI to allow your frontend domain.

### CI/CD with GitHub Actions

`.github/workflows/ci.yml` (starter):

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r backend/requirements.txt
      - run: pytest backend/tests

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: cd frontend && npm ci && npm run build

  deploy:
    needs: [backend, frontend]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy over SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd reglens
            git pull
            docker compose up -d --build
```

### Production checklist

- [ ] Strong `JWT_SECRET` and database password, never committed to Git
- [ ] `.env` listed in `.gitignore`
- [ ] HTTPS enabled
- [ ] CORS restricted to your frontend domain
- [ ] Rate limiting on `/ask` to protect LLM spend
- [ ] Postgres volume backed up regularly
- [ ] `/health` endpoint monitored (e.g. UptimeRobot)
- [ ] Disclaimer visible in the UI

---

## 13. Team and responsibilities

| Area | Owner | Scope |
|---|---|---|
| **AIML** | _Name_ | Ingestion, chunking, embeddings, hybrid retrieval, reranking, prompt design, evaluation harness |
| **Fullstack** | _Name_ | FastAPI endpoints, PostgreSQL, auth, React/Next.js UI, Docker, deployment |

**Shared boundary:** `POST /ask` (see [API contract](#9-api-contract)). Agree on this early so both sides can work in parallel. The fullstack side can start with a mock `/ask` that returns fixed sample data while the AIML pipeline is built.

---

## 14. Roadmap

**30-day plan**

- **Week 1:** Collect PDFs, build ingestion, basic vector search; backend and frontend skeletons; mock `/ask`
- **Week 2:** BM25 + hybrid fusion, reranker; auth, chats, citation panel
- **Week 3:** Build the 50-60 question test set, run experiments, tune prompts; feedback, upload endpoint
- **Week 4:** Dockerise, deploy, polish README, record a 2-minute demo, finalise results table

**Future ideas**

- Metadata filters (issuer, year, document type)
- Detect superseded circulars and prefer the latest version
- Streaming answers
- Query rewriting for follow-up questions
- Highlight the exact sentence inside the cited page

---

## 15. Limitations

- Answers are only as good as the documents indexed. Missing circulars mean missing answers.
- PDF extraction can struggle with tables and scanned pages.
- Regulations get amended; re-ingest regularly and check issue dates.
- The LLM can still misinterpret context, so users must verify against the cited source.
- This tool is for information only and is not legal or financial advice.

---

## License

MIT (or your preferred license). RBI and SEBI documents are public documents owned by their respective authorities; this repository does not claim ownership of them.
