
## **1) High-Level Overview**

```
[Client (Streamlit/React)]
        │  HTTPS/JSON
        ▼
[API Gateway / FastAPI] ──► [Auth] ──┬────────► [Orchestrator (LangChain/LangGraph)]
   │                                   │
   │                                   ├─► [Vision Service] (Rekognition/CLIP)
   │                                   ├─► [RAG Retrieval] (Embeddings + Vector DB)
   │                                   ├─► [LLM Provider] (AWS Bedrock / OpenAI)
   │                                   └─► [Eval Service] (LLM-as-judge + rules)
   │
   ├─► [Async Queue] (RQ/Celery) ──► [Workers] (ingest, embed, eval, heavy tasks)
   │
   ├─► [Relational DB] (PostgreSQL)  ←─ Users, sessions, itineraries, logs, evals
   ├─► [Vector DB] (Weaviate/FAISS/Chroma/OpenSearch Vector)
   ├─► [Object Storage] (S3/MinIO) ←─ images, artifacts
   └─► [Cache] (Redis) ←─ prompt cache, retrieval cache, rate limiting
```

---

## **2) Core Modules**

1. **Client/UI**

   * Streamlit (rapid prototype) or minimal React SPA.
   * Features: login, image upload, preferences/budget/dates form, itinerary viewing/editing, history.

2. **API (FastAPI)**

   * Endpoints for auth, media upload, itinerary generation, retrieving results, knowledge base ingestion.
   * Sync (light) and async (queued) flows.

3. **Orchestrator (LangChain/LangGraph)**

   * Chains steps: parse request → optional vision analysis → retrieval → prompt assembly → LLM call → post-processing → storage.
   * Possible multi-step chains (outline → detail → format).

4. **Vision Service**

   * AWS Rekognition or local CLIP to detect landmarks/scenes/tags.
   * Output: `{location?, tags[], confidence}`.

5. **Knowledge/RAG**

   * **Ingestion pipeline**: sources → normalization → chunking → embeddings → index.
   * **Vector DB**: Chroma/Weaviate for dev, OpenSearch Vector/Pinecone for prod.
   * Retrieval with filters (city/category).

6. **LLM Provider**

   * AWS Bedrock (Claude, LLaMA) with OpenAI fallback via provider abstraction.
   * Prompt templates: roles, instructions, JSON schema, safety guardrails.

7. **Evaluation & Safety**

   * LLM-as-judge evaluation with custom rubric.
   * Rule-based checks: content blocking, empty/short outputs, format validation.
   * Logging and metrics.

8. **Persistence**

   * PostgreSQL for user/itinerary/evaluation data.
   * S3/MinIO for images and artifacts.
   * Redis for caching and rate limiting.

9. **Async/Workers**

   * Celery/RQ for indexing, embedding, vision processing, batch evaluations.

10. **Admin/Backoffice**

* KB indexing panel, quality checks, logs/metrics view, feature flag management.

---

## **3) Data Flow (Main Scenarios)**

**A. Generate Itinerary with Image**

1. Client uploads image + preferences + dates/budget → `POST /itineraries:generate`.
2. API stores image in S3, enqueues task or runs orchestrator directly.
3. Vision service detects location/tags.
4. Retrieval queries vector DB for relevant attractions/facts.
5. Orchestrator builds prompt (instructions + constraints + RAG context + preferences), calls LLM.
6. Post-process into JSON (days/locations/times/notes, sources).
7. Save to DB, return to client (polling or WebSocket).

**B. Update Knowledge Base**

* Admin uploads or connects sources → worker cleans text, chunks, embeds, indexes in vector DB → logs version.

---

## **4) Example Endpoints**

* `POST /auth/signup|login|logout` (JWT/session)
* `POST /media/upload` → returns S3 URL
* `POST /itineraries/generate` — body: `{text_prefs, image_url?, days, budget, cities?}`
* `GET /itineraries/{id}` / `GET /itineraries` — list & view itineraries
* `POST /itineraries/{id}/refine` — apply refinements (e.g., “more relaxation on Day 2”)
* `POST /kb/ingest` — admin KB ingestion
* `GET /health` / `GET /metrics` — health & metrics

---

## **5) Simplified Data Model**

* **users**: `id, email, pwd_hash, role, created_at`
* **itineraries**: `id, user_id, request_json, result_json, status, cost_estimate, created_at`
* **itinerary\_versions**: `id, itinerary_id, delta_json, created_at`
* **media**: `id, user_id, url, type, meta_json, created_at`
* **kb\_documents**: `id, source, city, category, text, meta_json, created_at, version`
* **eval\_runs**: `id, itinerary_id, rubric_json, score, issues_json, created_at`
* Vector store: `doc_id`, `embedding`, `metadata(city, category, version, source)`

---

## **6) Security & Compliance**

* Keys stored only in backend.
* Minimize PII; default private storage for media.
* Input sanitization; MIME/type checks for images.
* Redis rate limiting; audit logs for LLM/retrieval calls.
* Facts in prompts clearly separated and source-attributed.

---

## **7) Observability**

* Structured logs per chain step with correlation ID.
* Metrics: LLM latency, retrieval success rate, output length, revision rate, cost/query.
* OpenTelemetry tracing for backend/worker flows.

---

## **8) CI/CD & Environments**

* Monorepo or split repos for UI/Backend/Workers.
* CI: lint, unit tests, e2e tests (mock LLM).
* CD: Docker + Buildpacks; Dev (local Chroma/MinIO), Stage (managed cluster), Prod (AWS Elastic Beanstalk/ECS + Bedrock + S3 + OpenSearch Vector).
* Alembic migrations, seed KB for demos.

---

## **9) Stretch Features**

* Multi-tool agent (weather, transport, events).
* Hybrid retrieval (BM25 + dense) with reranking.
* Semantic caching for common queries.
* Budget planner (cost/day estimation).
* Collaborative itinerary editing.