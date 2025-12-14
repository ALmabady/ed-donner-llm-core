
# RAG Playbook 

---

# 1 — Quick summary 

Retrieval-Augmented Generation (RAG) is an umbrella of experimental techniques that combine a retrieval step (vector search, metadata, graph, SQL, etc.) with a generative model. There’s no one-size-fits-all technique — RAG is a _toolkit_ of hacks and experiments (chunking, encoders, prompt work, pre/post-processing, reranking, hierarchical summaries, graph links, agentic approaches). The only reliable path: define metrics, build gold evals, run controlled experiments, then pick the technique(s) that improve your objective.

---

# 2 — Core principles (short)

- **Experiment first:** set hypotheses, define metrics, run experiments.
    
- **Measure end-to-end:** evaluate retrieval and final generation together (not just retrieval similarity).
    
- **Keep the pipeline simple:** add complexity only when a simpler approach fails.
    
- **Make decisions reproducible:** log seeds, model versions, retrieval parameters, prompts.
    
- **Fail fast:** isolate components (chunking, embeddings, reranker) and ablate.
    
- **Human-in-the-loop:** use human evals for hallucination and fidelity checks.
    

---

# 3 — Glossary (concise)

- **Chunking / Splitters:** strategies to split source documents into retrievable pieces.
    
- **Semantic chunking:** split by meaning (sections/ideas), not by arbitrary length.
    
- **Encoder / Embedding model:** model mapping text (or image+text) to vectors.
    
- **Vector DB / datastore:** FAISS, Pinecone, Milvus, etc.
    
- **Query rewriting / query pre-processing:** rewrite user queries to be retrieval-friendly.
    
- **Query expansion:** generate multiple related queries to increase recall.
    
- **Reranking:** reorder retrieved results by relevance using another model (LLM or supervised).
    
- **Hierarchical RAG:** multi-level summaries and rollups to handle wide-scope questions.
    
- **Graph RAG:** use relationships/graph DB (or metadata) to fetch related chunks.
    
- **Agentic / Genetic RAG:** let an LLM orchestrate retrieval + tools (iterative, adaptive).
    
- **Document pre-processing (documentary writing):** rewrite docs so their vectors match likely queries.
    

---

# 4 — The 10 techniques (detailed, actionable)

For each: what it is, when to try, how to test, pros/cons, quick implementation notes.

## 1) Chunking R&D

- **What:** Try different text splitters & params (fixed-length, sentence, paragraph, semantic).
    
- **When to try:** Any time retrieval is noisy or answers mix multiple topics.
    
- **How to test:** Baseline = current chunker. Measure recall@k, precision@k, and final QA accuracy.
    
- **Pros/Cons:** Simple, immediate gains; but bad chunking causes context noise or fragmentation.
    
- **Notes:** Use semantic chunking when documents are logically structured (sections, phases). Keep chunk metadata (title, source, offsets).
    

## 2) Encoder selection

- **What:** Try different embedding models (text-only; image+text multi-modal) and tuning (pooling).
    
- **When:** If retrieval mismatches queries or multimodal sources exist.
    
- **How to test:** Use labeled Q→relevant-chunk pairs to compute recall@k, MRR. Also end-to-end QA.
    
- **Pros/Cons:** Big effect; but some multi-modal encoders are hit-and-miss. Consider captioning images then embedding text.
    
- **Notes:** Keep dimensionality and latency in mind; test on a realistic query set.
    

## 3) Prompt engineering (static context)

- **What:** Improve the LLM prompt that consumes retrieved chunks (fixed context, instruction, current date, system persona, constraints).
    
- **When:** Almost always — cheap wins.
    
- **How to test:** A/B final answer quality and hallucination rate.
    
- **Pros/Cons:** Low cost, big impact. Beware token budgets.
    
- **Notes:** Keep a shared prompt template used across experiments; include "source citations" and "answer short/long" modes.
    

## 4) Document pre-processing (documentary writing)

- **What:** Rewrite documents into retrieval-friendly text before vectorization—semantic chunking + rephrase tables/structured data into narrative or summary.
    
- **When:** When documents are structured (tables, CSVs, PDFs) or mismatched to query style.
    
