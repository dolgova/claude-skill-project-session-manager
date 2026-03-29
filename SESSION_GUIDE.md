# SESSION_GUIDE.md — Project Working Protocol

*This is an example SESSION_GUIDE.md showing what a project-specific guide looks like.*
*Copy and adapt for your own project. The parts in [brackets] are yours to fill in.*

---

## North Star

> This project builds a tool that ingests organizational documents and answers
> natural language questions about them, grounded only in those documents,
> deployed securely within a cloud perimeter.

If you're ever unsure whether a session's work belongs in this project, check
against this sentence. If the work doesn't serve it, it's out of scope.

---

## Session Starter Block

Save this. Paste it at the top of every new conversation.
Update the phase and locked decisions section from STATUS.md before pasting.

```
## Session Context

**Project**: rag-onboarding-tool (github.com/dolgova/rag-onboarding-tool)
**Goal**: Private RAG system for DevOps role onboarding using organizational documents

**Current phase**: [copy from STATUS.md]
**Locked decisions**: [copy the Locked Decisions table from STATUS.md]

**This session's deliverable**: [ONE specific, shippable output]

**Out of scope this session**: [anything explicitly off-limits]
```

---

## Before Starting a Session

1. Open `STATUS.md` and read the current phase and last session entry
2. Decide on one specific deliverable (not a topic — a deliverable)
3. Fill in the Session Starter Block above
4. Paste it as your first message in the new conversation

This takes 2 minutes. It saves 20 minutes of re-alignment.

---

## Session Scope Rules

Keep sessions narrow and output-oriented.

| ✅ Good scope | ❌ Too broad |
|---|---|
| `ingestion/chunker.py` with unit tests | "Build the ingestion pipeline" |
| Terraform for pgvector on Azure | "Set up Azure infrastructure" |
| `/query` API endpoint with contract | "Work on the API" |
| Benchmark chunk sizes 256 vs 512 | "Improve retrieval quality" |

If a session runs long without hitting the deliverable, stop and update STATUS.md
before closing. Never carry unresolved work across sessions silently.

---

## After Each Session

Generate the STATUS.md update by saying: "Close this session and generate the STATUS.md update."

Paste the output into STATUS.md. Update the Session Starter Block for next time.
This takes 5 minutes and is the entire memory system.

---

## Token Efficiency Rules

1. Don't re-paste code that already exists in the repo — reference by file path
2. Don't ask open-ended questions — specific prompts get specific answers faster
3. Use the Session Starter Block — it replaces full prose re-explanation
4. One file per session — avoid multi-file generation in one prompt
5. Add "Output only code + brief inline comments" to prompts when explanation isn't needed

---

## Environment Prerequisites

*[Project-specific — fill in what needs to be running before a session]*

- Ollama running locally with `llama3` and `nomic-embed-text` models pulled
- Docker Desktop running (for local postgres/ChromaDB if needed)
- Python virtualenv activated: `source .venv/bin/activate`
- Azure CLI authenticated: `az login` (for Azure sessions only)

---

## Suggested Session Sequence

```
Phase 1 — Local prototype
  Session 1: ingestion/chunker.py
  Session 2: ingestion/embedder.py (ChromaDB)
  Session 3: query/retriever.py
  Session 4: api/main.py (/ingest + /query endpoints)
  Session 5: docker-compose.yml (full local stack)
  Session 6: end-to-end test (3 docs, 10 queries, quality evaluation)

Phase 2 — Azure deployment
  Session 7:  swap ChromaDB → pgvector
  Session 8:  swap Ollama → Azure OpenAI
  Session 9:  Terraform — Azure Container Apps + PostgreSQL
  Session 10: Azure AD auth on the API
  Session 11: audit logging to Azure Monitor

Phase 3 — Quality and compliance
  Session 12: chunk size benchmarking
  Session 13: reranker integration
  Session 14: confidence scoring
  Session 15: document-level RBAC
```
