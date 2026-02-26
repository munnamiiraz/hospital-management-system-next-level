# PH Healthcare Management System — Architecture

## Overview

A full-featured **Healthcare Management System** backend built with **Express 5**, **TypeScript**, **Prisma ORM**, and **PostgreSQL**. The system supports patient registration, doctor management, appointment scheduling, prescriptions, reviews, payments (Stripe), and role-based access control via **Better Auth**.

---

## Tech Stack

| Layer              | Technology                                      |
| ------------------ | ----------------------------------------------- |
| Runtime            | Node.js (ESM)                                   |
| Framework          | Express 5                                       |
| Language           | TypeScript 5                                    |
| ORM                | Prisma 7 (multi-file schema, PostgreSQL adapter) |
| Database           | PostgreSQL                                      |
| Authentication     | Better Auth (email/password, Google OAuth, email OTP) |
| Payments           | Stripe (checkout + webhooks)                    |
| File Uploads       | Multer → Cloudinary                             |
| Email              | Nodemailer (SMTP) + EJS templates               |
| PDF Generation     | PDFKit                                          |
| Validation         | Zod 4                                           |
| Scheduling         | node-cron                                       |
| Package Manager    | pnpm                                            |

---

## Project Structure

```
src/
├── server.ts                    # Bootstrap: seed super admin, start HTTP server, graceful shutdown
├── app.ts                       # Express app setup: middleware, routes, cron jobs
│
├── app/
│   ├── config/                  # Configuration
│   │   ├── env.ts               # Validated environment variables (typed EnvConfig)
│   │   ├── cloudinary.config.ts # Cloudinary SDK setup
│   │   ├── multer.config.ts     # Multer + Cloudinary storage
│   │   └── stripe.config.ts     # Stripe SDK setup
│   │
│   ├── lib/                     # Singleton libraries
│   │   ├── auth.ts              # Better Auth instance (plugins, providers, session config)
│   │   └── prisma.ts            # Prisma client singleton
│   │
│   ├── middleware/
│   │   ├── checkAuth.ts         # Auth guard: session + access token verification, RBAC
│   │   ├── globalErrorHandler.ts# Centralized error handler (Zod, Prisma, AppError, generic)
│   │   ├── notFound.ts          # 404 catch-all
│   │   └── validateRequest.ts   # Zod schema validation middleware
│   │
│   ├── module/                  # Feature modules (see Modules section)
│   │   ├── admin/
│   │   ├── appointment/
│   │   ├── auth/
│   │   ├── doctor/
│   │   ├── doctorSchedule/
│   │   ├── patient/
│   │   ├── payment/
│   │   ├── prescription/
│   │   ├── review/
│   │   ├── schedule/
│   │   ├── specialty/
│   │   ├── stats/
│   │   └── user/
│   │
│   ├── routes/
│   │   └── index.ts             # Central router — mounts all module routes under /api/v1
│   │
│   ├── errorHelpers/
│   │   ├── AppError.ts          # Custom error class with HTTP status code
│   │   ├── handlePrismaErrors.ts# Prisma error → user-friendly message mappers
│   │   └── handleZodError.ts    # Zod error → structured error response mapper
│   │
│   ├── interfaces/              # Shared TypeScript interfaces
│   │   ├── error.interface.ts
│   │   ├── query.interface.ts
│   │   └── requestUser.interface.ts
│   │
│   ├── shared/
│   │   ├── catchAsync.ts        # Async request handler wrapper (auto next(error))
│   │   └── sendResponse.ts      # Standardized JSON response helper
│   │
│   ├── utils/
│   │   ├── QueryBuilder.ts      # Generic Prisma query builder (search, filter, paginate, sort, select, include)
│   │   ├── cookie.ts            # Cookie get/set helpers
│   │   ├── jwt.ts               # JWT sign & verify utilities
│   │   ├── token.ts             # Access/refresh token generation + cookie setting
│   │   ├── email.ts             # Email sending via Nodemailer + EJS templates
│   │   ├── seed.ts              # Super admin seeder (runs on startup)
│   │   └── deleteUploadedFilesFromGlobalErrorHandler.ts
│   │
│   └── templates/               # EJS email/PDF templates
│       ├── otp.ejs
│       ├── googleRedirect.ejs
│       ├── invoice.ejs
│       └── prescription.ejs
│
prisma/
├── schema/                      # Multi-file Prisma schema
│   ├── schema.prisma            # Datasource + generator config
│   ├── enums.prisma             # Role, UserStatus, Gender, BloodGroup, AppointmentStatus, PaymentStatus
│   ├── auth.prisma              # User, Session, Account, Verification
│   ├── admin.prisma             # Admin
│   ├── doctor.prisma            # Doctor
│   ├── patient.prisma           # Patient
│   ├── specialty.prisma         # Specialty, DoctorSpecialty (many-to-many)
│   ├── schedule.prisma          # Schedule, DoctorSchedules (many-to-many)
│   ├── appointment.prisma       # Appointment
│   ├── prescription.prisma      # Prescription
│   ├── review.prisma            # Review
│   ├── payment.prisma           # Payment
│   ├── medicalReport.prisma     # MedicalReport
│   └── patientHealthData.prisma # PatientHealthData
└── migrations/                  # Prisma migration history
```

