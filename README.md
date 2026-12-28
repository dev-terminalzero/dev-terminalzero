# Earl John B. Plaza

3rd year BSIT at Davao Del Norte State University.
Backend systems, distributed data structures, retrieval pipelines.

[Portfolio](https://dev-terminalzero.github.io) · [Email](mailto:earljohnbplaza@gmail.com) · [GitHub](https://github.com/dev-terminalzero)

---

## Projects

### rfc-rag-pipeline — Hybrid Retrieval Engine for IETF RFCs (2025)

Retrieval-augmented generation pipeline for technical documents. Dense embeddings
and BM25 sparse retrieval fused via Reciprocal Rank Fusion (k=60). Structural
chunking follows RFC section boundaries instead of splitting on token count.

- 210 tests, mypy strict, ruff linting
- Python library — import and call, no HTTP server or daemon
- Retrieval bias documented via ADR; ragas evaluation isolated as optional
  dependency to prevent LangChain from entering the dependency tree

[Source on GitHub](https://github.com/dev-terminalzero/rfc-rag-pipeline)

### convergence-crdt — Op-Based CRDT for Collaborative Text (2025)

RGA (Replicated Growable Array) with causal ordering, out-of-order delivery,
and fuzz-tested convergence across N sites. Lamport clocks for total ordering
with deterministic tiebreak on site ID.

- 151 Python and 32 JavaScript tests, including 3-site 50-op fuzz convergence across 5 delivery orderings
- Optional WebSocket transport; core engine has zero runtime dependencies
- SQLite checkpoint persistence; opt-in tombstone garbage collection

[Source on GitHub](https://github.com/dev-terminalzero/convergence-crdt)


### stockflow — Inventory Management and POS System (2025)

Laravel 13 inventory and point-of-sale system for small retail operations.
Computed stock from a transaction audit log (no stock column), atomic
DB::transaction checkout, role-based access control, and sales reporting
with CSV export. Security audit passed with rate limiting and server-side
price verification.

- 32 Pest feature tests covering auth, CRUD, POS, inventory, reports, security
- POS with Alpine.js cart; server-side pricing prevents client-side tampering
- Dark mode contrast fix for accessibility

*Private — available on request.*

### salary-predictor — ML Salary Prediction with SHAP Explainability (2025)

End-to-end ML pipeline: data cleaning, feature engineering (interaction
terms, ordinal encoding), XGBoost training (R2=0.913 vs 0.816 baseline on deduplicated data),
SHAP explainability, and a FastAPI serving endpoint with Pydantic v2
validation. Model loaded once at startup via lifespan hook.

- 22 pytest tests: data pipeline, inference module, API integration
- SHAP summary, dependence, and waterfall plots
- Model stored as XGBoost native .ubj; preprocessor stored with joblib (trusted local file only)

[Live demo](https://salary-predictor-6c83.onrender.com) · [Source on GitHub](https://github.com/dev-terminalzero/salary-predictor)

---

## Stack

**Backend:** Python, Java, PHP, Laravel
**Data:** MySQL, SQLite, ChromaDB
**Retrieval:** sentence-transformers, BM25, RRF
**Distributed systems:** CRDTs, version vectors, Lamport clocks, causal delivery
**Frontend:** HTML, CSS, Tailwind CSS, Alpine.js
**ML/AI:** XGBoost, SHAP, scikit-learn, FastAPI, Pydantic v2
**Tooling:** Git, pytest, mypy, ruff, Vite

---

## Practices

- Automated test suites run in CI for the public projects.
- Ruff and strict mypy in CI for rfc-rag-pipeline and convergence-crdt.
- Lockfile committed for rfc-rag-pipeline.
