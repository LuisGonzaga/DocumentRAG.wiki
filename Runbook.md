# Developer Runbook & Troubleshooting

## Prerequisites

- **.NET 11 SDK** installed
- **PostgreSQL + `pgvector`**: Running on `localhost:5432` with database `documentrag_db` (`Username=documentrag`) and HNSW support over `vector(768)`
- **RabbitMQ**: Running on `localhost` (`/` virtual host). MassTransit automatically provisions exchanges and queues for `DocumentUploadedEvent`
- **Ollama**: Running on `http://localhost:11434` with the `nomic-embed-text` model (`768` dimensions) pulled:
  ```bash
  ollama pull nomic-embed-text
  ```
- **Shared Local Storage**: Both `DocumentRAG.Api` and `DocumentRAG.Worker` must point to the **same writable** `Storage:LocalPath` directory


## Local Configuration (`appsettings.Development.json`)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=documentrag_db;Username=documentrag;Password=documentrag_dev_pwd"
  },
  "RabbitMq": {
    "Host": "localhost",
    "VirtualHost": "/",
    "Username": "guest",
    "Password": "guest"
  },
  "Storage": {
    "LocalPath": "C:\\Users\\Luis Gonzaga\\source\\repos\\DocumentRAG\\.data\\storage"
  },
  "Embeddings": {
    "Provider": "Ollama",
    "BaseUrl": "http://localhost:11434",
    "Model": "nomic-embed-text",
    "Dimensions": 768,
    "TimeoutSeconds": 60
  }
}
```

---

## Database Migrations

```powershell
cd "C:\Users\Luis Gonzaga\source\repos\DocumentRAG"

dotnet ef database update `
  --project .\src\Backend\DocumentRAG.Infrastructure\DocumentRAG.Infrastructure.csproj `
  --startup-project .\src\Backend\DocumentRAG.Api\DocumentRAG.Api.csproj
```

---

## Starting Services Locally

Run each service in a **separate PowerShell terminal**:

### Terminal 1 – HTTP API
```powershell
dotnet run --project .\src\Backend\DocumentRAG.Api\DocumentRAG.Api.csproj
```

### Terminal 2 – Background Ingestion Worker
```powershell
dotnet run --project .\src\Backend\DocumentRAG.Worker\DocumentRAG.Worker.csproj
```

---

## Running Unit & Integration Tests

> **Important:** Stop any running `DocumentRAG.Api` process before executing `dotnet test` so MSBuild can overwrite compiled DLLs without file locks.

### Unit Tests
(Isolated – no external services required)
```powershell
dotnet test .\tests\DocumentRAG.UnitTests\DocumentRAG.UnitTests.csproj
```

### Integration Tests
(Requires PostgreSQL, RabbitMQ, and Ollama running)
```powershell
dotnet test .\tests\DocumentRAG.IntegrationTests\DocumentRAG.IntegrationTests.csproj
```

---

## Troubleshooting

### MSB3026 – DLL File Lock on Build/Test
Stop any running API instance before running `dotnet test`:

```powershell
Get-Process -Name "DocumentRAG.Api" -ErrorAction SilentlyContinue | Stop-Process -Force
```

### Document Stuck in `Uploaded` Status
- Verify that `DocumentRAG.Worker` is running
- Confirm it is connected to `rabbitmq://localhost/`
- Ensure it uses the **exact same** `Storage:LocalPath` as `DocumentRAG.Api`

### Search Returns Empty Results
- Confirm documents have reached **Indexed** status (`chunkCount > 0`)
- Verify that Ollama (`http://localhost:11434`) has the `nomic-embed-text` model loaded
```