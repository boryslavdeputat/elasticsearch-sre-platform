# 2027 update: search in the AI era

This repo covers the SRE foundations of Elasticsearch and OpenSearch: shard strategy, ILM and ISM, snapshots, rolling upgrades. In 2027 most new search traffic is retrieval for AI systems, and that changes what the cluster is asked to do. Indexes now carry embeddings next to text, queries blend keyword and vector ranking, and the consumer is often a language model that cannot tell you the results were bad. This document extends the existing guidance to hybrid search and RAG workloads.

## 1. Hybrid search: BM25 plus vector

Neither ranking method wins alone. BM25 catches exact terms, codes, and names that embeddings blur; vector search catches paraphrase and intent. Production RAG systems run both and fuse the results.

- Index text fields and a `dense_vector` field in the same document. One index, one retrieval call, no cross-system joins at query time.
- Fuse rankings with reciprocal rank fusion (RRF), which Elasticsearch and OpenSearch both support in hybrid queries. It needs no score normalization between the two very different score scales, which is why it survives contact with production.
- Keep a pure BM25 fallback path. When the embedding service is down, degraded keyword search beats a hard failure for most products.
- Tune the candidate counts deliberately: the kNN side returns its top k per shard, the text side its top hits, and fusion picks from both. Raising k improves recall and costs latency; measure both, using the retrieval quality checks in section 5.
- Watch query latency per side. Vector queries on large segments behave differently from term queries, and the shard sizing rules in `docs/SHARD_STRATEGY.md` still apply to the merged result.

## 2. Embeddings pipelines and index design for RAG

The index design decisions that matter most now happen before the first document is indexed.

- Fix the embedding model and its dimension per index, and record both in the index metadata or a companion registry. Vectors from different models are not comparable; mixing them silently corrupts ranking quality.
- Choose chunking as an index design decision: chunk size, overlap, and which metadata (source, tenant, timestamps, permissions) rides on every chunk. Retrieval quality problems are usually chunking problems wearing a ranking costume.
- Use an ingest pipeline or an external embedding service, and make the choice consciously. In-cluster inference keeps data local and couples cluster load to embedding throughput; an external service scales independently and adds a network dependency. Either way, embeddings generation is a bulk workload: route it through the same bulk indexing discipline as any large ingest.
- Plan for re-embedding. Model upgrades mean rebuilding every vector. Design index aliases and versioned index names (for example `docs-v3-embed2`) so a full rebuild happens beside the live index and the alias flips when quality checks pass, the same alias pattern used for reindexing today.
- For very large corpora, consider scalar quantization or disk-based vector storage to cut memory cost, and validate the recall impact on your own golden set before adopting it.

## 3. ILM for embedding-heavy indices

The lifecycle in `docs/ILM_ISM.md` (hot, warm, cold, delete) still works, but embedding-heavy indices change the numbers.

- Vector data inflates index size well beyond the source text. A corpus that fit the old rollover targets (for example 40 GB or 1 day) may now roll over several times faster. Recalculate rollover by shard size and heap pressure, not by habit, and recheck against `docs/SHARD_STRATEGY.md`.
- Force-merge cautiously. Merging read-only indices is already the rule in this repo; with vectors, merges also rebuild the vector graphs, which is expensive. Merge in the warm phase, not during peak ingest.
- Cold and frozen tiers are a good home for stale embeddings, but test restore and search latency on vector queries specifically. Searchable snapshots behave differently when the query has to load vector structures.
- Deletion policy is a quality policy: when source documents are deleted or corrected, their chunks and vectors must age out on the same schedule. An ILM gap here becomes a RAG system confidently quoting deleted content.
- Keep embedding model generations separated by index so lifecycle rules can retire an old model generation in one delete step.

## 4. The cost of vector storage

Vectors are the dominant storage and memory cost in an AI search cluster. Make the cost visible before it makes itself visible.

- Do the arithmetic per index: documents times dimensions times bytes per float, times replicas, plus graph overhead. A 1536-dimension float vector is about 6 KB per document before any index structure; a million documents is gigabytes of vector data alone, and it prefers RAM or fast disk.
- Replicas multiply vector cost exactly like they multiply text cost, but the working set is larger, so the hot tier grows first. Size the hot tier for vectors, not for the text you are used to.
- Quantization is the main cost lever: int8 scalar quantization typically cuts vector memory by roughly 4x with a small recall cost. Measure recall on your golden set and decide with data.
- Not every corpus needs vectors forever. Tie vector retention to the lifecycle in section 3: text can outlive its embeddings when a use case retires.
- Track cost per index and per tenant (see section 6) so one team's re-embedding habit does not become everyone's cluster bill.

## 5. Observability for retrieval quality

Cluster health being green says nothing about whether retrieval is good. `scripts/cluster_health.py` covers the cluster; add a quality layer next to it.

- Maintain a golden set: fixed queries with known relevant documents. Run it on a schedule and after every change to embeddings, chunking, or fusion, and track recall at k and the rank of the first relevant hit over time.
- Log retrieval separately from generation: which documents were retrieved, their fused scores, and which ones the model actually cited. When an answer is wrong, this tells you whether retrieval failed or generation failed, and the fixes are completely different.
- Watch operational signals that predict quality problems: kNN latency percentiles, vector query errors, segment counts on vector-heavy shards, and embedding pipeline lag (documents indexed without vectors are invisible to hybrid search).
- Alert on golden set regression like an SLO burn. A silent embedding model change by a vendor is a real incident class now; the golden set is how you catch it.

## 6. Security: tenant isolation in RAG

In RAG, the index is an authorization boundary. The model will happily summarize any document retrieval hands it, so retrieval must enforce what the user is allowed to see.

- Filter by tenant and permissions at query time, inside the search request, never by post-filtering results in application code after retrieval. Post-filtering leaks through counts, scores, and the documents that slip into the prompt.
- Carry the permission metadata on every chunk at index time (section 2), because the chunk is what gets retrieved and quoted.
- Use document-level security where the platform supports it, or strict filtered queries with tenant ids from the authenticated session. Never accept a tenant id from the request body as proof of anything.
- Treat embeddings as data, not as anonymization. Embeddings can leak information about their source text; give vector indexes the same access controls, encryption, and snapshot protection as the source documents, following the snapshot practices in `docs/SNAPSHOT_RESTORE.md`.
- Audit retrieval: log who retrieved which documents through the AI layer. When a user reports seeing content that is not theirs, this log is the investigation.
- Test isolation like a feature: seed two tenants with similar content, query as one, and assert zero cross-tenant chunks in results. Run it in CI for the search layer, not as a manual check.

## Checklist

- [ ] Hybrid queries in production with RRF fusion and a BM25 fallback path
- [ ] Embedding model and dimension fixed per index, with versioned index names and alias based rebuilds
- [ ] ILM or ISM policies recalculated for vector index sizes, with deletion aligned to source document lifecycle
- [ ] Vector storage cost calculated per index, with quantization evaluated against a golden set
- [ ] Golden set retrieval checks running on a schedule, with retrieval and generation logged separately
- [ ] Tenant and permission filters enforced inside the search request, with automated cross-tenant isolation tests
