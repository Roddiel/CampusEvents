# Campus Events Management System (CEMS)

CEMS is a server-rendered ASP.NET Core MVC/Razor application with ASP.NET Core Identity,
EF Core, SQL Server, project-owned CSS, and an xUnit test project. Participants browse and
register for campus events, Organizers manage their own events, and Administrators oversee
events, Organizer access, and categories.

**Live deployment:** https://cems-app-84509.azurewebsites.net
(Azure App Service, Linux, Free F1 plan; the first request after idle can take 30-60 seconds.)

**CI/CD:** GitHub Actions. `CI` builds and runs all tests on every push to `main`;
`CD` deploys to Azure App Service after a successful CI run on `main`.

## Repository layout

- `CampusEvents.slnx`: solution file
- `src/CampusEvents/`: MVC application (controllers, models, views, services, EF migrations)
- `tests/CampusEvents.Tests/`: relational (SQL Server) and authenticated HTTP tests
- `.github/workflows/ci.yml`: build and test workflow
- `.github/workflows/cd.yml`: deployment workflow
- `RTM.MD`: requirements traceability matrix with evidence
- `docs/Project1-Traceability.md`: same record, kept for the lesson's expected path

## Prerequisites

- .NET 10 SDK (target framework `net10.0`; check with `dotnet --info`)
- EF Core 10.0.13 packages; EF tools via the repo tool manifest (`dotnet tool restore`, then `dotnet ef --version`)
- A SQL Server database for the application (Azure SQL or SQL Server / LocalDB)
- For the automated tests: a SQL Server instance that allows creating databases
  (LocalDB, SQL Server Express, or a container). See "Automated tests".
- Git

## Clone and build

```cmd
git clone https://github.com/Roddiel/CampusEvents.git
cd CampusEvents
dotnet tool restore
dotnet restore
dotnet build
```

## Development configuration (secrets are never committed)

From the repository root, configure User Secrets for the web project. Use your own values:

```cmd
dotnet user-secrets init --project src\CampusEvents
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your SQL Server connection string>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Email" "<admin email>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Password" "<admin password>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Email" "<organizer email>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Password" "<organizer password>" --project src\CampusEvents
```

Passwords must satisfy the Identity password policy. Participants are created by registering
in the UI; additional Organizers are granted by an Administrator under Admin > Organizer Access.

## Database and run

```cmd
dotnet ef database update --project src\CampusEvents
dotnet run --project src\CampusEvents
```

In Development the app seeds categories, demo events and the two seed accounts at startup.

## Automated tests

The tests create one isolated, GUID-named database per test and apply the real migrations,
so they need a real SQL Server (they cannot use SQLite or in-memory providers). From the repository root:

```cmd
dotnet test tests\CampusEvents.Tests\CampusEvents.Tests.csproj
```

By default they connect to `(localdb)\MSSQLLocalDB`. To use another server, set
`CEMS_TEST_SQLSERVER` to a connection string targeting the `master` catalog, for example
`Server=localhost,1433;Database=master;User ID=sa;Password=<password>;TrustServerCertificate=True;Encrypt=False`.
CI does this automatically using a SQL Server 2022 container (see `.github/workflows/ci.yml`).
The suite covers the public catalog, Identity, organizer ownership and lifecycle, registration
capacity and duplicates (including concurrent registration), and administrator workflows.

## Roles, security and error handling

- Participant: any authenticated user. Organizer and Administrator are Identity roles.
- Protected actions enforce server-side role and ownership checks and anti-forgery validation.
- A non-published event owned by another Organizer returns the same 404 page as a missing
  event, so its existence is not revealed. Wrong-role access goes to the Access Denied page.
- Registration runs in a transaction that locks the Event row (`UPDLOCK, HOLDLOCK`) and a
  unique index on (event, user) backs up the duplicate check.
- Unexpected failures outside Development show a generic error page with a request ID and
  HTTP 500; no stack trace is shown.

## Deployment (Azure App Service)

The app runs on Azure App Service (Linux, runtime `DOTNETCORE|10.0`) with an Azure SQL database.

1. Create the resource group, Azure SQL server/database, and the Web App.
2. Set these App Service application settings (never commit them):
   `ConnectionStrings__DefaultConnection`, `ASPNETCORE_ENVIRONMENT=Production`,
   `SeedDemoData=true`, and `SeedAccounts__Administrator__Email/Password`,
   `SeedAccounts__Organizer__Email/Password`.
3. Allow Azure services through the SQL server firewall.
4. Download the Web App publish profile and save it as the GitHub repository secret
   `AZURE_WEBAPP_PUBLISH_PROFILE`.
5. Push to `main`. `CI` runs; when it succeeds, `CD` publishes the Release build and deploys.
   `CD` can also be started manually (Actions > CD > Run workflow).
6. At startup in Production the app applies pending EF migrations and, because
   `SeedDemoData=true`, seeds the demo data and accounts. The CD job ends with a smoke test of `/Events`.

## Troubleshooting a failed deployment

- A smoke test returning HTTP 503 usually means the app crashed at startup. The most common
  cause is a malformed `ConnectionStrings__DefaultConnection` app setting (startup runs the
  EF migration). Reproduce locally with `ASPNETCORE_ENVIRONMENT=Production` and the same
  settings as environment variables; the exception prints in the terminal.
- Enable container logging with `az webapp log config -g <rg> -n <app> --docker-container-logging filesystem`.

## Browser expectations

Manually checked in current Chromium-based browsers at laptop and phone widths. See `RTM.MD`.
