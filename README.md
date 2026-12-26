# Earl John B. Plaza

3rd year BSIT at Davao Del Norte State University.
Backend systems, distributed data structures, retrieval pipelines.

[Portfolio](https://earljohn-spec.github.io) · [Email](mailto:earljohnbplaza@gmail.com) · [GitHub](https://github.com/earljohn-spec)

---

## Projects

### rfc-rag-pipeline — Hybrid Retrieval Engine for IETF RFCs (2025)

Retrieval-augmented generation pipeline for technical documents. Dense embeddings
and BM25 sparse retrieval fused via Reciprocal Rank Fusion (k=60). Structural
chunking follows RFC section boundaries instead of splitting on token count.

- 64 tests, mypy strict, ruff linting
- Python library — import and call, no HTTP server or daemon
- Retrieval bias documented via ADR; ragas evaluation isolated as optional
  dependency to prevent LangChain from entering the dependency tree

*Private — available on request.*

### convergence-crdt — Op-Based CRDT for Collaborative Text (2025)

RGA (Replicated Growable Array) with causal ordering, out-of-order delivery,
and fuzz-tested convergence across N sites. Lamport clocks for total ordering
with deterministic tiebreak on site ID.

- 77 tests including 3-site 50-op fuzz convergence across 5 delivery orderings
- Optional WebSocket transport; core engine has zero runtime dependencies
- SQLite checkpoint persistence; opt-in tombstone garbage collection

*Private — available on request.*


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
terms, ordinal encoding), XGBoost training (R2=0.976 vs 0.868 baseline),
SHAP explainability, and a FastAPI serving endpoint with Pydantic v2
validation. Model loaded once at startup via lifespan hook.

- 15 pytest tests: data pipeline, inference module, API integration
- SHAP summary, dependence, and waterfall plots
- No pickle deserialization; model stored as XGBoost native .ubj

*Private — available on request.*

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

- Tests before merge. All projects ship with full pytest suites
  and strict type checking.
- Linting and formatting enforced in CI (ruff).
- Dependencies pinned in lockfiles.
- Parameterized SQL everywhere. No pickle deserialization, no shell=True,
  no live network calls in test suites.