- **How to test:** Compare retrieval quality on queries targeting those docs; end-to-end QA.
    
- **Pros/Cons:** Powerful for tables/structured data; costs preprocessing time. Don't misuse LLMs for simple format conversion—use proper parsers first.
    
- **Notes:** Pipeline: parse PDF → convert to markdown/text with robust libs → optionally LLM rewrite to query-friendly text → embed.
    

## 5) Query rewriting / pre-processing

- **What:** Reformat/expand the user's question into a retrieval-friendly query (use conversation history).
    
- **When:** When users ask short, follow-ups, or ambiguous queries.
    
- **How to test:** Compare retrieval recall and final QA quality with/without rewriting.
    
- **Pros/Cons:** Improves match; watch LLM hallucinated added info.
    
- **Notes (prompt):** "Given conversation context X and user Q, rewrite Q into a standalone search query optimized for KB lookup."
    

## 6) Query expansion

- **What:** Produce multiple queries per user question and retrieve for each (increase recall).
    
- **When:** When single queries miss relevant docs (low recall).
    
- **How to test:** Measure recall@k (aggregated across expanded queries) and downstream QA.
    
- **Pros/Cons:** Raises recall but increases retrieved set size → need reranking.
    
- **Notes:** Often pair with reranking and deduplication.
    

## 7) Reranking

- **What:** Take all retrieved chunks and reorder them by relevance (LLM cross-encoder or smaller supervised model).
    
- **When:** Large retrieved sets, noisy top-k, or after query expansion.
    
- **How to test:** Reranker recall/precision and impact on final answer quality.
    
- **Pros/Cons:** Dramatic reduction of context pollution; extra compute.
    
- **Notes (prompt):** Give reranker only the role of ordering; avoid asking it to answer.
    

## 8) Hierarchical RAG (summaries at multiple rollups)

- **What:** Maintain summaries at multiple granularities (doc, collection, domain) and search them first, then drill to detail.
    
- **When:** Questions span many docs (aggregate queries like “how many…”, overviews).
    
- **How to test:** Hard-to-answer aggregate queries; compare to naive retrieval.
    
- **Pros/Cons:** Helps cross-document queries; building good rollups is manual/hacky.
    
- **Notes:** Keep rollup metadata about the summarization method and date.
    

## 9) Graph RAG

- **What:** Use relationships (graph DB or metadata links) to fetch related chunks (one/two hops).
    
- **When:** When data is inherently relational (employees/managers, products/components).
    
- **How to test:** Use relational QA tasks; measure accuracy on relationship queries.
    
- **Pros/Cons:** Powerful for relationship queries; graph DBs add complexity. Often metadata linking suffices.
    
- **Notes:** If using a graph DB, ensure sync between vector store and graph nodes.
    

## 10) Agentic / “Genetic” RAG

- **What:** Give an LLM tools (vector search, SQL, file search) and let it orchestrate retrieval adaptively (iterative tool calls).
    
- **When:** When static pipelines fail for complex multi-step research tasks or where flexibility matters.
    
- **How to test:** Complex retrieval tasks and long-horizon queries; measure success rate and stability over runs.
    
- **Pros/Cons:** Can find answers where pipelines fail; less predictable, harder to reproduce.
    
- **Notes:** Add strict timeouts, tool call limits, and monitoring. Use for high-value or investigational features.
    

---

# 5 — Mind-map (textual, full hierarchical)

Use this as a navigable checklist or architecture outline.

