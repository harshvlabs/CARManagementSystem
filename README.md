# Polaris CAR

Phase 1 foundation for the Corrective Action Request hackathon. The Angular demo uses the supplied synthetic records. The API exposes the versioned contracts, authorization boundary, and health endpoint. CAR operations and sign-in are slated for Phase 2.

## Quick start

Prerequisites are the .NET 10 SDK, Node.js 26.x with npm, and SQL Server for persistence and the optional demo bootstrap. The UI demo runs independently of SQL Server and the API. See [development setup](docs/DEVELOPMENT-SETUP.md) for connections, database setup, and seeding.

Start the UI from the repository root.

```powershell
cd frontend/polaris-car-ui
npm ci
npm start
```

Open http://localhost:4200 and select **Open demo workspace**. For API mode use `npm start -- --configuration api-local` and trust the backend HTTPS development certificate in Node.

Start the API from the repository root in a separate terminal.

```powershell
dotnet dev-certs https --trust
dotnet run --project backend/src/Polaris.CAR.API --launch-profile https
```

Swagger UI is at https://localhost:7074/swagger and liveness is at https://localhost:7074/health.

```powershell
dotnet build backend/Polaris.CAR.sln
dotnet test backend/Polaris.CAR.sln
cd frontend/polaris-car-ui
npm run build
npm test -- --watch=false
```

See [architecture](docs/ARCHITECTURE.md), [API contracts](docs/API-CONTRACTS.md), [database design](docs/DATABASE-DESIGN.md), [implementation status](docs/IMPLEMENTATION-STATUS.md), [team allocation](docs/TEAM-ALLOCATION.md), and [Phase 2 tasks](docs/PHASE-2-TASKS.md).

