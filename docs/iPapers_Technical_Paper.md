# iPapers.ai: An LLM-Augmented Platform for Scientific Literature Discovery, Reading and Synthesis

**Technical Report**

Author: Manivannan Nandagopalan  
Repository: `ipapers.ai` (FastAPI + Vue 3), live at https://ipapers.ai  
Status: working system in production use; this report describes the implementation as of November 2026.

---

## Abstract

The volume of scientific literature grows faster than researchers can read it, and keyword search over a single publisher or preprint server is a poor fit for exploratory questions. iPapers.ai is a web platform that unifies papers from several open repositories (arXiv, bioRxiv, medRxiv, PubMed, ACL Anthology) and user-uploaded PDFs. It lets a researcher *find*, *read*, *organise* and *synthesise* literature in one place. The system combines (i) a hybrid retrieval pipeline that fuses dense semantic search (SPECTER2 embeddings in a quantised FAISS index) with lexical search (PostgreSQL trigram and full-text indexes), followed by LLM query reformulation and cross-encoder reranking; (ii) a conversational agent that classifies user intent and grounds answers in retrieved papers; (iii) retrieval-augmented question answering over full PDF text; (iv) an LLM-assisted related-work graph builder; (v) a multi-persona research-idea generator; and (vi) daily-feed, recommendation and grant-discovery modules. This report describes the architecture, data model, algorithms, design decisions, failure handling, security model and known limitations, and proposes an evaluation plan.

---

## 1. Introduction and Motivation

Three problems motivate the project.

1. **Fragmentation.** Preprints and papers are spread over arXiv, bioRxiv, medRxiv, PubMed and venue archives, each with its own search interface and metadata conventions.
2. **Lexical mismatch.** Researchers often describe a problem in natural language ("methods for finding repeated structure in large graphs"), while papers use specific terminology ("subgraph matching"). Pure keyword search misses relevant work, and pure embedding search can miss exact-term matches (author names, acronyms, titles).
3. **Reading and synthesis cost.** Finding papers is only the first step. Researchers then need to interrogate PDFs, compare papers, write related-work sections, and generate new directions.

iPapers.ai addresses these with a single integrated workflow, built on the observation that modern retrieval quality comes from *layering* cheap, high-recall retrievers with a more expensive, high-precision reranker, and that LLMs are most reliable when grounded in retrieved evidence.

### 1.1 Contributions

- A multi-source ingestion pipeline normalising heterogeneous metadata into one schema keyed by `(paper_id, platform)`.
- A hybrid retrieval and reranking pipeline with graceful degradation at every stage.
- An intent-aware conversational search agent with a deterministic "analyse selected papers" path that bypasses LLM intent classification.
- Session-scoped RAG over user-selected PDFs, with overlap chunking and cosine retrieval.
- A related-work graph with typed edges (`relates_to`, `builds_on`, `compares_to`, `contradicts`) and schema-validated LLM completion.
- A multi-stage, streaming idea generator that scores ideas on novelty, feasibility and clarity.

---

## 2. System Overview

```
                        ┌──────────────────────────────────────────────┐
                        │              Vue 3 SPA (Vite)                │
                        │  Pinia stores · Vue Router · Axios · 3D graph│
                        └───────────────────────┬──────────────────────┘
                                                │ HTTPS  (Bearer JWT)
                        ┌───────────────────────▼──────────────────────┐
                        │   Nginx: static SPA  +  reverse proxy /api   │
                        └───────────────────────┬──────────────────────┘
                                                │
                        ┌───────────────────────▼──────────────────────┐
                        │   FastAPI app  (mounted at /api)             │
                        │   AuthMiddleware (pure ASGI, JWT → X-User-ID)│
                        │   Routers: papers search chat review ideas   │
                        │   folders comments upload recommendations …  │
                        └──┬───────────────┬──────────────┬────────────┘
                           │               │              │
              ┌────────────▼───┐  ┌────────▼────────┐  ┌──▼──────────────────┐
              │ PostgreSQL     │  │ FAISS indexes   │  │ External models     │
              │ papers, users, │  │ papers (IVF+PQ) │  │ SPECTER2 (local)    │
              │ folders, chat, │  │ grants (Flat IP)│  │ Gemini (chat/intent)│
              │ comments, FTS, │  │ + id/platform   │  │ Cohere Rerank 3.5   │
              │ pg_trgm, pgvec │  │   side tables   │  │   (AWS Bedrock)     │
              └────────────────┘  └─────────────────┘  └─────────────────────┘
                           ▲
              ┌────────────┴─────────────────────────────────────────────┐
              │ Offline jobs: fetch (arXiv/bioRxiv/medRxiv/PubMed/ACL) → │
              │ CSV → import → embed → index;  daily feed; daily e-mail  │
              └──────────────────────────────────────────────────────────┘
```

