# STATUS.md — Living Progress Tracker

*This is an example file showing what STATUS.md looks like mid-project.*
*Copy the structure below for your own project.*

---

## Current Phase

**Phase 1 — Local prototype (Ollama + ChromaDB)**
Next up: Session 4 — `api/main.py` — wrap ingestion and query in FastAPI `/ingest` and `/query` endpoints

---

## Locked Decisions

| Decision | Choice | Reason |
|---|---|---|
| RAG vs fine-tuning | RAG | Grounded answers, updatable, no retraining cost |
| Local dev LLM | Llama 3 via Ollama | Zero API cost for dev/test |
| Local dev vector store | ChromaDB | Zero config, no external service |
| Production LLM | GPT-4o via Azure OpenAI | Quality + FedRAMP compliance posture |
| Production vector store | pgvector on PostgreSQL | Reuses existing infra |
| Orchestration | LlamaIndex | Document-first RAG abstractions |
| API framework | FastAPI | Lightweight, async, containerizable |
| Chunk size | 512 tokens, 64 overlap | Starting point — will benchmark in Phase 3 |
| Deployment target | Azure Container Apps | Less ops overhead than AKS for this workload |
| IaC | Terraform (azurerm) | Consistent with existing stack |

---

## Session Log

### Session 0 — 2026-03-29
**Deliverable**: Project scaffolding
**Completed**: README.md, ARCHITECTURE.md, SESSION_GUIDE.md, STATUS.md scaffolded. Stack decisions finalized.
**Decisions made**: All locked decisions above
**Blockers**: None
**Next session**: `ingestion/chunker.py` — load markdown, chunk 512/64, print chunk count and first chunk

---

### Session 1 — 2026-03-30
**Deliverable**: `ingestion/chunker.py` — chunking module only, no vector store
**Completed**: `ingestion/chunker.py` implemented with RecursiveCharacterTextSplitter, unit tests passing, handles markdown and plain text
**Decisions made**: Using LlamaIndex `SimpleDirectoryReader` for loading (cleaner than raw file I/O)
**Blockers**: None
**Next session**: `ingestion/embedder.py` — embed chunks using nomic-embed-text via Ollama, store in ChromaDB

---

### Session 2 — 2026-03-31
**Deliverable**: `ingestion/embedder.py` — embed and store chunks in ChromaDB
**Completed**: Embedder implemented, ChromaDB collection created, metadata (source file, chunk index, timestamp) preserved on every chunk
**Decisions made**: Store chunk metadata as ChromaDB document metadata, not in a separate DB
**Blockers**: Ollama must be running locally before ingestion — added to SESSION_GUIDE.md prerequisites
**Next session**: `query/retriever.py` — embed question, similarity search, return top-6 chunks with source metadata

---

### Session 3 — 2026-04-01
**Deliverable**: `query/retriever.py` — retrieval only, no LLM call yet
**Completed**: Retriever implemented, returns top-K chunks with source metadata, K configurable
**Decisions made**: Default K=6, configurable via env var RETRIEVER_TOP_K
**Blockers**: None
**Next session**: `api/main.py` — FastAPI `/ingest` and `/query` endpoints wrapping sessions 1-3

---

## Open Questions

- Reranker choice (Cohere vs local cross-encoder) — defer to Phase 2, decide based on latency budget
- Whether to support Confluence live API vs export-only — defer to Phase 2
- Chunk size benchmarking — scheduled for Phase 3, Session 12

---

## Success Criteria (Phase 1 end)

- Retrieval precision ≥ 80% on 10 manually scored test queries
- Query latency < 3s on local hardware
- Full local stack runs with single `docker-compose up`
- End-to-end test: ingest 3 real docs, run 10 queries, evaluate quality
