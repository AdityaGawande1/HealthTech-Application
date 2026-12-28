FixIt --- Smart Complaint & Maintenance Management System
Report it. Track it. Fix it.

FixIt is a MERN-stack application for organising maintenance requests
through a structured workflow connecting residents or users,
administrators, and technicians. It brings complaint reporting,
assignment, progress tracking, and resolution coordination into one
application.
Project status: Academic / portfolio project. Feature availability
should be verified against the current running application before
being described as production-ready.

Overview
Maintenance issues are often reported through calls, messages, or
informal conversations. Without a central system, it can be difficult to
know whether a request was received, who is responsible for it, and
whether the issue has been resolved.

FixIt provides a central place to:
- Record maintenance requests with relevant details.
- Give users visibility into complaint progress.
- Help administrators review requests and coordinate technicians.
- Help technicians manage assigned work.
- Keep complaint information in a central database.
Core Features
User Portal
- User registration and sign-in.
- Submit maintenance complaints with a title, description, category,
  and location.
- View submitted complaints and their current status.
- Track complaint progress.
- Rate a resolved service request where the rating workflow is
  enabled.
Administrator Dashboard
- Dedicated administrator workspace.
- Review and manage complaints.
- Assign work to technicians.
- Update complaint status and coordinate request handling.
- View complaint and technician information.
Technician Dashboard
- Dedicated technician workspace.
- View work assigned to the signed-in technician.
- Update complaint progress.
- Add repair notes and completion information where supported.
Help and Assistance
- Help area for common maintenance questions and complaint-related
  guidance.
- AI responses depend on the configured provider and environment.
  Availability should be checked in the running application.
Application Workflows
User workflow

Register / Sign in → Create complaint → View complaint in dashboard →
Track progress → Rate after resolution, if enabled.

Administrator workflow

Sign in → Review incoming complaints → Assign a technician → Manage
status → Monitor resolution.

Technician workflow

Sign in → View assigned work → Update progress → Add repair notes →
Complete the task.
Technology Stack
  Layer               Technology             Purpose
  Frontend            React                  User interface
Build tooling       Vite                   Development and build
Routing             React Router           Client-side navigation
HTTP client         Axios                  Frontend-to-backend API communication
Backend runtime     Node.js                Server-side JavaScript
API framework       Express.js             REST API
Database            MongoDB                Persistent data storage
ODM                 Mongoose               Schemas and database operations
Authentication      JSON Web Token (JWT)   Authenticated requests
Password security   bcryptjs               Password hashing
Configuration       dotenv                 Environment variables
Architecture
The React client communicates with the Express API over HTTP. The API
handles requests, applies authentication and role checks, interacts with
MongoDB through Mongoose, and returns JSON responses.
┌──────────────────────────────────────────────────┐
│                  React Frontend                  │
│       User Dashboard | Admin | Technician        │
│              React Router + Axios                │
└────────────────────────┬─────────────────────────┘
                         │ HTTP / JSON
                         ▼
┌──────────────────────────────────────────────────┐
│               Node.js + Express API              │
│       Routes → Authentication → Role Checks      │
│                 Application Logic                │
└────────────────────────┬─────────────────────────┘
                         │ Mongoose
                         ▼
┌──────────────────────────────────────────────────┐
│                     MongoDB                      │
│                Users / Complaints                │
└──────────────────────────────────────────────────┘
- Frontend: Renders pages, manages navigation, and calls backend
  endpoints.
- Backend: Exposes API routes, validates requests, and coordinates
  application logic.
- Authentication middleware: Verifies JWT-protected requests.
- Role checks: Restrict role-specific operations.
- Models: Define and manage MongoDB documents.
Project Structure
The following is a high-level structure. Refer to the repository for the
exact current file list.
FixIt/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   └── package.json
├── server/
│   ├── config/
│   │   └── db.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── User.js
│   │   └── Complaint.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── complaintRoutes.js
│   │   ├── adminRoutes.js
│   │   ├── technicianRoutes.js
│   │   └── ...
│   ├── server.js
│   └── package.json
├── .gitignore
└── README.md
Getting Started
Prerequisites
Install the following before running the project:
- Node.js and npm.
- MongoDB Atlas account or a local MongoDB installation.
- Git.
- Visual Studio Code or another code editor.
1. Clone the repository
git clone https://github.com/AdityaGawande1/Fixtit.git
cd Fixtit
2. Install backend dependencies
cd server
npm install
3. Install frontend dependencies
Open a second terminal from the project root:
cd client
npm install
Use the package manager and lockfile committed in the repository if they
differ from these commands.
Environment Configuration
Create a server/.env file and configure the values required by the
backend.
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>/<database>
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
Optional bootstrap variables should only be added if the current server
implementation supports them.

