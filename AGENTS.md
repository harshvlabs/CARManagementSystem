# Polaris CAR contributor instructions

- Keep the modular monolith dependency direction documented in ARCHITECTURE.md. Domain is framework-independent. API controllers use application contracts.
- Use nullable C# 14 and strict TypeScript. Keep routes and DTO wire names synchronized. Use dependency injection for infrastructure adapters and leave unimplemented features unregistered.
- Require a CAR role on protected routes. Use server-derived identities, HTTPS, ProblemDetails, and optimistic concurrency. Keep attachments private. Never commit credentials, private keys, or real data.
- Use the team module boundaries in docs/TEAM-ALLOCATION.md. The technical lead reviews changes to wire contracts, schema, and shared startup.
- Run `dotnet build backend/Polaris.CAR.sln` and `dotnet test backend/Polaris.CAR.sln` from the root. Run `npm ci`, `npm run build`, and `npm test -- --watch=false` in the Angular project.
- Review AI-generated code and generated SQL manually. Check access control, data handling, and error paths against the requirements before merging. Report tests skipped and why.