```
RAG PLAYBOOK
├─ Core Principles
│  ├─ Experimentation / metrics
│  ├─ Simplicity first
│  └─ Reproducibility & logging
├─ Data ingestion
│  ├─ File parsing (PDF/Word → Text/Markdown)
│  ├─ Document pre-processing
│  │  ├─ Semantic chunking
│  │  └─ Documentary rewrite (tables → narrative)
│  └─ Metadata extraction (titles, authors, dates, relations)
├─ Embeddings & Encoders
│  ├─ Choose encoder (text-only / multimodal)
│  ├─ Dimensionality & normalization
│  └─ Strategy: direct vs. caption+text
├─ Index & Vector DB
│  ├─ Vector store (FAISS/Milvus/Pinecone)
│  ├─ Metadata store (same or external)
│  └─ Sync with graph DB (optional)
├─ Query processing
│  ├─ Query rewriting (context → standalone query)
│  ├─ Query expansion (multiple queries)
│  └─ Safety filters / user intent detection
├─ Retrieval
│  ├─ k retrieval per query
│  ├─ deduplication
│  └─ merge across queries
├─ Reranking & Filtering
│  ├─ Reranker (LLM or cross-encoder)
│  ├─ Precision cutoff (top N)
│  └─ source scoring / trust metrics
├─ Composition for LLM
│  ├─ Prompt template (system + constraints)
│  ├─ include sources + citations
│  └─ token budget management
├─ Advanced techniques
│  ├─ Hierarchical RAG (rollups)
│  ├─ Graph RAG (relationships)
│  └─ Agentic RAG (tool-using LLM)
└─ Evaluation & Monitoring
   ├─ Golden QA dataset
   ├─ Retrieval metrics (recall@k, MRR, precision@k)
   ├─ End-to-end metrics (Exact match, F1, answer correctness)
   ├─ Hallucination rate (human eval)
   └─ Production telemetry (latency, errors, stale data)
```

---

# 6 — Practical playbook — build → evaluate → iterate (step-by-step)

1. **Define objective & metrics**
    
    - Example objectives: factual QA accuracy, extraction correctness, summarization fidelity.
        
    - Metrics: end-to-end QA accuracy (primary), recall@k, precision@k, MRR, hallucination rate, latency.
        
2. **Collect golden evals**
    
    - 50–2,000 curated Q/A pairs covering common & edge cases.
        
    - Include follow-ups, ambiguous queries, and cross-doc aggregation queries.
        
3. **Baseline**
    
    - Implement a minimal pipeline: parser → simple chunker → embeddings (a good default) → vector DB → top-k retrieval → LLM with a basic prompt.
        
    - Log everything.
        
4. **Hypothesis list**
    
    - Example: “Semantic chunking will increase recall@5 for multi-section docs” or “Reranking lowers hallucination by 10%”.
        
5. **Experiment suite**
    
    - Run controlled experiments: vary one thing at a time (chunking, encoder, reranker).
        
    - Use same seed & queries. Record retrieval metrics + final answer metrics.
        
6. **Ablation & logging**
    
    - Turn components on/off to measure marginal improvement.
        
    - Store retrieved chunk IDs and prompt input for reproducibility.
        
7. **Human eval**
    
    - For hallucination and nuance, do a small human evaluation sample (10–50 items) with clear rubrics.
        
8. **Productionize**
    
    - Harden components: caching, timeouts, rate limits, telemetry (errors, latency, freshness).
        
    - Add metadata versioning and backward compatibility for embeddings and rollups.
        
9. **Monitor & iterate**
    
    - Track drift: embedding model updates, stale docs, decreasing metric trends.
        
    - Rerun golden evals periodically.
        

---

# 7 — Templates & prompt recipes (copy-paste ready)

### A: Document pre-processing prompt (LLM rewrite)

```
You are a text rewriter for a knowledge base. Input: raw document text.
Task: split the text into meaningful chunks. For each chunk produce:
- title (3–6 words),
- 1-sentence summary,
- the chunk body (concise, readable, suited for search).
Return a JSON array: [{title, summary, body}].
Do not invent facts; preserve dates and numbers. Keep each body < 300 tokens.
```

### B: Query rewriting (context → retrieval query)

```
Given conversation history H and user question Q, rewrite Q as a standalone, explicit search query optimized for matching knowledge base documents. Include keywords, synonyms, and clarifying details from H. Return only the rewritten query.
```

### C: Query expansion (generate multiple queries)

```
Given user question Q, generate 3 concise search queries that capture different plausible phrasings and related angles to increase retrieval recall. Return as a JSON list of strings.
```

### D: Reranker instruction (LLM)

```
You are a relevance judge. Given a user question and a list of candidate document chunks, rank them by relevance to the question. Output the list of chunk IDs in order from most to least relevant. Do not answer the user's question; only rank.
```

### E: Final answer prompt (LLM consumer)