### 2.1 Technology stack

| Layer | Technology |
|---|---|
| Frontend | Vue 3, TypeScript, Vite 7, Pinia, Vue Router, Axios, Chart.js, 3d-force-graph / three.js, markdown-it, DOMPurify |
| Backend | Python, FastAPI 0.115, Uvicorn, Pydantic 2, SQLAlchemy 2 (async), Alembic |
| Database | PostgreSQL with `pg_trgm`, full-text search (`tsvector`/GIN), `pgvector` column type |
| Vector search | FAISS (`faiss-cpu`), IVF + Product Quantisation |
| Embeddings | AllenAI SPECTER2 (`allenai/specter2_base`, 768-d), run locally via Transformers/PyTorch (FP16 on GPU) |
| LLMs | Google Gemini (conversation, intent, summaries); Cohere Rerank 3.5 on AWS Bedrock (reranking) |
| Auth | Google Sign-In, HS256 JWT, guest sessions |
| Deployment | Nginx (static + reverse proxy), Uvicorn, cron-driven batch jobs |

### 2.2 Repository layout

The backend follows a thin-router / fat-service pattern: `app/api/` holds FastAPI routers (request validation, HTTP concerns), `app/services/` holds domain logic, `app/models/` holds Pydantic and SQLAlchemy models, and `alembic/` holds roughly 60 schema migrations that record how the schema evolved. `scripts/` contains offline ingestion, embedding and feed jobs. The frontend has 20+ views (`views/`), reusable components, Pinia stores for chat, search, file selection and review sessions, and a token-based design system (`styles/tokens.css`) with multiple themes, including a high-contrast "Midnight" theme.

---

## 3. Data Layer

### 3.1 Sources and ingestion

Dedicated fetchers exist for arXiv, bioRxiv, medRxiv, PubMed and ACL Anthology (`scripts/fetch_*.py`). Fetchers write normalised CSVs, which are imported into PostgreSQL (`import_csv_to_database.py`) and then embedded and added to the vector index (`process_embeddings.py`, `insert_embeddings_to_vectordb*.py`). A cron setup (`setup_cron.sh`) runs the fetchers on a schedule so the corpus stays current. Consistency checkers (`check_index_consistency.py`, `count_in_vector_db.py`) compare database row counts to index size.

### 3.2 Schema

The central table is `papers`, with a **composite primary key `(paper_id, platform)`**. This is a deliberate choice: identifiers from different sources can collide, and the platform is also needed to resolve PDF URLs and storage paths. A UUID-formatted `paper_id` denotes a user upload (`platform = 'upload'`); IDs prefixed `biorxiv_`/`medrxiv_` and purely numeric IDs map to their platforms.

Key columns and indexes on `papers`:

| Column / index | Purpose |
|---|---|
| `title`, `abstract`, `pdf_url`, `published_date`, `updated_date` | Core metadata |
| `embedding vector(768)` | Dense representation (pgvector column) |
| `tsv tsvector` + `GIN(tsv)` | Full-text search |
| `search_text` + `GIN(search_text gin_trgm_ops)`; `GIN(title gin_trgm_ops)` | Fuzzy and substring matching with trigrams |
| partial B-tree on `(published_date DESC, paper_id DESC) WHERE platform <> 'upload'` | Fast "most recent papers" homepage query, excluding private uploads |
| `click_count` | Popularity counter (an O(1) exact-count counter table was added in a later migration) |

Authors and categories are many-to-many through association tables; `paper_authors` stores `author_order` so author lists render in original order.

Other entities: `users` (UUID keys, Google identity, guest flag), `folders` and `user_files` (personal libraries and selected-file flags), `shared_folders` (with viewer and editor ACLs), `comments` and `paper_comments` (many-to-many), `sessions` and `messages` (chat history, with metadata), `grants` (with embedding), `feedback`, `email_list`, and `page_view_daily` (privacy-light analytics).

