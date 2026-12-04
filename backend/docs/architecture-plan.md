# Architecture & Phased Execution Plan

## 1. End-to-End Target Architecture
1. **Source Database (MySQL):** Binlog-enabled relational tables (starting with `scf_core.adhoc_fees`).
2. **CDC Ingestion (Debezium + Kafka Connect):** Streams row-level changes (`op`: `c`, `u`, `d`) with `before`/`after` payloads and binlog metadata (`source`).
3. **Streaming Backbone (Apache Kafka in KRaft Mode):** Buffers topic events (e.g., `mysql-src.scf_core.adhoc_fees`) and decouples producers from downstream consumers.
4. **Phase 1 — Stream Processing & Local Target DB (Apache Flink):** Normalizes fields (such as epoch-day dates and decimal/string amounts), handles updates/deletes cleanly, and writes idempotent records to a local target DB.
5. **Phase 2 — Kafka Stabilization:** Validates topic configuration, partitioning, retention, and consumer group offsets before layering on vector indexing.
6. **Phase 3 — Deterministic RAG Layer:** Formats normalized records into deterministic text chunks + metadata payloads, generates embeddings via local Ollama, and upserts into Qdrant.

## 2. Why Flink -> Target DB Comes Before RAG
- **Validates State & Mutations First:** Financial ledger rows change over time (`INSERT` -> `UPDATE` -> `DELETE`). Proving idempotent transformations and relational writes in Flink first avoids polluting vector indices with unnormalized or noisy intermediate states.
- **Isolates Failure Modes:** Separating CDC/Flink state bugs from embedding/retrieval tuning makes debugging faster and cleaner.

## 3. Resource Guardrails (8 GB RAM / 256 GB SSD / i5 7th Gen)
- **Stage Workloads:** Do not run Kafka/Connect, Flink, Qdrant, and heavy Ollama embedding batches all at full tilt at once on 8 GB RAM.
- **Keep Parallelism Low:** Use low Flink parallelism (`1`–`2`) and modest memory limits during local development.
- **Monitor SSD Headroom:** Periodically prune unused container images/stopped containers and check free disk space on the 256 GB SSD.