Security notes
- Replace all placeholders with your own values.
- Use a strong, unique JWT secret.
- Ensure the MongoDB user has the required database permissions.
- Never commit .env files, passwords, database connection strings,
  or API keys.
- If AI assistance requires a provider key, use the exact environment
  variable expected by the source code; do not guess its name.
Run the Application
Run the backend and frontend in separate terminals.

Terminal 1 --- Backend
cd server
npm run dev
If the dev script is not available, check server/package.json and
use the configured start script.

Terminal 2 --- Frontend
cd client
npm run dev
Open the local URL printed by Vite. The example configuration uses
http://localhost:5173 for the frontend and port 5000 for the
backend. Ensure the frontend API URL and backend CORS origin match.
Build the frontend
cd client
npm run build
Use each package.json as the source of truth for available scripts.
API Overview
The backend is organised into REST-style route groups.

  API area            Responsibility
  /api/auth         Registration, login, and authentication
/api/complaints   Complaint operations
/api/admin        Administrator operations and complaint management
/api/technician   Technician assigned-work operations

An endpoint examined during development:
PUT /api/technician/update/:id
This endpoint is used in the technician complaint-update workflow. Its
route implementation defines the exact request body, response, and
access rules.

For the complete and authoritative endpoint list, inspect the route
files under server/routes/. Request methods, payload schemas, and
response examples are intentionally not guessed here.
Data Model Overview
- User: Stores account identity and role information used by
  authentication and role-based workflows. Passwords should be stored
  as hashes, not plain text.
- Complaint: Represents a maintenance request. The application
  uses complaint details, category, location, priority, status,
  submitter, and assigned-technician references. Workflow-related
  fields may include repair notes, status history, start/completion
  timestamps, and rating information.
The Mongoose schema files are the authoritative source for exact field
names, validation rules, and defaults.
Security
The project foundation includes:
- JWT authentication for protected API routes.
- Password hashing with bcryptjs.
- Middleware for authenticated requests.
- Role checks for administrator and technician operations.
- Environment variables for sensitive configuration.
- CORS configuration for the frontend origin.
Before production deployment, consider adding or reviewing rate
limiting, security headers, input sanitisation, robust validation,
centralised logging, monitoring, secure token storage, and
deployment-specific security controls.
Testing and Verification
The following workflows are important to test manually or through
automated tests.
  Area                    Test                    Expected result
  Authentication          Register with valid     Account is created
details                 

  Authentication          Login with valid        Authenticated response
credentials             

  Authentication          Login with incorrect    Request is rejected
password                

  Authorisation           Call a protected route  Access is denied
without a token         

  Complaints              Submit a valid          Complaint is saved
complaint               

  Validation              Submit incomplete       Validation error is
complaint details       returned

  User                    View own complaints     Permitted records are
returned

  Admin                   Review complaints       Admin can view
permitted records

  Assignment              Assign a technician     Assignment is updated

  Technician              View assigned work      Assigned records are
returned

  Technician              Update a complaint      Status or progress is
updated

  Resolution              Complete a complaint    Completion information
is recorded where
implemented
Rating                  Rate an eligible        Rating is saved
resolved complaint      according to business
rules
Pre-submission checklist
- [ ] Backend starts without errors.
- [ ] MongoDB connection succeeds.
- [ ] Frontend loads.
- [ ] Registration and login work.
- [ ] User can submit and view a complaint.
- [ ] Admin can review and assign work.
- [ ] Technician can view and update assigned work.
- [ ] Invalid requests return understandable errors.
- [ ] No secrets or .env files are committed.
- [ ] Setup instructions work from a fresh clone.
Only mark a test as passed after observing the expected result. Record
unverified behaviour as Not tested.
Screenshots and Demo
Add genuine screenshots of the running application to the repository.
Suggested structure:
docs/
└── screenshots/
    ├── landing-page.png
    ├── login-page.png
    ├── user-dashboard.png
    ├── create-complaint.png
    ├── admin-dashboard.png
    └── technician-dashboard.png