---

## Module Architecture

Every feature module follows a consistent **Controller → Service** layered pattern:

```
module/<name>/
├── <name>.route.ts        # Express Router — defines endpoints, attaches middleware
├── <name>.controller.ts   # Request handler — parses input, calls service, sends response
├── <name>.service.ts      # Business logic — Prisma queries, transactions, validations
├── <name>.validation.ts   # Zod schemas for request body validation
├── <name>.interface.ts    # TypeScript types/interfaces for the module
├── <name>.constant.ts     # Constants (searchable/filterable fields, etc.)
└── <name>.utils.ts        # Module-specific helper functions
```

**Request flow:**

```
Client → Express Router → validateRequest (Zod) → checkAuth (RBAC) → Controller → Service → Prisma → DB
                                                                         ↓
                                                                    sendResponse
```

---

## API Modules

All routes are mounted under **`/api/v1`**.

| Module             | Base Path              | Description                                              |
| ------------------ | ---------------------- | -------------------------------------------------------- |
| **Auth**           | `/auth`                | Register, login, token refresh, password change/reset, Google OAuth |
| **User**           | `/users`               | User CRUD, profile management                            |
| **Admin**          | `/admins`              | Admin-specific operations                                |
| **Patient**        | `/patients`            | Patient profiles, health data, medical reports           |
| **Doctor**         | `/doctors`             | Doctor profiles, specialties, search/filter              |
| **Specialty**      | `/specialties`         | Medical specialty CRUD                                   |
| **Schedule**       | `/schedules`           | Time-slot schedule management                            |
| **Doctor Schedule**| `/doctor-schedules`    | Link doctors to available schedule slots                 |
| **Appointment**    | `/appointments`        | Book, cancel, manage appointments (with video calling ID)|
| **Prescription**   | `/prescriptions`       | Create prescriptions with PDF generation                 |
| **Review**         | `/reviews`             | Patient reviews and ratings for doctors                  |
| **Payment**        | `/payments`            | Stripe payment initiation and management                 |
| **Stats**          | `/stats`               | Dashboard statistics and analytics                       |

Additionally:
- **`POST /webhook`** — Stripe webhook handler (raw body, mounted before JSON parser)
- **`/api/auth/*`** — Better Auth routes (sign-up, sign-in, OAuth, email OTP verification)

---

## Database Schema (Entity Relationships)

```
User (Better Auth)
 ├── 1:1 → Admin
 ├── 1:1 → Doctor
 │           ├── M:N → Specialty     (via DoctorSpecialty)
 │           ├── M:N → Schedule      (via DoctorSchedules, tracks isBooked)
 │           ├── 1:N → Appointment
 │           ├── 1:N → Prescription
 │           └── 1:N → Review
 ├── 1:1 → Patient
 │           ├── 1:1 → PatientHealthData
 │           ├── 1:N → MedicalReport
 │           ├── 1:N → Appointment
 │           ├── 1:N → Prescription
 │           └── 1:N → Review
 ├── 1:N → Session
 └── 1:N → Account

Appointment
 ├── 1:1 → Prescription
 ├── 1:1 → Review
 ├── 1:1 → Payment
 └── N:1 → Schedule
```

### Key Enums

| Enum                | Values                                           |
| ------------------- | ------------------------------------------------ |
| `Role`              | SUPER_ADMIN, ADMIN, DOCTOR, PATIENT              |
| `UserStatus`        | ACTIVE, BLOCKED, DELETED                         |
| `Gender`            | MALE, FEMALE, OTHER                              |
| `BloodGroup`        | A±, B±, AB±, O±                                  |
| `AppointmentStatus` | SCHEDULED, INPROGRESS, COMPLETED, CANCELED       |
| `PaymentStatus`     | PAID, UNPAID                                     |

