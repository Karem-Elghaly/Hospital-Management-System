# Hospital Management System API

![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-5C2D91)
![C#](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)
![Entity Framework Core](https://img.shields.io/badge/EF%20Core-9.0-512BD4)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver)
![API](https://img.shields.io/badge/API-RESTful-success)

A comprehensive **Hospital Management System REST API** built with ASP.NET Core 9, Entity Framework Core, and SQL Server.

The system provides backend services for managing hospital and clinic operations, including authentication, patient management, doctor schedules, appointment booking, medical records, prescriptions, billing, and staff management.

It implements role-based access control, secure authentication, business-rule validation, and database-level integrity constraints to ensure reliable and controlled access to hospital resources.

The project focuses on practical backend engineering, layered architecture, secure API development, database design, and implementing real-world healthcare business workflows.

---

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Authentication and Security](#authentication-and-security)
- [Roles and Permissions](#roles-and-permissions)
- [Business Logic Highlights](#business-logic-highlights)
- [API Overview](#api-overview)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Known Limitations](#known-limitations)
- [Author](#author)

## Key Features

### Authentication and Authorization

- User registration and login using JWT access tokens.
- Short-lived access tokens (30 minutes) and refresh tokens (7 days).
- Refresh token rotation with reuse detection.
- Automatic revocation of a user's refresh tokens when an old refresh token is reused.
- Account lockout after five consecutive failed login attempts.
- Role-based authorization for Admin, Doctor, Receptionist, and Patient.

### Patient Management

- Create, update, retrieve, and manage patient profiles.
- View patient information based on assigned permissions.
- Retrieve personal patient information through authenticated endpoints.
- Search and paginate patient lists.
- Restrict patients to accessing their own personal resources.

### Doctor and Department Management

- Manage hospital departments.
- Manage doctor profiles and information.
- Create and manage doctor schedules.
- Retrieve available doctors and their schedules.
- Restrict schedule management to authorized administrators.

### Appointment Management

- Book and reschedule patient appointments.
- Calculate available appointment slots based on doctor schedules and existing bookings.
- Prevent double-booking through service-level validation and database-level filtered unique indexes.
- Prevent patients from holding overlapping appointments.
- Manage appointment status transitions:
  - Pending
  - Confirmed
  - Completed
  - Cancelled
- Enforce role-specific permissions for appointment status changes.
- Handle Egypt's local time zone when validating appointment dates.

### Medical Records and Prescriptions

- Allow treating doctors to create medical records for eligible appointments.
- Require the appointment to be confirmed and its scheduled time to have passed.
- Automatically complete the appointment when its medical record is created.
- Support one prescription per medical record.
- Allow prescriptions to contain multiple medicines.
- Restrict patients to viewing their own medical records.
- Allow doctors to access records they have written.

### Billing and Payments

- Automatically create one invoice per completed appointment.
- Preserve consultation fees at the time of invoice creation.
- Support partial payments.
- Prevent payments that exceed the outstanding invoice balance.
- Automatically update invoice payment status:
  - Unpaid
  - Partial
  - Paid
- Generate revenue reports for administrators with date-range filtering and per-doctor breakdowns.

## Technology Stack

| Area | Technology |
|---|---|
| Framework | ASP.NET Core 9 Web API |
| Programming Language | C# |
| Database | SQL Server |
| ORM | Entity Framework Core 9 |
| Authentication | ASP.NET Core Identity |
| Token Management | JWT Bearer and Refresh Tokens |
| Validation | FluentValidation |
| Object Mapping | Mapster |
| Logging | Serilog |
| API Documentation | Swagger / OpenAPI |
| Database Management | EF Core Migrations |
| Architecture | Layered Architecture |

## Architecture

The application follows a **Layered Architecture**, organizing responsibilities into separate logical layers within a single ASP.NET Core project.

### Project Structure

```text
Hospital Management System/
│
├── Domain/
│   ├── Entities/
│   ├── Enums/
│   └── Exceptions/
│
├── Application/
│   ├── Common/
│   │   ├── Interfaces/
│   │   ├── Models/
│   │   ├── Constants/
│   │   └── Utilities/
│   │
│   └── Features/
│       ├── Auth/
│       ├── Departments/
│       ├── Patients/
│       ├── Doctors/
│       ├── Appointments/
│       ├── MedicalRecords/
│       ├── Billing/
│       └── Staff/
│
├── Infrastructure/
│   ├── Data/
│   ├── Configurations/
│   ├── Repositories/
│   ├── UnitOfWork/
│   ├── Identity/
│   ├── JWT/
│   └── Seeding/
│
├── API/
│   ├── Controllers/
│   ├── Middleware/
│   └── Extensions/
│
├── Migrations/
│
└── Program.cs
```

### Layer Responsibilities

- **Domain Layer:** Contains core entities, enums, and domain exceptions without external dependencies.
- **Application Layer:** Implements business logic and organizes application features, DTOs, validators, services, and interfaces.
- **Infrastructure Layer:** Handles database operations, Entity Framework Core, repositories, Unit of Work, Identity, JWT services, and database seeding.
- **API Layer:** Exposes REST endpoints through controllers and handles middleware, Swagger configuration, and API startup extensions.

### Dependency Management

The Application layer depends on abstractions rather than concrete infrastructure implementations.

Key interfaces include:

- `IUnitOfWork`
- `IIdentityService`
- `ITokenService`
- `ICurrentUserService`

The Infrastructure layer provides their implementations, helping separate business logic from external dependencies.

## Authentication and Security

Security is an important part of the system, particularly because it handles sensitive patient and medical information.

### Authentication

- JWT-based authentication.
- Refresh token rotation.
- Refresh token reuse detection.
- SHA-256 hashing for stored refresh tokens.
- Account lockout after repeated failed login attempts.

### Authorization and Data Protection

- Role-based authorization.
- Object-level access checks inside application services.
- Protection against Insecure Direct Object References (IDOR).
- DTO-based request handling to prevent mass assignment.
- Public registration restricted to Patient accounts.
- Doctor and Receptionist accounts can only be created by an administrator.

### API Security

- Rate limiting on registration, login, and token refresh endpoints.
- Configurable request limits of 10 requests per minute per IP.
- Consistent JSON error responses through global exception middleware.
- JWT configuration validation during application startup.
- Protection against unauthorized access to patient records and invoices.

### Database and Concurrency Protection

- Entity Framework Core for database access.
- Parameterized database operations through EF Core.
- Soft deletion using global query filters.
- Automatic `CreatedAt` and `UpdatedAt` management.
- Optimistic concurrency using `RowVersion` on invoices to prevent simultaneous payments from overwriting each other.

## Roles and Permissions

The system supports four roles with different access levels.

| Resource | Admin | Doctor | Receptionist | Patient |
|---|---|---|---|---|
| View Departments | Yes | Yes | Yes | Yes |
| Manage Departments | Yes | No | No | No |
| View Doctors and Schedules | Yes | Yes | Yes | Yes |
| Manage Doctors and Schedules | Yes | No | No | No |
| View Patient Lists | Yes | Yes | Yes | No |
| Create and Update Patients | Yes | No | Yes | Own Profile |
| Delete Patients | Yes | No | No | No |
| Book and Reschedule Appointments | Yes | No | Yes | Own Only |
| Change Appointment Status | Any | Own Appointments | Confirm or Cancel | Cancel Own |
| View Medical Records | All | Own Written Records | No | Own Records |
| Write Medical Records and Prescriptions | No | Yes | No | No |
| View Invoices | All | No | All | Own Only |
| Create Invoices and Record Payments | Yes | No | Yes | No |
| View Revenue Reports | Yes | No | No | No |
| Manage Staff | Yes | No | No | No |

## Business Logic Highlights

The application implements several important business rules to maintain data consistency and protect critical hospital operations.

### Appointment Integrity

- Available slots are calculated using doctor schedules and existing appointments.
- Database-level constraints help prevent duplicate bookings.
- Patients cannot have overlapping appointments.
- Appointment status changes follow a controlled state machine.
- Egypt time zone handling is applied when checking whether an appointment is in the past.

### Medical Record Integrity

- Only the treating doctor can create a medical record for an eligible appointment.
- The appointment must be confirmed and its scheduled time must have passed.
- Medical record creation and appointment completion happen within the same database transaction.
- Patients and doctors can only access medical records permitted by their ownership and authorization rules.

### Billing Integrity

- One invoice is generated per completed appointment.
- Consultation fees are stored as snapshots to preserve historical pricing.
- Partial payments are supported.
- Overpayments are rejected.
- Optimistic concurrency control protects invoice updates from conflicting simultaneous payment operations.

### Refresh Token Security

- Refresh tokens are stored as SHA-256 hashes.
- Every successful refresh rotates the token.
- Reusing a previously rotated token revokes the user's active refresh tokens.

## API Overview

The API is organized into feature-based endpoint groups.

| Feature | Main Endpoints |
|---|---|
| Authentication | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `GET /api/auth/me` |
| Departments | `GET/POST /api/departments`, `GET/PUT/DELETE /api/departments/{id}` |
| Patients | `GET/POST /api/patients`, `GET/PUT/DELETE /api/patients/{id}`, `GET/POST /api/patients/me` |
| Doctors | `GET/POST /api/doctors`, `GET/PUT/DELETE /api/doctors/{id}`, `GET/POST /api/doctors/{id}/schedules` |
| Appointments | `GET/POST /api/appointments`, `GET/PUT /api/appointments/{id}`, `PATCH /api/appointments/{id}/status`, `GET /api/appointments/available-slots` |
| Medical Records | `GET/POST /api/medicalrecords`, `GET /api/medicalrecords/{id}`, `POST /api/medicalrecords/{id}/prescription` |
| Billing | `GET/POST /api/billing/invoices`, `GET /api/billing/invoices/{id}`, `POST /api/billing/invoices/{id}/payments`, `GET /api/billing/reports/revenue` |
| Staff | `POST /api/staff/receptionists`, `DELETE /api/staff/receptionists/{userId}` |

Interactive API documentation is available through Swagger at:

```text
/swagger
```

Swagger supports JWT authentication, allowing authorized users to test protected endpoints directly.

## Getting Started

### Prerequisites

Before running the application, make sure you have:

- .NET 9 SDK.
- SQL Server, SQL Server Express, or LocalDB.
- Visual Studio 2022 or another compatible IDE.

### 1. Clone the Repository

```bash
git clone https://github.com/Karem-Elghaly/Hospital-Management-System.git

cd Hospital-Management-System
```

### 2. Configure User Secrets

Sensitive configuration values are not stored in the repository.

Initialize User Secrets:

```bash
dotnet user-secrets init --project "Hospital Management System"
```

Configure your SQL Server connection string:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=YOUR_SERVER;Database=HospitalManagement;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true" --project "Hospital Management System"
```

Configure a secure JWT signing secret with at least 32 characters:

```bash
dotnet user-secrets set "JwtSettings:Secret" "YOUR_RANDOM_SECRET_AT_LEAST_32_CHARACTERS" --project "Hospital Management System"
```

Configure the initial administrator password:

```bash
dotnet user-secrets set "SeedAdmin:Password" "YOUR_STRONG_ADMIN_PASSWORD" --project "Hospital Management System"
```

### 3. Run the Application

Start the API using the HTTPS launch profile:

```bash
dotnet run --project "Hospital Management System" --launch-profile https
```

### 4. Database Initialization

On startup, the application:

- Applies pending Entity Framework Core migrations.
- Creates the four application roles.
- Seeds the initial administrator account.

The default administrator email is:

```text
admin@hospital.com
```

The administrator password is the value configured through User Secrets.

### 5. Explore the API with Swagger

After the application starts, open:

```text
https://localhost:7133/swagger
```

To authenticate:

1. Execute `POST /api/auth/login`.
2. Copy the returned `accessToken`.
3. Open the Swagger **Authorize** dialog.
4. Paste the access token without adding the `Bearer` prefix.
5. Start testing the protected endpoints according to your assigned role.

## Known Limitations

The following limitations are currently identified and documented:

- **Patient Profile Access:** Doctors can currently view any patient's basic profile, rather than only patients they have treated.
- **Access Token Revocation:** Access tokens remain valid until expiration (30 minutes), even if an account is deactivated.
- **Registration Information Disclosure:** The registration endpoint reveals whether an email address is already registered.
- **Payment History:** Invoices store the last payment time but do not maintain a complete payment transaction ledger.
- **Email Verification:** Self-registered patients are not required to confirm their email addresses.
- **Medical Record Audit Trail:** The system does not yet maintain an audit log recording who accessed each medical record.
- **Automated Testing:** Automated unit and integration tests have not yet been implemented.
- **Containerization:** Docker support has not yet been implemented.

## Author

**Karem Elghaly**  
.NET Backend Developer

- [GitHub](https://github.com/Karem-Elghaly)
- [LinkedIn](https://www.linkedin.com/in/karem-elghaly-a7b3a2396)

---

*Developed with ASP.NET Core 9, C#, Entity Framework Core, and SQL Server, with a focus on secure API design and reliable healthcare business workflows.*