After adding the actual screenshot files, embed them using their
repository paths, for example:
![FixIt landing page](docs/screenshots/landing-page.png)
![User dashboard](docs/screenshots/user-dashboard.png)
![Admin dashboard](docs/screenshots/admin-dashboard.png)
![Technician dashboard](docs/screenshots/technician-dashboard.png)
- Live demo: Not currently provided. Add a URL only after
  deployment and verification.
- Demo video: Add a public video link if a demonstration is
  recorded and uploaded.
Code0 Development Experience
Code0, the VS Code extension specified for the assessment, was used as
an AI-assisted development companion to explore the codebase, understand
frontend/backend relationships, trace workflows, and investigate
potential issues.

AI suggestions were treated as investigation aids, not proof. Source
files and observed application behaviour remained the basis for
verification.
1. Repository architecture and codebase understanding
- Task: Understand the project structure, architecture, models,
  API route groups, and role-based workflows.
- Code0 contribution: Helped analyse the relationship between
  frontend pages, backend routes, models, and middleware.
- Verification: Compared the explanation with the actual project
  folders and relevant source files.
- Outcome: Created a clearer map of the application and where
  features were implemented.
2. Technician workflow investigation
- Task: Trace how a technician receives assigned work and updates
  a complaint.
- Code0 contribution: Helped follow the flow from the React
  technician dashboard through the Axios service to the Express route,
  authentication middleware, and complaint model.
- Verification: Inspected the referenced component, API service,
  route, and middleware.
- Outcome: Improved understanding of the end-to-end workflow and
  each layer's responsibilities.
3. Complaint rating and reopening behaviour
- Task: Investigate whether reopening a resolved and rated
  complaint clears its rating.
- Code0 contribution: Helped locate the relevant rating fields,
  rating endpoint, and administrator status-update logic.
- Verification: Compared the model and route logic to identify
  which fields the rating and reopen operations modify.
- Outcome: Highlighted a possible business-rule issue for further
  validation. This was an investigation, not a confirmed defect.
4. API and role-based access investigation
- Task: Understand how authenticated users, administrators, and
  technicians interact with protected API operations.
- Code0 contribution: Helped locate route modules, JWT middleware,
  role checks, and assignment-related query logic.
- Verification: Reviewed the middleware and relevant route
  handlers to understand access conditions.
- Outcome: Improved understanding of backend access control and
  helped focus manual checks on role-specific operations.
5. Development debugging and implementation understanding
- Task: Investigate setup and runtime issues encountered during
  development.
- Code0 contribution: Assisted with targeted questions about
  project configuration, route/component references, API flow, and
  runtime behaviour.
- Verification: Compared suggestions with terminal output,
  application responses, and source files.
- Outcome: Used Code0 as a codebase exploration and debugging aid
  while retaining responsibility for validation.
Reflection
Code0 was useful for navigating a multi-folder codebase and tracing
behaviour across frontend, API, middleware, and database layers. It
helped locate related files and form an investigation plan. Reviewing
source code and observing application behaviour remained essential; an
AI explanation alone was not treated as proof that a feature worked
correctly.
Limitations and Future Work
The following are areas for further verification and improvement, not
confirmed defects unless reproduced:
- Add automated unit and API integration tests for critical workflows.
- Add pagination and advanced filtering for larger complaint lists
  where needed.
- Strengthen rate limiting, security headers, and production logging.
- Improve monitoring and error reporting for database and external
  AI-provider failures.
- Verify rating behaviour when a resolved complaint is reopened.
- Review status-transition rules for consistency across admin and
  technician actions.
- Add deployment configuration and a verified live demonstration.
- Expand accessibility, responsive-layout, and cross-browser testing.
Author
Aditya Gawande
- GitHub: @AdityaGawande1
- Repository: FixIt
- Email: adityagawande050@gmail.com
FixIt --- Report it. Track it. Fix it.

Built to make maintenance management more organised and transparent.