```
System: You are an assistant that answers using only the provided context. If information is not present, say "I don't know" or ask to clarify. Cite sources inline by [source_id]. Keep answer concise (max 250 words) and list which sources were used.

User Query: {Q}
Context chunks (ordered): {C1, C2, ...}
Constraints: {explicit constraints, date, persona}
```

---

# 8 — Evaluation checklist & metrics (operational)

- **Retrieval metrics:** recall@k, precision@k, MRR, average distance.
    
- **End-to-end metrics:** exact match / F1 for factual QA; ROUGE/ BLEU for summarization (careful).
    
- **Human metrics:** hallucination rate (binary), factual error severity (0–3), usefulness (1–5).
    
- **Latency & Cost:** avg runtime per query, tokens consumed, compute cost for reranking/agentic loops.
    
- **Robustness:** variance across runs (for agentic approaches).
    

---

# 9 — Troubleshooting cheatsheet (common problems & fixes)

- **Answers drift / hallucinate:** tighten prompt constraints, reduce context noise (rerank, reduce k), add "answer only from sources" instruction.
    
- **Missing results for simple questions:** increase recall with query expansion, check chunking (too big → misses), check embedding mismatch.
    
- **Cross-document aggregation fails:** build hierarchical rollups/summaries or craft an extractor to precompute aggregates.
    
- **Image content not found:** try captioning images then embedding captions, or test a multimodal encoder.
    
- **Non-repeatability (agentic RAG):** fix random seeds, set tool call caps, or move to deterministic pipelines for production.
    
- **Slow production latencies:** reduce reranker model size, lower k, cache frequent queries and intermediate reranker outputs.
    

---

# 10 — Decision heuristics — which technique to try first

- **Retrieval seems irrelevant / low recall:** try encoder selection + query rewriting.
    
- **Top retrieved items are noisy / wrong order:** reranking.
    
- **Tables / numbers are poorly retrieved:** document pre-processing: convert tables → narrative or summary.
    
- **Cross-document (aggregate) queries fail:** hierarchical rollups.
    
- **Users ask follow-ups / pronoun references:** query rewriting.
    
- **Data is relational:** metadata linking and graph RAG.
    
- **One-off research tasks or creative exploration:** agentic/agentic RAG (with safety guardrails).
    

---

# 11 — Minimal experiment matrix (recommended)

Rows = techniques; columns = metrics. Run each row vs baseline.

|Technique|Recall@5|QA Accuracy|Hallucination|Latency|
|---|--:|--:|--:|--:|
|Baseline simple chunker + embed|x|x|x|x|
|+ Semantic chunking|✓|✓|?|~|
|+ Query rewriting|✓|✓|?|~|
|+ Query expansion (3x)|↑recall|↑maybe|↓?|↑|
|+ Reranker|↔recall|↑accuracy|↓|↑|
|+ Doc preproc (tables→text)|↔|↑|↓|↑|
|+ Hierarchical rollups|↑ for aggregates|↑|↓|↑|
|+ Agentic|↑complex tasks|↑?|↑variance|↑↑|

(Run and fill values for your dataset.)

---

# 12 — Production and governance tips

- Version embeddings and prompt templates. Keep lineage of vector rebuilds.
    
- Maintain a small test suite run on each change.
    
- For agentic systems, cap iterations and require human signoff for high-risk answers.
    
- Expose source citations + confidence scores to users.
    
- Monitor for stale docs and schedule re-indexing.
    

---

# 13 — Quick pseudo-pipelines (illustrative)

**Simple pipeline**

```
parse documents → semantic chunker → embed chunks → store in vector DB (+metadata)
user query → query rewriting → embed query → retrieve top-k → rerank → send top N to LLM with prompt → answer + citations
```

**Agentic pipeline**

```
user query → orchestrator LLM (has tools: vector search, SQL, file search)
orchestrator issues tool calls iteratively → collects findings → synthesizes answer → returns
```

---

# 14 — Final advice 

Treat RAG as an experimental toolkit, not a collection of brand names. Start simple, measure end-to-end, and only add complexity when you have a measurable problem that the complexity addresses. Keep golden evaluations, automate experiments, and document every change. When in doubt: improve chunking, test encoders, and add reranking.