---

## Authentication & Authorization

### Dual-Layer Auth Strategy

1. **Better Auth** (`/api/auth/*`) — Handles user registration, email/password login, Google OAuth, email OTP verification, and session management. Stores sessions in the database.

2. **Custom JWT Layer** (`checkAuth` middleware) — On top of Better Auth sessions, the app issues its own **access tokens** and **refresh tokens** (stored as HTTP-only cookies). Protected routes require both a valid Better Auth session token *and* a valid access token.

### Auth Flow

```
1. User signs up via Better Auth → User record created
2. Custom auth service creates role-specific profile (Patient/Doctor/Admin)
3. On login → Better Auth session created + custom access/refresh tokens issued
4. On each request → checkAuth middleware:
   a. Validates session token (checks DB, expiry, user status)
   b. Validates access token (JWT verification)
   c. Checks role-based permissions
   d. Signals session refresh if < 20% lifetime remaining
```

### Roles & Access Control

- **SUPER_ADMIN** — Full system access, seeded on startup
- **ADMIN** — User and system management
- **DOCTOR** — Manage schedules, appointments, prescriptions
- **PATIENT** — Book appointments, view prescriptions, leave reviews

---

## QueryBuilder

A generic, reusable `QueryBuilder<T>` class that wraps Prisma `findMany`/`count` with a fluent API:

```typescript
const result = await new QueryBuilder(prisma.doctor, req.query, {
    searchableFields: ['name', 'user.email', 'specialties.specialty.title'],
    filterableFields: ['appointmentFee', 'gender', 'specialties.specialty.title'],
})
  .search()
  .filter()
  .paginate()
  .sort()
  .fields()
  .include({ user: true, specialties: { include: { specialty: true } } })
  .where({ isDeleted: false })
  .execute();
```

Supports:
- **Full-text search** across direct and nested/relational fields
- **Filtering** with range operators (`lt`, `gt`, `gte`, `lte`, `in`, etc.)
- **Pagination** (`page`, `limit`)
- **Sorting** including nested relation fields (`sortBy=user.name`)
- **Field selection** (`fields=id,name,email`)
- **Dynamic includes** (client-controlled relation loading)

---

## Error Handling

Centralized in `globalErrorHandler` with type-specific handlers:

| Error Type                    | Handler                     |
| ----------------------------- | --------------------------- |
| `Zod.ZodError`               | Extracts field-level issues |
| `Prisma.PrismaClientKnownRequestError` | Maps error codes (P2002 unique, etc.) |
| `Prisma.PrismaClientValidationError`   | Formats validation messages |
| `Prisma.PrismaClientUnknownRequestError` | Generic DB error          |
| `AppError`                    | Custom app errors with status codes |
| `Error`                       | Fallback 500                |

All errors return a consistent shape:

```json
{
  "success": false,
  "message": "...",
  "errorSources": [{ "path": "...", "message": "..." }],
  "error": "/* dev only */",
  "stack": "/* dev only */"
}
```

Uploaded files are automatically cleaned up from Cloudinary on error.

---

## Background Jobs

- **Cron job** (every 25 minutes): Cancels unpaid appointments that have exceeded the payment window via `AppointmentService.cancelUnpaidAppointments()`.

---

## External Integrations

| Service       | Purpose                                           |
| ------------- | ------------------------------------------------- |
| **Stripe**    | Payment processing + webhook-driven status updates |
| **Cloudinary**| Image/file upload storage                          |
| **Google OAuth** | Social login via Better Auth                    |
| **SMTP (Nodemailer)** | Transactional emails (OTP, notifications) via EJS templates |

---

## Startup Sequence

```
1. Load & validate environment variables
2. Seed super admin (if not exists) via Better Auth signUpEmail API
3. Start Express HTTP server
4. Register process signal handlers (SIGTERM, SIGINT, uncaughtException, unhandledRejection)
5. Cron scheduler begins running
```

---

## Scripts

| Command               | Description                              |
| --------------------- | ---------------------------------------- |
| `pnpm dev`            | Start dev server with tsx watch          |
| `pnpm build`          | Compile TypeScript                       |
| `pnpm start`          | Run compiled output                      |
| `pnpm migrate`        | Run Prisma migrations                    |
| `pnpm generate`       | Generate Prisma client                   |
| `pnpm studio`         | Open Prisma Studio                       |
| `pnpm stripe:webhook` | Forward Stripe events to local webhook   |
