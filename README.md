# RBI & SEBI Regulatory RAG Assistant

An AI assistant that answers plain-English questions about Reserve Bank of India (RBI) and Securities and Exchange Board of India (SEBI) regulations—such as circulars, master directions, and rules—grounded in retrieved source passages with verifiable document and page citations.

> **Disclaimer:** This application is a search-and-explain tool built over public regulatory documents. It does **not** provide legal or financial advice, and all answers should be verified directly against official source documents.

---

## Why This Project Exists

Regulatory PDFs published by the RBI and SEBI are long, dense, and frequently updated across circulars, master directions, and statutory clauses. A small business owner, fintech founder, bank employee, or student looking for a specific rule—such as digital lending recovery agent guidelines—often has to dig through dozens of dense documents.

Asking a general-purpose LLM directly risks hallucinated circular numbers, misquoted provisions, or fabricated rules. This project uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant text first, constrain generation strictly to the retrieved context, surface inline citations (`[1]`, `[2]`), and let users open the exact cited page in a proof viewer.

---

## System Design & Architecture

To keep latency low across **React.js**, **Node.js**, **Python (FastAPI)**, and **Supabase**, the system splits heavy offline document preparation from the live question-answering path. Rather than using Node.js as a slow, step-by-step orchestrator across multiple network hops, Node.js serves as a fast, non-blocking security and persistence gateway while Python FastAPI executes retrieval and generation over a single-trip database query.

### High-Level Architecture Diagram

```text
+-------------------------------------------------------------------------+
| OFFLINE INGESTION WORKER (Python)                                       |
|                                                                         |
|  RBI/SEBI PDFs --> Page Router --> Structure Chunking --> Embeddings    |
|                    (PyMuPDF4LLM /   & Identifier         & Versioning   |
|                     pdfplumber vs.    Extraction          (content_hash, |
|                     Docling)        (breadcrumbs,        is_active)   |
|                                      circular/sec codes)              |
+-----------------------+-----------------------------------+---------------+
                        | Raw PDFs                          | Chunks, Vectors,
                        v                                   v FTS & Identifiers
+-----------------------------------+   +---------------------------------+
|         SUPABASE STORAGE          |   |        SUPABASE POSTGRES        |
|  - Source PDFs                    |   |  - document_chunks              |
|  - Short-lived signed URLs        |   |    (pgvector HNSW, tsvector GIN,|
+-----------------------+-----------+   |     identifiers GIN, metadata)  |
                        ^               |  - users, conversations,        |
                        | Direct Signed |    messages, feedback (RLS)     |
                        | URL           +-------+-----------------+-------+
                        |                       ^                 ^
                        |                       | Async Save      | 3. Single RPC
                        |                       | (User Msg &     |    (hybrid_search_chunks
                        |                       |  Final Reply)   |     via Supavisor)
+-----------------------+-------+       +-------+---------+       +-------+---------+
|          REACT.JS UI          |       | NODE.JS GATEWAY |       | PYTHON FASTAPI  |
|  - Chat & inline [1]/[2] cites| ----> | - JWT auth      | ----> | RAG SERVICE     |
|  - Feedback (thumbs up/down)  |  1.   | - Rate limit    |  2.   | - Query embed   |
|  - Proof Viewer (jumps to p.) |  SSE  | - Keep-Alive    | Keep- | - Code norm.    |
+-------------------------------+       |   SSE proxy     | Alive | - ONNX reranker |
                                        +-----------------+       | - 2-stage SSE:  |
                                                                  |   1. Citations  |
                                                                  |   2. Tokens     |
                                                                  +-----------------+
