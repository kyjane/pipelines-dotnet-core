# Devin

Notes for working on pipelines-dotnet-core with [Devin](https://devin.ai).

## Project overview

A sample ASP.NET Core MVC app used to demonstrate building and deploying .NET Core projects with Azure Pipelines.

## Repository layout

- `Controllers/`, `Models/`, `Views/` – MVC app source
- `wwwroot/` – static assets
- `Program.cs`, `Startup.cs` – app entry point and configuration
- `pipelines-dotnet-core.csproj` – project file
- `azure-pipelines.yml` – Azure Pipelines CI definition

## Build and run

```bash
dotnet build
dotnet run
```
