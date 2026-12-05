# API Reference

**Base URL** (local development): configured in `DocumentRAG.Api` `launchSettings.json`.

---

## `GET /api/documents`

Returns all documents ordered by `CreatedAtUtc DESC`, including the aggregated count of indexed chunks per document.

### Response (`200 OK`)

```json
[
  {
    "id": "e1aa3aee-2ee7-4eb0-ae2d-1f6467d10cdf",
    "fileName": "architecture-notes.txt",
    "contentType": "text/plain",
    "fileSizeBytes": 4096,
    "status": "Indexed",
    "createdAtUtc": "2026-12-05T02:00:00Z",
    "chunkCount": 4
  }
]
```

---

## `POST /api/documents`

Uploads a document using `multipart/form-data`, persists it via `LocalFileStorageService` (with path-traversal protection), creates a `Document` record in `Uploaded` status, and publishes a `DocumentUploadedEvent` to RabbitMQ.

### Request

- **Content-Type**: `multipart/form-data`
- **Form Field**: `file` (required, non-empty file)

### Responses

| Status Code              | Description                                      |
|--------------------------|--------------------------------------------------|
| `200 OK` / `201 Created` / `202 Accepted` | Document accepted, stored, and queued for background ingestion. |
| `400 Bad Request`        | Missing or empty file payload.                   |

---

## `POST /api/search`

Embeds the incoming natural-language query using Ollama (`nomic-embed-text`) and executes a pgvector cosine distance (`<=>`) similarity search across indexed chunks (`WHERE Embedding IS NOT NULL`).

### Request (`application/json`)

```json
{
  "query": "semantic vector search",
  "topK": 5
}
```

### Responses

#### `200 OK`
Ranked list of matching chunks ordered by ascending cosine distance (`<=>`):

```json
[
  {
    "id": "8c1f2a10-4b9c-4d2e-9a1b-3c4d5e6f7a8b",
    "documentId": "e1aa3aee-2ee7-4eb0-ae2d-1f6467d10cdf",
    "fileName": "architecture-notes.txt",
    "pageNumber": 1,
    "chunkIndex": 0,
    "content": "DocumentRAG uses PostgreSQL with pgvector cosine similarity...",
    "distance": 0.1842
  }
]
```

#### `400 Bad Request`
Returned when `query` is empty or whitespace.