### 3.3 Migrations

Schema evolution is managed with Alembic. The migration history is itself instructive: it shows the primary key moving from `paper_id` to a surrogate id and back to the composite `(paper_id, platform)` key once multi-source ingestion made the need clear, followed by merge migrations when parallel branches diverged.

---

## 4. Hybrid Retrieval Pipeline

The main search endpoint (`POST /api/search/`) implements a four-stage retrieve–fuse–rerank pipeline.

```
 query ─┬─► LLM reformulation ─► embed ─► FAISS (k=80) ───────┐
        │                                                     ├─► union (keyword first)
        └─► keyword search (title ILIKE / trigram, ≤50) ──────┘          │
                                                                          ▼
                              fetch rows by (paper_id, platform) ─► dedupe by title
                                                                          │
                                                                          ▼
                                       Cohere Rerank 3.5 over title+abstract ─► top-N
                                          (fallback: retrieval order if unavailable)
```

### 4.1 Dense retrieval

**Embedding model.** Documents are embedded as `title + " " + abstract` with SPECTER2, a transformer trained on citation-graph signals so that topically related scientific papers are close in embedding space. The pooled output (768-d) is L2-normalised, so inner product equals cosine similarity.

**Index.** The corpus is large, so a flat index is too memory-hungry. The paper index is an **IVF + Product Quantisation** index (`IVF65536,PQ<m>`, where `m` is the largest of {128, 64, 48, 32, 24, 16, 8, 4} dividing the embedding dimension), searched with `nprobe = 64`. IVF restricts search to the nearest coarse clusters; PQ compresses each vector into `m` bytes. Both trade a small recall loss for large memory and latency savings. All parameters can be overridden through environment variables (`FAISS_IVF_NLIST`, `FAISS_PQ_M`, `FAISS_NPROBE`). The index is persisted alongside two parallel lists, `paper_ids` and `paper_platforms`, which map FAISS row numbers back to `(paper_id, platform)` keys. The loader reconciles length mismatches between these lists and warns if the index count disagrees with the id count.

**Query reformulation.** Before embedding, a short LLM call rewrites the user's query into a few comma-separated keywords or noun phrases, staying close to the original meaning and avoiding broad expansion. Embedding a compact phrase tends to land closer to abstract-style text than embedding a long conversational question. If the LLM fails or returns an empty string, the original query is used.

### 4.2 Lexical retrieval

Lexical search is deliberately conservative to avoid flooding results with noise:

- Single-word queries of 10 characters or fewer are dropped as "too broad" (the dense retriever handles them better).
- Short phrases (at most 3 words and 40 characters) use a title substring match (`ILIKE`), ordered by recency.
- Longer queries use trigram similarity on titles with a threshold of 0.48 (`pg_trgm`), tolerant of typos.

An earlier implementation based on `to_tsquery` and `ts_rank_cd` over the `tsv` column remains in the code as commented-out history; the GIN full-text index is still maintained.

### 4.3 Fusion and reranking

The two result lists are concatenated with **keyword hits first**, deduplicated while preserving order, hydrated from PostgreSQL, and deduplicated again by title (the same paper can appear on several platforms). The candidates are then reranked with **Cohere Rerank 3.5** via AWS Bedrock, scoring the query against `title + abstract` and returning the top `LLM_RERANK_TOPN` indices.

Cross-encoder reranking is far more accurate than bi-encoder similarity because it attends jointly to query and document. It is also too slow to run over the whole corpus, which is why it is applied only to the union of the fast retrievers' candidates.

### 4.4 Graceful degradation

Every stage can fail independently without producing an error page:

| Failure | Behaviour |
|---|---|
| Vector search raises | Continue with keyword results only |
| Keyword search raises | Continue with vector results only |
| Query-reformulation LLM fails | Use the original query |
| Reranker raises or returns nothing | `fallback_order()` sorts by retrieval order (keyword hits, then vector hits), truncated to top-N |
| Both retrievers empty | Return an empty result set |

Out-of-range indices returned by the reranker are filtered before use. The summary of results is generated separately by `/search-summary`, so results appear immediately and the slower LLM summary streams in afterwards. Every query and its results are appended to a search log for later offline analysis.

---

## 5. Conversational Search Agent

`ImprovedConversationalSearchService.process_conversation` is the entry point for the chat-style research assistant.

**Routing logic.**

