# AGENTS.md

Sample ASP.NET Core MVC app used by the Azure Pipelines docs. Single project, no solution file.

## 1. Architecture and module structure

- `pipelines-dotnet-core.csproj` – `Microsoft.NET.Sdk.Web`, `net6.0`, `RootNamespace` `pipelines_dotnet_core`, no NuGet package references.
- `Program.cs` – Generic Host (`Host.CreateDefaultBuilder` + `UseStartup<Startup>()`).
- `Startup.cs` – `ConfigureServices` (cookie policy, `AddRazorPages`) and `Configure` (middleware pipeline, default MVC route `{controller=Home}/{action=Index}/{id?}`).
- `Controllers/HomeController.cs` – `Index`, `Privacy`, `Error` actions.
- `Models/ErrorViewModel.cs` – the only model.
- `Views/` – Razor views (`Home/`, `Shared/_Layout.cshtml`, `_CookieConsentPartial`, `_ValidationScriptsPartial`).
- `wwwroot/` – static files; `wwwroot/lib` holds vendored bootstrap, jquery, jquery-validation (committed, no package manager).
- `appsettings.json` / `appsettings.Development.json` – logging config and `AllowedHosts` only.

## 2. .NET SDK and build commands

Requires the .NET 6 SDK (no `global.json`). Verified with SDK 6.0.428:

```bash
dotnet build --configuration Release   # same command CI runs; builds with 0 warnings
dotnet run                             # serves Index (/) and /Home/Privacy
```

## 3. Coding standards and design patterns

- No `.editorconfig`, analyzers, or formatter config. Match the existing style: file-scoped namespaces are not used; one class per file; namespaces follow `pipelines_dotnet_core.<Folder>`.
- MVC pattern: controllers return `View()`; views are under `Views/<Controller>/<Action>.cshtml`.
- Services are registered in `Startup.ConfigureServices`; middleware order is set in `Startup.Configure`.

## 4. Database and migrations

None. No database, EF Core, or migrations exist in this repo.

## 5. Authentication and authorization

None. No auth middleware, `[Authorize]` attributes, or identity setup exist.

## 6. API development

No Web API controllers or `[ApiController]` endpoints exist; only conventional-routed MVC views.

## 7. Testing

No test projects exist. `dotnet test` runs but finds nothing to test. CI does not run tests.

## 8. Security

- Non-Development: `UseExceptionHandler("/Home/Error")` and `UseHsts()`; Development: `UseDeveloperExceptionPage()`.
- `UseHttpsRedirection()` and `UseCookiePolicy()` (consent required, `MinimumSameSitePolicy = None`) are always on.
- `Error` action disables response caching.
- Production layout loads bootstrap/jquery from CDNs with SRI `integrity` hashes and local `wwwroot/lib` fallbacks; keep hashes in sync if versions change.
- Do not commit secrets; config files contain none. See `SECURITY.md` for reporting vulnerabilities.

## 9. Deployment constraints

- CI: `azure-pipelines.yml` runs on pushes to `master`, `ubuntu-latest` agent, single step `dotnet build --configuration Release`. No publish, test, or deploy steps.
- `AspNetCoreHostingModel` is `InProcess` (relevant for IIS hosting).
- `net6.0` is out of Microsoft support; changing the target framework is a project decision, not a routine edit.
