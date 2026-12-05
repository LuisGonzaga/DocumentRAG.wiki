---

### `API-Reference.md`

```markdown
# API Reference

Base URL (local development): configured in `DocumentRAG.Api` `launchSettings.json`.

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