1. **Paper-analysis intent (deterministic).** If the previous assistant turn returned papers *and* the user selected some of them, the new message is treated as a question about those papers. This is decided by inspecting conversation state, not by an LLM, which makes the most important follow-up case fast, cheap and predictable. The selected papers are analysed from full text (PubMed Central PDFs are downloaded when available) with a dedicated analysis prompt.
2. **LLM intent classification.** Otherwise, a prompt containing the last 8 turns, the query and today's date asks the model for a JSON verdict among `get_papers`, `clarify` or `chat`. Fences are stripped before JSON parsing.
3. **Dispatch.** `get_papers` runs the search pipeline with a refined query and optional metadata filters (author, date expressions such as ranges and comparators, platform) applied by `metadata_filter_service`. `clarify` returns a clarifying question. `chat` returns a direct answer.

Context-aware follow-up suggestions are generated from recent turns. Errors degrade to a polite chat message.

Date and author filtering are done *after* retrieval in code rather than inside the LLM, so constraints like "after 2022, by Hinton" are enforced exactly instead of being left to model compliance.

---

## 6. Retrieval-Augmented Reading (Chat with PDFs)

For single or multiple selected papers (including user uploads), the system supports question answering grounded in the full text.

1. **Acquire** the PDF (cached under `data/cached_pdfs/`, fetched by platform, or uploaded).
2. **Extract and clean** text (PyPDF2, control-character stripping).
3. **Chunk** into windows of 1,000 characters with 200 characters of overlap. Window boundaries prefer paragraph breaks, then sentence breaks, when these fall in the second half of the window, so chunks rarely cut mid-sentence.
4. **Embed** chunks and cache them as per-paper JSON files (`cached_embeddings/`).
5. **Retrieve**: embed the question, compute cosine similarity against all chunks of the *selected* files only, and take the top 20.
6. **Generate**: the chunks are placed in the LLM prompt together with recent conversation history, and the answer is streamed to the client.

Because embeddings are cached per paper, repeated questions and sessions that reuse a paper skip steps 1 to 4. A `selected` flag per file lets users scope retrieval to exactly the papers they care about.

---

## 7. Related-Work Synthesis: Paper Graph

The Review module helps a user build a *related-work section* from a set of papers.

- Each session keeps a **graph** whose nodes are papers and whose edges carry a type and a description. Edge types are an enumeration: `relates_to`, `builds_on`, `compares_to`, `contradicts`.
- Users can add and remove edges manually, or ask the LLM to **complete the graph**. The LLM response is parsed against a Pydantic schema (`GraphCompletionResponse`) requiring source/target indices at least 1, a valid relationship type and a 10 to 500 character description. Responses that violate the schema are rejected rather than trusted.
- Papers are summarised per session, and the graph structure (not just paper text) is serialised into the prompt as context when generating the related-work draft, so the prose follows the relationships.
- A 3D force-directed visualisation (`3d-force-graph` / three.js) renders the graph in the browser.

Using validated structured output for graph edits is the key reliability measure: free-form text from an LLM never mutates the stored graph unchecked.

---

## 8. Research Idea Generation

`IdeaService` implements a staged, streaming ideation pipeline, inspired by multi-agent critique:

1. **Seed**: the LLM proposes exactly 8 idea seeds (title and one-sentence summary) for a topic, conditioned on the user's chosen number of critique rounds (L), reviewers (N) and active reviewer personas.
2. **Refine**: each seed is refined individually, returning strict JSON with `novelty`, `feasibility`, `clarity` (0 to 100), a composite `score` and tags (e.g. `Novel`, `Low-Compute`, `Eval-Ready`).
3. **KPIs**: the set is summarised by a non-duplication score and a precision-at-10 style score. Both have deterministic fallbacks: the unique-title ratio, and the fraction of top-10 ideas scoring at least 70.
4. **Streaming**: progress is sent to the browser as Server-Sent Events (`phase`, `seed`, `idea_update`, and so on), so ideas appear as they are produced rather than after a long wait.
5. **Expand**: a chosen idea can be expanded into a proposal.

Robust JSON extraction (`_extract_json`) and integer clamping (`_clamp_int`) bound model misbehaviour; if no composite score is returned, one is derived as `0.4·novelty + 0.4·feasibility + 0.2·clarity`.

---

## 9. Additional Modules

