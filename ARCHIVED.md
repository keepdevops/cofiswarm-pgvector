# ARCHIVED — cofiswarm-pgvector

RAG is **serverless** now: the store is a local **sqlite-vec** `.db` file written
directly by `cofiswarm-rag` (`SqliteVecStore`) with the `nomic-embed-text-v1.5`
embedder. There is no Postgres/pgvector container in the stack.

- Store: `cofiswarm-rag` → `src/cofiswarm_rag/store_sqlite.py` (`VALID_STORES = {"sqlite"}`)
- Env: `RAG_STORE=sqlite`, `RAG_SQLITE_PATH=…/rag/index/rag.db`
- This component (the pgvector Postgres backing store) is no longer provisioned
  or referenced by the launcher compose or deploy scripts.

Kept for history only; do not build or deploy.
