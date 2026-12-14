# DocumentRAG Wiki

**DocumentRAG** is a `.NET 11` Retrieval-Augmented Generation (RAG) backend built as a modular monolith with an asynchronous background ingestion pipeline. It accepts document uploads over HTTP, stores raw files on disk, publishes ingestion events via RabbitMQ, extracts and chunks text in a background worker, computes 768-dimensional vector embeddings via Ollama, and serves cosine-similarity vector searches via PostgreSQL with `pgvector`.

## Key Capabilities

* **Asynchronous Ingestion Pipeline:** Decouples fast HTTP file uploads (`DocumentRAG.Api`) from CPU/network-heavy text extraction, chunking, and embedding generation (`DocumentRAG.Worker`) using MassTransit over RabbitMQ.
* **Vector Similarity Search:** Stores 768-dimensional embeddings in PostgreSQL (`pgvector`) with HNSW cosine similarity indexing (`<=>`) for low-latency top-$K$ semantic retrieval.
* **Pluggable Processing Abstractions:** Isolates storage (`IFileStorageService`), text extraction (`IDocumentTextExtractor`), chunking (`ITextChunker`), and embeddings (`IEmbeddingGenerator`) behind clean application interfaces.

## Wiki Pages

* **[[Architecture]]:** Modular monolith layout, end-to-end data flow, domain entities, and the `DocumentStatus` ingestion state machine.
* **[[API Reference|API-Reference]]:** Endpoint contracts, request/response payloads, and HTTP status codes for `DocumentsController` and `SearchController`.
* **[[Angular]]:** Apliccation frontend.
* **[[Runbook & Troubleshooting|Runbook]]:** Local configuration, EF Core migrations, service startup commands, xUnit testing, and common troubleshooting steps.
