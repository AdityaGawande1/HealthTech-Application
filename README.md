# HealthTECH — Healthcare Management & Patient Monitoring Platform

> **Connect. Monitor. Manage.**
>
> A full-stack healthcare platform connecting patients, doctors and administrators through dedicated, role-based workspaces.

[![Full Stack](https://img.shields.io/badge/Architecture-Full--Stack-16a34a?style=for-the-badge)](#technology-stack)
  
[![Frontend](https://img.shields.io/badge/Frontend-React-149eca?style=for-the-badge&logo=react)](#frontend)
  
[![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-43853d?style=for-the-badge&logo=nodedotjs)](#backend)
  
[![Database](https://img.shields.io/badge/Database-SQLite-003b57?style=for-the-badge&logo=sqlite)](#database-and-data-access)

  
HealthTECH brings doctor discovery, appointment scheduling, patient monitoring, biomarker trends, prescriptions, medical reports and administration into one web application. It provides separate experiences for patients, doctors and administrators, with backend-enforced access controls.

## Contents

- [Why HealthTECH?](#why-healthtech)
- [Features](#features)
- [Workflows](#workflows)
- [Technology Stack](#technology-stack)
- [Frontend](#frontend)
- [Backend](#backend)
- [Database and Data Access](#database-and-data-access)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Run the Application](#run-the-application)
- [API Documentation](#api-documentation)
- [Security](#security)
- [Testing and Verification](#testing-and-verification)
- [Demo Data](#demo-data)
- [Screenshots and Demo](#screenshots-and-demo)
- [Limitations and Future Work](#limitations-and-future-work)
- [Disclaimer](#disclaimer)
- [Author](#author)

## Why HealthTECH?

Healthcare information can be spread across appointments, test results, prescriptions and separate communication channels. HealthTECH brings these workflows together in a single platform so patients can access their information, doctors can manage assigned patients and administrators can oversee platform operations.

The platform is designed to:

- Make doctor discovery and appointment management accessible through one portal.
- Support structured patient records and historical biomarker tracking.
- Allow doctors to manage appointments, prescriptions and medical reports.
- Give administrators tools to manage users, doctors, departments and platform activity.
- Protect role-specific information through server-side authentication and authorization.

## Features

### Patient Portal

- Secure patient registration and login.
- Search and discover doctors by profile information.
- View doctor specialization, qualifications, experience, consultation fee, location, availability and reviews.
- Book, cancel and reschedule appointments.
- Manage profile information and view medical history.
- Review historical test results and biomarker trends.
- View prescriptions and published medical reports.
- Download available medical reports as PDFs.
- Receive notifications, save favourite doctors and submit reviews.

### Doctor Workspace

- Secure doctor authentication, with administrator approval before account access.
- Manage doctor profile, specialization, qualifications, consultation fee and location.
- Configure weekly availability.
- Manage appointments and assigned patients.
- Review patient medical history and test results.
- Enter biomarker/test results and view historical trends.
- Create prescriptions and medical reports.
- Save report drafts and publish reports for patients.

### Admin Workspace

- View the system dashboard.
- Manage users, patients and doctors.
- Create doctor accounts and approve or reject doctor access.
- Activate or deactivate user accounts.
- Manage appointments and departments.
- Review audit logs and perform platform-level administration.

### Healthcare Monitoring

The platform supports longitudinal monitoring of biomarkers, including:

- HbA1c and fasting glucose.
- Systolic and diastolic blood pressure.
- Total cholesterol, LDL and HDL.
- Hemoglobin and creatinine.
- TSH and Vitamin D.
- Other configured biomarkers.

Patients and authorized doctors can view historical results and visualize changes using interactive charts.

### Appointment Management

- Doctor availability and weekly schedules.
- 30-minute appointment slots.
- Slot generation based on doctor schedules.
- Booking, confirmation, cancellation and rescheduling.
- Completed appointment and status tracking.
- Conflict prevention and reuse of cancelled slots.
- Patient and doctor notifications.
- Role- and relationship-based appointment access.

### Reports and Prescriptions

Doctors can create clinical records for their assigned patients.

**Prescriptions include:**
- Medicine details.
- Dosage, frequency and duration.
- Instructions.
- Doctor and patient association.

**Medical reports include:**
- Report title and summary.
- Clinical content and doctor notes.
- Draft and publication status.
- Publication timestamp.
- PDF generation.

Patients can access reports published for them.

## Workflows

**Patient:** Register/sign in → discover a doctor → book an appointment → view medical history and biomarker trends → access prescriptions and published reports.

**Doctor:** Sign in after approval → manage availability → review appointments and assigned patients → record test results → create prescriptions/reports → publish reports.

**Administrator:** Sign in → manage users and doctors → approve doctor accounts → manage appointments and departments → review audit activity.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend framework | React 18 | Component-based user interface |
| Build tooling | Vite | Frontend development and production builds |
| Styling | Tailwind CSS | Utility-first responsive styling |
| Routing | React Router | Client-side navigation |
| HTTP client | Axios | Frontend-to-backend API communication |
| Forms | React Hook Form | Form state and submission handling |
| Validation | Zod | Schema-based input validation |
| Charts | Recharts | Biomarker and data visualisation |
| Animation | Framer Motion | UI transitions and motion |
| Real-time client | Socket.IO Client | Real-time event communication |
| Backend runtime | Node.js | JavaScript server runtime |
| API framework | Express.js | REST API and middleware |
| ORM / data access | Prisma | Database schema and queries |
| Database | SQLite | Relational data persistence |
| Authentication | JSON Web Token (JWT) | Authenticated API access |
| Password security | bcrypt | Password hashing |
| Real-time server | Socket.IO | Server-side real-time communication |
| PDF generation | PDFKit | Medical report PDF generation |
| API documentation | Swagger / OpenAPI | Interactive API documentation |
| Security headers | Helmet | HTTP security headers |
| Rate limiting | express-rate-limit | Request rate controls |
| Scheduled jobs | node-cron | Scheduled background tasks |

### Frontend

The frontend is a React single-page application built with Vite. It uses React Router for navigation and Axios for communication with backend APIs. Tailwind CSS provides the styling foundation, while React Hook Form and Zod support form handling and validation.

Recharts is used for presenting biomarker history and trends. Framer Motion supports interface transitions, and Socket.IO Client provides the client-side real-time communication layer.

### Backend

The backend is built with Node.js and Express.js. It exposes REST APIs for authentication, user and doctor management, appointments, patient records, biomarker results, prescriptions and reports.

Prisma provides the application’s database access layer. JWT authentication and role-based authorization protect API operations. Additional middleware and libraries support request validation, security headers, rate limiting, PDF generation, API documentation, real-time events and scheduled jobs.

### Database and Data Access

SQLite is used as the relational database, with Prisma managing schema access and migrations. The data model supports users and roles, doctor profiles, departments, appointments, patient records, biomarker definitions and results, prescriptions, reports, reviews, favourites, notifications and audit events.

Prisma migrations and the seed workflow are used to prepare the development database. Consult the Prisma schema and migrations for the authoritative field definitions and relationships.

## Architecture

The React frontend communicates with the Express backend through HTTP APIs. The backend applies authentication, authorization and request validation before accessing application data through Prisma. Socket.IO supports real-time communication, while report-generation and scheduled-job components handle supporting tasks.

```text
┌────────────────────────────────────────────────────┐
│                   React Frontend                   │
│       Patient Portal | Doctor | Admin Workspace    │
│                                                    │
│ React Router | Axios | Tailwind CSS | Recharts     │
│ React Hook Form | Zod | Framer Motion              │
│                 Socket.IO Client                   │
└────────────────────────┬───────────────────────────┘
                         │ HTTP / JSON
                         ▼
┌────────────────────────────────────────────────────┐
│                Node.js + Express API               │
│                                                    │
│ Authentication → Authorization → Validation        │
│ Patient | Doctor | Admin | Appointment Services    │
│ Report Generation | Notifications | Socket.IO      │
└────────────────────────┬───────────────────────────┘
                         │ Prisma
                         ▼
┌────────────────────────────────────────────────────┐
│                    SQLite Database                 │
│                                                    │
│ Users | Doctors | Patients | Appointments          │
│ Biomarkers | Prescriptions | Reports | Audit Logs  │
└────────────────────────────────────────────────────┘
```

- **Frontend:** renders role-specific workspaces, forms, dashboards and charts.
- **Backend:** exposes APIs and coordinates business rules.
- **Authentication and authorization:** verify identity, roles and record relationships.
- **Prisma:** provides structured database access and migration support.
- **Real-time layer:** supports event-based communication through Socket.IO.
- **Reporting:** generates PDF medical reports through PDFKit.

## Project Structure

The repository separates the frontend and backend applications. The following is a high-level view; check the repository for the exact current file and module names.

```text
HealthTech-Application/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   ├── package.json
│   └── ...
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   ├── src/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── services/
│   │   └── ...
│   ├── package.json
│   └── ...
├── start-backend.cmd
├── start-frontend.cmd
├── package-lock.json
└── README.md
```

## Installation

### Prerequisites

- Node.js 20.19+ or 22.12+.
- npm.
- Git.
- SQLite (used by the configured Prisma database).
- Visual Studio Code or another code editor.

### 1. Clone the repository

```bash
git clone https://github.com/AdityaGawande1/HealthTech-Application.git
cd HealthTech-Application
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure the backend environment

Copy the example environment file if it exists:

```powershell
Copy-Item .env.example .env
```

Set the required values in `backend/.env`. Use the repository's `.env.example` and backend configuration as the source of truth for variable names.

### 4. Prepare the database

```bash
npx prisma migrate deploy
npx prisma generate
npm run db:seed
```

The seed command recreates development demonstration data. Do not run it against a database containing data you need to preserve.

### 5. Install frontend dependencies

Open another terminal from the project root:

```bash
cd frontend
npm install
```

## Environment Variables

Create and configure `backend/.env` using the supplied `.env.example`.

- Configure a strong, unique JWT secret.
- Configure the database URL expected by Prisma.
- Add any other values required by the backend configuration.
- Never commit `.env` files, passwords, tokens or private keys.

Do not guess environment variable names; use the committed example file and source configuration.

## Run the Application

From the project root, start the backend:

```powershell
.\start-backend.cmd
```

Start the frontend in a second terminal:

```powershell
.\start-frontend.cmd
```

Open the frontend:

- **Frontend:** `http://localhost:5173`
- **Backend:** `http://localhost:3001`
- **API health:** `http://localhost:3001/api/health`
- **API documentation:** `http://localhost:3001/api-docs`

### Build and validation

Build the frontend:

```bash
cd frontend
npm run build
```

Validate Prisma from the backend directory:

```bash
cd backend
npx prisma validate
npx prisma migrate status
```

Use the scripts defined in the committed `package.json` files as the source of truth.

## API Documentation

Swagger/OpenAPI documentation is available at:

```text
http://localhost:3001/api-docs
```

The backend exposes API operations for authentication, patient and doctor workspaces, appointments, biomarker records, prescriptions, reports, administration and related platform functions. Refer to the live Swagger documentation and backend route files for the exact endpoint paths, methods, request schemas and response formats.

## Security

The backend includes multiple security controls:

- JWT authentication for protected API routes.
- Role-based authorization.
- bcrypt password hashing.
- Server-side permission checks.
- Zod request validation.
- Authentication rate limiting.
- Helmet security headers.
- CORS configuration.
- Audit logging.
- Protected API routes.
- Patient/doctor relationship checks.
- Appointment ownership checks.

Medical-data access is enforced by the backend rather than relying only on frontend navigation. A production deployment should still undergo a dedicated security, privacy and compliance review.

## Testing and Verification

Important workflows to verify before release:

| Area | Test | Expected result |
|---|---|---|
| Authentication | Register and sign in with valid details | Account and session are handled correctly |
| Authorization | Access a protected route without valid authentication | Request is rejected |
| Doctor access | Sign in with an unapproved doctor account | Access follows the approval rule |
| Appointments | Book an available slot | Appointment is created |
| Scheduling | Attempt to book an occupied slot | Conflicting booking is prevented |
| Scheduling | Cancel an appointment | Slot becomes reusable where configured |
| Patient records | Access another patient's restricted record | Unauthorized access is denied |
| Biomarkers | Add and view test results | Authorized historical results are available |
| Prescriptions | Create and view a prescription | Correct patient/doctor association is maintained |
| Reports | Publish a medical report | Published report is available to the intended patient |
| PDF | Download an available report | PDF is generated and returned |
| Administration | Approve or reject a doctor | Doctor access state is updated |
| Audit | Perform an administrative action | Relevant audit activity is recorded |

### Pre-submission checklist

- [ ] Backend starts without errors.
- [ ] Prisma schema validates.
- [ ] Database migrations apply successfully.
- [ ] Seed process completes in a development database.
- [ ] Frontend starts and builds successfully.
- [ ] Patient, doctor and administrator access rules are verified.
- [ ] Appointment conflict handling is tested.
- [ ] Patient record access restrictions are tested.
- [ ] Report and PDF workflows are verified.
- [ ] No secrets or `.env` files are committed.

Only mark tests as passed after observing the expected result.

## Demo Data

The development seed includes fictional demonstration data:

- 1 administrator.
- 8 doctors.
- 10 patients.
- Multiple departments.
- Doctor availability.
- Appointments.
- Biomarker definitions and historical test results.
- Prescriptions and medical reports.
- Reviews, favourite doctors, notifications and audit events.

The seeded data is intended for local demonstration and testing only. Do not use demonstration credentials or fictional records in a production environment.

## Screenshots and Demo

Add genuine screenshots of the running application to the repository. Suggested screenshots:

```text
docs/
└── screenshots/
    ├── patient-dashboard.png
    ├── doctor-discovery.png
    ├── appointment-booking.png
    ├── biomarker-trends.png
    ├── doctor-workspace.png
    └── admin-dashboard.png
```

After adding the screenshots, reference the actual repository paths in this section.

**Live Demo:** Add a URL only after deployment and verification.

**Demo Video:** Add a public video link if a demonstration is recorded and uploaded.

## Limitations and Future Work

Potential areas for further development include:

- Secure email-based password recovery.
- Email and SMS appointment reminders.
- HTTP-only cookie authentication and refresh-token management.
- Advanced pagination and filtering.
- External calendar integration.
- Cloud deployment and secure medical document storage.
- Automated unit, integration and end-to-end testing.
- Production monitoring, backup and recovery procedures.
- Comprehensive security, privacy and accessibility review.

## Disclaimer

HealthTECH is a demonstration healthcare platform developed for educational and software-development purposes. It uses fictional/demo data and does not provide medical diagnosis or emergency medical services. It must not be used as a substitute for professional medical advice, diagnosis or treatment.

## Author

**Aditya Gawande**

- GitHub: [@AdityaGawande1](https://github.com/AdityaGawande1)
- Repository: [HealthTECH Application](https://github.com/AdityaGawande1/HealthTech-Application)
- Email: adityagawande050@gmail.com

---

<p align="center">
  <strong>HealthTECH — Connect. Monitor. Manage.</strong><br/>
  Bringing healthcare workflows together through a connected digital platform.
</p>
