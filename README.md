# Web9ModelFirstRestApi

A layered ASP.NET Core Web API application developed in C# using Entity Framework Core and SQL Server.

This project was created for educational purposes and focuses on building secure REST APIs using modern backend architecture patterns including Repository, Unit of Work, Service Layer, DTO mapping, authentication, logging, and database management.

---

## Tech Stack

* C#
* .NET 10 (`net10.0`)
* ASP.NET Core Web API
* Entity Framework Core
* SQL Server
* AutoMapper
* Serilog
* Swagger / OpenAPI
* JWT Authentication
* BCrypt
* EF Core Migrations

---

## Features

* RESTful API architecture
* JWT-based authentication
* Authorization policies
* User and teacher management
* Student pagination and filtering
* Repository and Unit of Work patterns
* DTO-based request and response models
* AutoMapper object mapping
* Global exception handling with ProblemDetails
* Swagger API documentation
* Structured application logging
* Database migrations and seed scripts

---

## Architecture

The application follows a layered architecture:

```text
Controllers
     ↓
Services
     ↓
Repositories + UnitOfWork
     ↓
DbContext
     ↓
SQL Server
```

Supporting layers:

* **DTO** → Request and response models
* **Configuration** → Mapping and application configuration
* **Helpers** → Utility and infrastructure helpers
* **Security** → Authentication and password encryption
* **Exceptions** → Centralized exception handling
* **Resources** → Database seed scripts

---

## Project Structure

```text
Web9ModelFirstRestApi
│
└── SchoolApp
    │
    ├── Controllers/
    ├── Services/
    ├── Repositories/
    ├── Data/
    ├── Models/
    ├── DTO/
    ├── Configuration/
    ├── Helpers/
    ├── Security/
    ├── Core/
    ├── Exceptions/
    ├── Migrations/
    ├── Resources/
    │   └── db/
    ├── Properties/
    ├── appsettings.json
    ├── appsettings.Development.json
    ├── appsettings.Production.json
    ├── Program.cs
    └── SchoolApp.csproj
```

Folder responsibilities:

* **Controllers/** → API endpoints
* **Services/** → Business logic
* **Repositories/** → Data access and UnitOfWork
* **Data/** → EF Core DbContext
* **Models/** → Entity models
* **DTO/** → Data transfer objects
* **Configuration/** → Application configuration and mappings
* **Security/** → Authentication and encryption
* **Exceptions/** → Global exception handling
* **Resources/db/** → Database seed scripts
* **Migrations/** → EF Core migrations

---

## API Security

Authentication and authorization include:

* JWT Bearer authentication
* Authorization policies
* Protected endpoints
* Password hashing using BCrypt
* Swagger security integration

---

## Configuration

Application settings are managed through:

```text
appsettings.json
appsettings.Development.json
appsettings.Production.json
```

Configuration includes:

* Database connection settings
* Logging configuration
* Environment-specific settings
* Authentication configuration

Sensitive values should be provided locally and not committed to source control.

---

## Database

Database integration includes:

* SQL Server provider
* Entity Framework Core
* Database-First workflow
* EF Core migrations
* Seed SQL scripts

Apply migrations:

```bash
dotnet ef database update --project SchoolApp
```

Create migration:

```bash
dotnet ef migrations add <MigrationName> --project SchoolApp
```

---

## Logging

Serilog is configured for:

* Structured logging
* Environment-based configuration
* Console logging
* Application diagnostics

---

## Run Locally

Restore dependencies:

```bash
dotnet restore
```

Build the project:

```bash
dotnet build
```

Run the API:

```bash
dotnet run --project SchoolApp
```

After startup, open Swagger from the generated local URL.

---

## Educational Purpose

This project was created for practice and learning in:

* ASP.NET Core Web API
* REST API development
* Entity Framework Core
* Repository and UnitOfWork patterns
* Authentication and authorization
* Database migrations
* Logging and application configuration
* Layered backend architecture