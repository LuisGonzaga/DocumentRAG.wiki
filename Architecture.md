## Architecture & Domain Model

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
```

## Solution Modules

| Project                        | Path                                              | Responsibility                                                                 |
|--------------------------------|---------------------------------------------------|--------------------------------------------------------------------------------|
| **DocumentRAG.Domain**         | `src\Backend\DocumentRAG.Domain`                  | Core domain entities (`Document`, `DocumentChunk`) and lifecycle state machine (`DocumentStatus`). Zero external infrastructure dependencies. |
| **DocumentRAG.Application**    | `src\Backend\DocumentRAG.Application`             | Service interfaces (`IFileStorageService`, `IDocumentTextExtractor`, `ITextChunker`, `IEmbeddingGenerator`) and messaging contracts (`DocumentUploadedEvent`). |
| **DocumentRAG.Infrastructure** | `src\Backend\DocumentRAG.Infrastructure`          | EF Core `DocumentRagDbContext` (pgvector), migrations, `LocalFileStorageService`, `SlidingWindowTextChunker`, `OllamaEmbeddingGenerator`, `DeterministicEmbeddingGenerator`, and `AddInfrastructure` DI setup. |
| **DocumentRAG.Api**            | `src\Backend\DocumentRAG.Api`                     | REST endpoints (`DocumentsController`, `SearchController`), multipart upload validation, query embedding dispatch, and MassTransit publisher configuration. |
| **DocumentRAG.Worker**         | `src\Backend\DocumentRAG.Worker`                  | Background host running `DocumentUploadedEventConsumer` to process queued documents into indexed vector chunks. |
| **DocumentRAG.UnitTests**      | `tests\DocumentRAG.UnitTests`                     | xUnit unit tests covering chunking boundaries, deterministic embeddings, and domain entity invariants. |
| **DocumentRAG.IntegrationTests** | `tests\DocumentRAG.IntegrationTests`            | xUnit end-to-end API tests using `WebApplicationFactory<Program>` and `IntegrationTestFactory` against live PostgreSQL, RabbitMQ, and Ollama. |

## Domain Entities

### Document (`documents` table)
Tracks document metadata and lifecycle:
- `Id`, `FileName`, `ContentType`, `FileSizeBytes`, `StoragePath`
- Lifecycle timestamps: `CreatedAtUtc`, `ProcessedAtUtc`
- `Status`, `ErrorMessage`

### DocumentChunk (`document_chunks` table)
Stores segmented text and embeddings:
- `Id`, `DocumentId`, `PageNumber`, `ChunkIndex`, `Content`
- `Embedding` — 768-dimensional vector (`vector(768)`)

## Document Status State Machine (`DocumentStatus`)

```text
Uploaded ──► Extracting ──► Chunking ──► Embedding ──► Indexed
   │             │             │             │
   └─────────────┴─────────────┴─────────────┴───────► Failed
```

| Status       | Description |
|--------------|-------------|
| **Uploaded** | File persisted to `Storage:LocalPath`, database row inserted, and `DocumentUploadedEvent` published to RabbitMQ. |
| **Extracting** | Worker reads the file from shared storage and extracts raw text via `IDocumentTextExtractor`. |
| **Chunking** | Extracted text is split into overlapping segments via `SlidingWindowTextChunker`. |
| **Embedding** | Chunks are vectorized into 768-float embeddings via `OllamaEmbeddingGenerator` (`nomic-embed-text`). |
| **Indexed**  | `DocumentChunk` rows are saved to PostgreSQL and `ProcessedAtUtc` is recorded. |
| **Failed**   | Any exception during extraction, chunking, or embedding transitions the document to `Failed` and populates `ErrorMessage`. |

