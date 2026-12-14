# Angular Frontend (`document-rag-ui`)

The **DocumentRAG Frontend** is a standalone **Angular** single-page application built with reactive **Signals**, TypeScript, and SCSS. It provides an interactive workspace for uploading documents, monitoring ingestion status, running top-$K$ semantic searches, and inspecting retrieved passages with full vector-scoring transparency.

---

## Architecture & Project Structure

The frontend lives under `src/Frontend/document-rag-ui` and uses Angular's standalone component architecture without `NgModule` boilerplate:

```text
src/Frontend/document-rag-ui/src/app/
├── models/
│   └── document-rag.models.ts        # Shared TypeScript interfaces (DocumentItem, SearchResultChunk)
├── services/
│   └── document-rag-api.service.ts   # Typed HttpClient wrapper for /api/documents and /api/search
├── components/
│   └── semantic-search/              # Standalone top-K semantic search widget
│       ├── semantic-search.component.ts
│       ├── semantic-search.component.html
│       └── semantic-search.component.scss
├── app.component.ts                  # Root standalone component (Questions & Sources views)
├── app.html                          # Main template using Angular control flow (@if, @for)
└── app.scss                          # Component-scoped dark-mode styling

```

---

## Key Capabilities

* **Reactive State with Angular Signals:** Replaces manual RxJS `BehaviorSubject` boilerplate with fine-grained `signal()` state (`messages`, `documents`, `selectedDocument`, `searching`, `uploading`, `loadingText`), ensuring predictable change detection across asynchronous API calls.
* **Transparent Vector Retrieval Metrics:** Displays `cosineDistance` (`1.4-4`), `similarityScore` (`1.4-4`), and normalized match percentage (`1.1-1%`) inline before each retrieved document title so ranking behavior is immediately inspectable.
* **Timestamped Q&A Session Log:** Automatically stamps each submitted user query with a localized date/time prefix (`pt-PT`) for clear session auditability.
* **Document Ingestion & Source Traceability:**
* **Questions Tab:** Renders ranked passage cards with formatted titles, normalized whitespace quotes, score badges, and clickable source citation pills (`fileName` + page number).
* **Sources Tab:** Lists uploaded files (`.pdf`, `.txt`, `.md`, `.docx`), polls/displays ingestion readiness (`DocumentStatus`), and opens an inline raw-text preview pane when clicking a document or jumping from a chat citation.



---

## Core Components & State Model

### `App` (`app.component.ts`)

Acts as the primary shell managing two tabs (`'questions' | 'sources'`):

* **Query Execution (`sendQuestion`):** Appends a timestamped `ChatTurn` (`role: 'user'`) to `messages()`, invokes `DocumentRagApiService.search({ query, topK: 5 })`, filters noise chunks (`content.trim().length > 2`), and renders structured `SearchChunkResult[]` cards.
* **Cross-Tab Citation Navigation (`openSourceFromChunk`):** Switches to the `sources` tab and selects the matching `DocumentItem` by `documentId` or `fileName`.
* **Upload & Status Mapping (`onFileSelected`, `isReady`):** Uploads multipart files to the API and maps backend `DocumentStatus` values (`4` / `'Indexed'`) to UI readiness badges.

### `SemanticSearchComponent` (`semantic-search.component.ts`)

A self-contained standalone search component supporting configurable `topK` bounds (`1`–`50`), distance quality classification (`High`, `Moderate`, `Low` match thresholds), and score formatting helpers.

```