Start DocumentRAG.Api and DocumentRAG.Worker in separate PowerShell terminals:

PowerShell
# Terminal 1: HTTP API
dotnet run --project .\src\Backend\DocumentRAG.Api\DocumentRAG.Api.csproj

# Terminal 2: Background Ingestion Worker
dotnet run --project .\src\Backend\DocumentRAG.Worker\DocumentRAG.Worker.csproj
Running Unit & Integration Tests
Stop any running DocumentRAG.Api process before executing dotnet test so MSBuild can overwrite compiled DLLs without file locks:

PowerShell
# Unit tests (isolated, no external services required)
dotnet test .\tests\DocumentRAG.UnitTests\DocumentRAG.UnitTests.csproj

# Integration tests (requires PostgreSQL, RabbitMQ, and Ollama running)
dotnet test .\tests\DocumentRAG.IntegrationTests\DocumentRAG.IntegrationTests.csproj
Troubleshooting
MSB3026 DLL File Lock on Build/Test: Stop any running API instance before running dotnet test:

PowerShell
Get-Process -Name "DocumentRAG.Api" -ErrorAction SilentlyContinue | Stop-Process -Force
Document Stuck in Uploaded Status: Verify DocumentRAG.Worker is running, connected to rabbitmq://localhost/, and configured with the exact same Storage:LocalPath as DocumentRAG.Api.

Search Returns Empty Results: Confirm documents have reached Indexed status (chunkCount > 0) and that Ollama (http://localhost:11434) has nomic-embed-text loaded.