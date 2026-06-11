# Medical Appointment App

A full-stack medical appointment management system with a .NET 8 Web API backend, a React + TypeScript frontend, and a C++ administrative CLI. The system lets patients and staff manage doctors, patients, and appointments, including AI-assisted scheduling via natural language.

> This project was originally built collaboratively by a team of interns as part of a software engineering internship program. This repository is a personal copy that preserves the full development history (commits and branches) for portfolio purposes.

## Features

- **Patient management** — create, update, delete, paginate, bulk-insert, and export patients to CSV
- **Doctor management** — create, update, delete, paginate, bulk-insert, export to CSV, and query available time slots
- **Appointment management** — create, update, delete, list/filter appointments, and export to CSV
- **AI-assisted scheduling** — describe an appointment in plain text (e.g. "book a checkup for John Doe with a cardiologist") and the API uses OpenAI to extract the intent, find the patient, and schedule it with the right doctor
- **AI-generated test data** — bulk-generate realistic patient records via OpenAI for seeding/demo purposes
- **Calendar UI** — interactive appointment calendar and filtering in the React frontend
- **CLI sync tool** — administrative command-line tool for managing doctors, patients, and appointments against the API

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | C# / ASP.NET Core 8 (Web API), Swagger/OpenAPI |
| Data Access | Entity Framework Core 8, SQL Server |
| AI Integration | OpenAI API (GPT-4.1-mini) |
| Frontend | React 19, TypeScript, Vite, React Router, Schedule-X calendar |
| CLI | C++20, CMake, WinHTTP |

## Architecture

The backend follows **Clean Architecture**, separating the codebase into independent layers:

```
Backend/
├── MedicalAppointment.Domain/          # Entities, repository interfaces, domain exceptions
├── MedicalAppointment.Application/     # Business logic, services, DTOs
├── MedicalAppointment.Infrastructure/  # EF Core DbContext, repositories, migrations, CSV export
└── MedicalAppointment.Api/             # Controllers, OpenAI client, Swagger, composition root
```

Dependencies point inward — `Domain` has no dependencies on other layers, `Application` depends only on `Domain`, and `Infrastructure`/`Api` depend on the abstractions defined by the inner layers. This keeps business rules independent of frameworks like EF Core or ASP.NET Core.

## Repository Structure

```
MedicalAppointmentApp/
├── Backend/    # ASP.NET Core Web API (Clean Architecture, see above)
├── Frontend/   # React + TypeScript + Vite SPA
└── CLI/        # C++ administrative CLI tool
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server (or LocalDB, used by default)
- Node.js 18+ and npm
- CMake 3.15+ and an MSVC toolchain (Windows only — the CLI depends on WinHTTP)

### Backend (ASP.NET Core API)

```bash
cd Backend
dotnet restore
dotnet ef database update --project MedicalAppointment.Infrastructure --startup-project MedicalAppointment.Api
dotnet run --project MedicalAppointment.Api
```

The API seeds sample data on startup and exposes Swagger UI at `/swagger` in development.

To enable the AI features, add your OpenAI API key (do not commit it to `appsettings.json`):

```bash
cd Backend/MedicalAppointment.Api
dotnet user-secrets init
dotnet user-secrets set "OpenAI:ApiKey" "<your-api-key>"
```

### Frontend

```bash
cd Frontend
npm install
npm run dev
```

### CLI (Windows)

```bash
cd CLI
cmake -B build
cmake --build build
```

## Git Workflow

The project followed a structured branching workflow:

| Branch | Purpose |
|---|---|
| `main` | Stable, demo-ready releases |
| `dev` | Active integration branch |
| `feature/*` | Individual feature development |
| `fix/*` | Bug fix branches |

Feature and fix branches were created from `dev`, merged back via pull request, and `dev` was promoted to `main` once stable.

## License

This project is intended for educational and portfolio purposes.
