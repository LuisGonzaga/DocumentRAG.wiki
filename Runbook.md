```markdown
# Running DocumentRAG Services & Tests

## Start DocumentRAG.Api and DocumentRAG.Worker

Run each service in a **separate PowerShell terminal**:

### Terminal 1: HTTP API
```powershell
dotnet run --project .\src\Backend\DocumentRAG.Api\DocumentRAG.Api.csproj
```

### Terminal 2: Background Ingestion Worker
```powershell
dotnet run --project .\src\Backend\DocumentRAG.Worker\DocumentRAG.Worker.csproj
```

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

## Troubleshooting

### MSB3026 DLL File Lock on Build/Test
Stop any running API instance before running `dotnet test`:

```powershell
Get-Process -Name "DocumentRAG.Api" -ErrorAction SilentlyContinue | Stop-Process -Force
```

### Document Stuck in "Uploaded" Status
- Verify that `DocumentRAG.Worker` is running
- Confirm it is connected to `rabbitmq://localhost/`
- Ensure it uses the **exact same** `Storage:LocalPath` as `DocumentRAG.Api`

### Search Returns Empty Results
- Confirm documents have reached **Indexed** status (`chunkCount > 0`)
- Verify that Ollama (`http://localhost:11434`) has the `nomic-embed-text` model loaded
```