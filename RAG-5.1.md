# RAG 5.1 — Architecture & Changelog

> **Status:** Live on aim-opencode `opencode` branch  
> **Date:** 2026-05-04  
> **Report:** [RAG 5.1 Upgrade Report (docs/)](https://github.com/d3c12yp7012/aim-opencode/blob/opencode/docs/RAG_5.1_UPGRADE_REPORT.md)

## Evolution: RAG 4.0 → 5.0 → 5.1

| Version | Date | Key Innovation |
|---|---|---|
| **RAG 4.0** | Apr 2026 | Surround Method, 1-turn chunking, LLaVA multimodal, Parent-Child summarization |
| **RAG 5.0** | May 2026 | LanceDB migration, Tantivy FTS, EntityIntersection reranker, FlashRank, query rewriting |
| **RAG 5.1** | May 2026 | Speaker-boundary chunking (500-1,500 chars), extraction robustness, calibrated evaluation |

## What Changed Since RAG 4.0

### 1. Vector Store: SQLite BLOBs → LanceDB Columnar

```
RAG 4.0:  SQLite BLOBs → Python deserialize → manual cosine similarity
RAG 5.0+: LanceDB zero-copy columnar → native vector + FTS hybrid query
```

The manual Python loop over SQLite BLOBs was a scaling bottleneck. LanceDB provides native hybrid search (vector + full-text in one query), zero-copy reads, and million-row scale without custom retrieval code.

### 2. Full-Text Search: SQLite FTS5 → Tantivy

```
RAG 4.0:  SQLite FTS5 — regex traps on punctuation, separate query from vector
RAG 5.0+: Tantivy — robust handling, proper noun support, combined with vector search
```

FTS5 would crash on question marks and parentheses. Tantivy handles punctuation natively and supports the `+` prefix for strict inclusion of proper nouns.

### 3. Chunking: Fixed Windows → Speaker-Boundary Granular

```
RAG 4.0:  1-turn chunks (Surround Method)
RAG 5.0:  4,000-character fixed windows → only 16 chunks for entire conversation
RAG 5.1:  Speaker-boundary chunks, 500-1,500 characters → 565 chunks (35x finer)
```

RAG 5.0's coarse chunks diluted embeddings — specific details became mathematical noise. RAG 5.1 splits at speaker boundaries with size limits, producing tightly focused embeddings that isolate individual facts.

### 4. Entity Intersection Reranker

```
RAG 4.0:  No proper noun filtering
RAG 5.0+: EntityIntersectionReranker — detects "Melanie", deletes hits lacking it
```

Prevents "RAG pollution" where semantic hits on "Caroline's" conversation contaminate "Melanie" queries. Ruthlessly deletes semantic results missing mandatory proper nouns found in FTS hits.

### 5. FlashRank Cross-Encoder

```
RAG 4.0:  No re-ranking
RAG 5.0+: FlashRank ms-marco-MiniLM-L-6-v2 — local, offline, re-scores top 50 results
```

MemPalace paid Claude for this. A.I.M. does it locally for free.

### 6. Conversational Query Rewriting

```
RAG 4.0:  Raw query → search
RAG 5.0+: Pronouns resolved ("How do I fix it?" → "How do I fix the LanceDB FTS index?")
```

Uses local `qwen3.5:4b` to rewrite conversational follow-ups into standalone queries, preventing literal pronoun searches.

### 7. Federated → Single-Table Omniscience

```
RAG 4.0:  4 separate SQLite DBs, per-DB search, manual merging
RAG 5.0+: All 4 DBs merged into one LanceDB table with source_db metadata
```

Forces Reciprocal Rank Fusion to calculate token frequencies against the entire digital brain simultaneously.

### 8. Benchmark Validation

| Metric | RAG 4.0 | RAG 5.1 |
|---|---|---|
| LoCoMo V2 IR R@5 | 97.08% | 96.51% |
| LoCoMo V2 Track B (live agent) | Untested | **89.4%** (96.0% adjusted) |
| LongMemEval R@10 | — | 50.60% |

## RAG 5.1 Pipeline Flow

```
User Question
    │
    ▼
generate_tantivy_query()        ← Stopword removal, fuzzy stemming, +prefix
    │
    ▼
LanceDB Hybrid Search            ← Vector (nomic-embed-text) + Tantivy FTS
    │                             Speaker-boundary chunks (500-1500 chars)
    ▼
EntityIntersectionReranker      ← Deletes hits missing proper nouns
    │
    ▼
FlashRank Cross-Encoder          ← Local re-ranker
    │
    ▼
Knowledge Priority + Temporal Decay → Top-K → Agent → [ANSWER]
```

## Cartridge Compatibility

All `.engram` cartridges (RAG 4.0 era) remain compatible. `migrate_from_sqlite()` reads SQLite BLOBs and populates LanceDB. New cartridges can bypass SQLite entirely — ingest structured data directly into LanceDB with domain-appropriate chunking.

## Related Pages

- [[Architecture]] — Fork structure and conflict zones
- [[RAG-and-Search]] — Detailed component reference
- [[Scaffolding]] — New project setup
- [RAG 5.1 Upgrade Report (full)](https://github.com/d3c12yp7012/aim-opencode/blob/opencode/docs/RAG_5.1_UPGRADE_REPORT.md)

Back to [[Home]]
