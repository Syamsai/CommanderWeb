# Commander: ASP.NET Core Web API

A REST API for saving command-line snippets. Each record stores what you want to do (**HowTo**), the command that does it (**Line**) and where it runs (**Platform**).

It is built with **ASP.NET Core 5**, **Entity Framework Core** and **SQL Server**, and uses the repository pattern, DTOs, AutoMapper, JSON Patch and Swagger.

## API

Base route: `/api/commands`

| Method | Route | Description | Success |
|---|---|---|---|
| `GET` | `/api/commands` | List all commands | `200 OK` |
| `GET` | `/api/commands/{id}` | Get one command | `200 OK` / `404` |
| `POST` | `/api/commands` | Create a command | `201 Created`, with a `Location` header |
| `PUT` | `/api/commands/{id}` | Replace a command | `204 No Content` / `404` |
| `PATCH` | `/api/commands/{id}` | Partial update ([JSON Patch](https://jsonpatch.com/)), validated | `204 No Content` / `404` |
| `DELETE` | `/api/commands/{id}` | Delete a command | `204 No Content` / `404` |

Example `POST` body:

```json
{
  "howTo": "List running containers",
  "line": "docker ps",
  "platform": "Docker CLI"
}
```

Model (`Models/Command.cs`):

| Field | Rules |
|---|---|
| `Id` | key |
| `HowTo` | required, max 250 characters |
| `Line` | required |
| `Platform` | required |

## Tech stack

- ASP.NET Core 5 Web API (`net5.0`)
- Entity Framework Core 5 with SQL Server, with an initial migration included
- AutoMapper, with read, create and update DTOs
- Microsoft.AspNetCore.JsonPatch and Newtonsoft.Json (camelCase)
- Swashbuckle (Swagger UI in Development)

## Getting started

Prerequisites: the [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) and SQL Server. LocalDB or Express is enough.

1. Set the `CommanderConnection` connection string. Using [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) keeps credentials out of source control:
   ```bash
   cd Commander
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:CommanderConnection" "<your SQL Server connection string>"
   ```
2. Create the database:
   ```bash
   dotnet tool install --global dotnet-ef --version 5.*
   dotnet ef database update
   ```
3. Run the API:
   ```bash
   dotnet run
   ```
   Then open **https://localhost:5001/swagger**.

## Current state

The API currently runs on **`MockCommanderRepo`**, which returns read-only sample data. Both `Startup.cs` and `CommandsController` use it. To persist data in SQL Server:

1. In `Startup.cs`, register `SqlCommanderRepo` in place of `MockCommanderRepo`. The line is already there, commented out.
2. Inject `ICommanderRepo` into `CommandsController` through the constructor, in place of creating `new MockCommanderRepo()`.

## Project structure

```
Commander/
├── Controllers/   # CommandsController
├── Data/          # ICommanderRepo, MockCommanderRepo, SqlCommanderRepo, CommanderContext
├── Dtos/          # CommandCreateDto, CommandReadDto, CommandUpdateDto
├── Models/        # Command
├── Profiles/      # AutoMapper profile
└── Migrations/    # EF Core migrations
```
