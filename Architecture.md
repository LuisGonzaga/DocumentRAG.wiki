# Architecture & Domain Model

## End-to-End System Flow

```text
┌───────────────────┐     POST /api/documents      ┌───────────────────┐
│   Angular UI /    │ ───────────────────────────► │  DocumentRAG.Api  │
│   HTTP Client     │ ◄─────────────────────────── │  (ASP.NET Core)   │
└───────────────────┘     GET /api/documents       └─────────┬─────────┘
         │                POST /api/search                   │
         │                                                   ├─► LocalFileStorageService (.data/storage)
         │                                                   ├─► PostgreSQL (documents table)
         │                                                   └─► MassTransit ──► RabbitMQ (DocumentUploadedEvent)
         │                                                                                │
         │                                                                                ▼
         │                                                                      ┌───────────────────┐
         │                                                                      │DocumentRAG.Worker │
         │                                                                      │   (Consumer)      │
         │                                                                      └─────────┬─────────┘
         │                                                                                │
         │                Cosine Distance (<=>)                                           ├─► IDocumentTextExtractor
         └─────────────── Vector Search Query ◄────────── PostgreSQL (pgvector) ◄─────────┼─► SlidingWindowTextChunker
                                                          (document_chunks table)         └─► Ollama (nomic-embed-text)