- **Daily feed.** A pipeline collects the day's arXiv papers, extracts top phrases and word clouds per category, saves category data, generates summaries with Gemini and publishes static assets for the site. A related job e-mails digests to subscribers.
- **Recommendations.** Papers in a user's folders are turned into search queries; the retrieval pipeline of Section 4 produces related papers per user or per folder.
- **Grant discovery.** Grants are ingested (Grants.gov opportunities), embedded with the same 768-d model, and searched through a separate FAISS index (`IndexFlatIP`, exact search, since the corpus is small).
- **Collaboration.** Folders can be shared with viewer and editor ACLs; papers carry threaded comments; a forum and feedback form support community use.
- **Monitoring.** Privacy-light page-view counters and a monitoring view track usage.

---

## 10. Frontend Architecture

The SPA is organised around routes (home, search, paper detail, conversational search, chat, review, ideas/Sci, daily feed, recommendations, grants, folders, share, profile, monitor). State lives in Pinia stores (`chatSession`, `searchStore`, `paperStore`, `fileSelectionStore`, `rwsSession`). LLM output is rendered through `markdown-it` and sanitised with DOMPurify to prevent injected HTML or script from model output or uploaded documents. A recent redesign introduced CSS design tokens (colours, spacing, typography) applied across all pages and multiple themes, including a true-black high-contrast theme, followed by a full-site UX test pass.

---

## 11. Security and Privacy

- **Authentication.** Clients present `Authorization: Bearer <JWT>` (HS256, configurable TTL, default 30 days). Tokens are issued after Google sign-in or through a guest endpoint.
- **Header-spoofing defence.** `AuthMiddleware` is a pure ASGI middleware that **strips any client-supplied `X-User-ID`** and replaces it with the verified token subject. Handlers that read `X-User-ID` therefore cannot be impersonated. Being pure ASGI (not buffering the body) keeps streaming responses working.
- **Default-deny routing.** Only an explicit allowlist (login, guest, metrics tracking, search, paper reads, docs) is reachable without a token; everything else returns 401.
- **Secrets.** `JWT_SECRET` comes from the environment; if missing or too short, an ephemeral secret is generated with a warning. `.env.example` contains placeholders only.
- **Uploads.** Files are stored under unguessable UUID names, with a configurable maximum size. Uploaded papers (`platform = 'upload'`) are excluded from public listings.
- **Abuse and cost control.** The LLM service enforces hourly and daily call limits (defaults 500 and 2,000) with persistent counters.
- **Output safety.** Sanitised markdown rendering in the client.

---

## 12. Design Decisions and Trade-offs

| Decision | Rationale | Cost |
|---|---|---|
| Hybrid dense plus lexical retrieval | Dense search covers vocabulary mismatch, lexical covers exact titles and acronyms | Two systems to maintain; simple concatenation rather than learned fusion |
| Cross-encoder rerank on a small candidate set | Precision where it matters, bounded cost | Extra latency and an external dependency (hence the fallback) |
| IVF+PQ FAISS in process | Fits a multi-million-paper corpus in modest RAM; no extra service | Index rebuild and pickle side tables; lossy compression |
| SPECTER2 locally | Domain-specific embeddings, no per-call embedding cost | Needs GPU or slow CPU inference at query time |
| Composite key `(paper_id, platform)` | Avoids cross-source ID collisions | Composite foreign keys everywhere |
| Deterministic "selected papers" route | Predictable, cheap, handles the most common follow-up | Rule-based; less flexible than a learned router |
| Schema-validated LLM outputs | Prevents malformed model output from corrupting state | Rejected responses need retry or fallback |
| Graceful degradation at each stage | A flaky model should degrade quality, not availability | More code paths to test |

---

## 13. Limitations and Future Work

The following are known limitations of the current implementation.

1. **Fusion is heuristic.** Keyword hits are placed before vector hits rather than combined with a principled method such as Reciprocal Rank Fusion. The reranker mitigates this, but the candidate pool is still shaped by the concatenation order.
2. **IVF training data.** The IVF+PQ index trains on the first batch it receives (sampled to 100k vectors). If that batch is not representative of the full corpus, cluster quality and recall suffer. Retraining on a stratified sample is a straightforward improvement.
3. **In-memory session state.** Active chat and review sessions are cached in process memory and the FAISS index is loaded per process, so horizontal scaling needs a shared session store and an index service.
4. **Embedding-model mismatch risk.** Query-time embedding depends on the same SPECTER2 version used offline; this is enforced by convention, not by a version check.
5. **LLM dependence.** Intent classification currently has no rule-based fallback active (one exists in the code but is disabled), so a malformed model response degrades to the generic error message.
6. **Lexical search is title-only.** Abstract-level lexical matching was tried (trigram on `search_text`, full-text on `tsv`) and removed from the hot path for precision and latency reasons, but the indexes exist for re-evaluation.
7. **Chunk retrieval is brute force.** Per-paper chunk embeddings are compared linearly; fine for a handful of papers, but a per-session ANN index would be needed for large collections.
8. **No formal relevance benchmark yet** (see Section 14).

**Future work:** Reciprocal Rank Fusion or learned fusion; ANN-backed chunk store (pgvector HNSW); citation-graph features; section-aware chunking (methods, results); retrieval-grounded citation verification for generated summaries; evaluation-driven tuning of `nprobe`, candidate counts and thresholds.

---

## 14. Proposed Evaluation Plan

Quantitative results are not yet reported here. The planned protocol is:

| Component | Metric | Method |
|---|---|---|
| Retrieval | Recall@k, nDCG@10, MRR | Use SciDocs/SciRepEval-style relevance sets plus a curated set of queries with judged results; ablate dense-only, lexical-only, hybrid, and hybrid plus rerank |
| ANN index | Recall of IVF+PQ vs exact search; latency p50/p95 | Sweep `nprobe` and `m` |
| Reranker | nDCG@10 gain over fused order | Paired comparison per query |
| RAG answers | Faithfulness and answer relevance | Human or LLM-judge grading of cited chunks |
| Intent routing | Accuracy, confusion matrix | Labelled conversation snippets |
| Graph completion | Edge precision from human judgement; schema-rejection rate | Sampled sessions |
| System | End-to-end search latency; cost per query | Log-based measurement from the search log and call counters |

The existing search log, hourly and daily LLM counters and page-view tables provide the instrumentation needed for the system-level measurements.

---

## 15. Conclusion

iPapers.ai demonstrates that a small team can assemble a practical research assistant by composing well-understood components: domain-specific embeddings, a quantised ANN index, relational full-text and fuzzy search, a cross-encoder reranker and carefully constrained LLM calls. The engineering emphasis is on reliability (every model call has a fallback), grounding (answers cite retrieved evidence), and safety (verified identity, sanitised output, validated structured generation). The next step is rigorous benchmarking to turn these design choices into measured results.

---

## Appendix A: API Surface (selected)

| Prefix | Purpose |
|---|---|
| `/api/search` | Hybrid search (public) |
| `/api/search-summary` | LLM summary of results (public) |
| `/api/papers` | Paper metadata and detail (public) |
| `/api/improved-conversational` | Conversational agent |
| `/api/chat` | Session chat and RAG over PDFs |
| `/api/review` | Related-work sessions, graph, generation |
| `/api/ideas` | Idea generation (SSE) and proposal expansion |
| `/api/folders`, `/api/comments`, `/api/upload` | Libraries, collaboration, uploads |
| `/api/recommendations`, `/api/improved-grant-search` | Recommendations, grants |
| `/api/auth`, `/api/user`, `/api/metrics`, `/api/contact` | Identity, profile, analytics, support |

## Appendix B: Key configuration

| Variable | Meaning |
|---|---|
| `DATABASE_URL` | PostgreSQL connection |
| `JWT_SECRET`, `JWT_TTL_DAYS`, `GOOGLE_CLIENT_ID` | Authentication |
| `ALLOWED_ORIGINS` | CORS allowlist |
| `MAX_UPLOAD_MB` | Upload size cap |
| `LLM_API_KEY`, `LLM_CONVERSATION_MODEL`, `LLM_QUERY_MODEL` | Gemini access and model choice |
| `LLM_RERANK_MODEL`, `LLM_RERANK_TOPN` | Reranker model and output size |
| `SPECTER2_MODEL`, `EMBEDDING_DIMENSIONS`, `EMBEDDING_BATCH_SIZE` | Embeddings |
| `FAISS_IVF_NLIST`, `FAISS_PQ_M`, `FAISS_NPROBE` | ANN index tuning |
| `LLM_CALLS_PER_HOUR`, `LLM_CALLS_PER_DAY` | Cost and abuse limits |
