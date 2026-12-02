<div align="center">

# 🎓 College TechFest Website

### One platform. Every event. Unforgettable memories.

A collaborative web platform for discovering the college tech fest, exploring events, registering participants, managing schedules, and coordinating the fest team.

![Status](https://img.shields.io/badge/Project-Planning-blue?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Team%20Project-purple?style=for-the-badge)
![License](https://img.shields.io/badge/License-To%20Be%20Decided-lightgrey?style=for-the-badge)

**Repository:** `college-techfest-website`

</div>

---

## 📌 Table of Contents

- [1. Project Overview](#-1-project-overview)
- [2. Goals and Scope](#-2-goals-and-scope)
- [3. Users and Roles](#-3-users-and-roles)
- [4. Main Features and Modules](#-4-main-features-and-modules)
- [5. Suggested Technology Stack](#-5-suggested-technology-stack)
- [6. Website Pages](#-6-website-pages)
- [7. Project File Structure](#-7-project-file-structure)
- [8. Database Design](#-8-database-design)
- [9. API Plan](#-9-api-plan)
- [10. End-to-End User Activities](#-10-end-to-end-user-activities)
- [11. Team Roles and Responsibilities](#-11-team-roles-and-responsibilities)
- [12. Development Roadmap](#-12-development-roadmap)
- [13. Git and GitHub Workflow](#-13-git-and-github-workflow)
- [14. Testing and Quality Checklist](#-14-testing-and-quality-checklist)
- [15. Security and Deployment](#-15-security-and-deployment)
- [16. Future Enhancements](#-16-future-enhancements)
- [17. Getting Started](#-17-getting-started)
- [18. Contribution Guidelines](#-18-contribution-guidelines)

---

## 🎯 1. Project Overview

The **College TechFest Website** is a team-developed website intended to serve as the central digital platform for a college technical festival. It will provide students and visitors with information about the fest, technical and cultural events, event rules, schedules, venues, announcements, and registration.

The platform will also provide an administrative area where authorized organizers can manage events, review registrations, publish announcements, and update schedules.

> **Project status:** Planning and design. Final technology choices, branding, event details, and deployment environment should be confirmed by the team before implementation.

## 🚀 2. Goals and Scope

### Primary goals

1. Present the fest through an attractive, responsive website.
2. Display all events with descriptions, dates, venues, rules, and eligibility.
3. Allow participants to register for individual or team events.
4. Give participants a way to view registration status and event details.
5. Provide organizers with tools to manage events and registrations.
6. Publish schedules, notices, FAQs, and contact information.
7. Keep participant information organized in a structured database.

### Project scope

| In scope | Out of scope for the first release |
|---|---|
| Home page and fest information | Native Android/iOS application |
| Event listing and event details | Complex payment settlement system |
| Participant registration | Facial recognition/check-in |
| Team registration (if required) | AI-based event recommendations |
| Admin dashboard | Multi-college SaaS platform |
| Announcements and schedule | Live streaming infrastructure |
| Basic registration reports | Advanced analytics platform |

## 👥 3. Users and Roles

| Role | Main permissions |
|---|---|
| Visitor | Browse public pages, events, schedule, FAQs |
| Participant | Register, manage own profile, view own registrations |
| Event Coordinator | View registrations for assigned events and update permitted event information |
| Admin | Manage users, events, registrations, announcements, and reports |
| Super Admin (optional) | Manage admin accounts, roles, and system-wide settings |

Access must be enforced on the backend. Hiding an admin button in the frontend is not sufficient security.

## 🧩 4. Main Features and Modules

### A. Public website
- Attractive hero section with fest name, theme, dates, and registration call-to-action.
- About the fest, college, organizing committee, and sponsors.
- Event categories such as coding, robotics, quizzes, workshops, gaming, and cultural activities.
- Event cards with event name, image, date, venue, and registration status.
- Detailed event pages with rules, team size, eligibility, prizes, and coordinator contact.
- Schedule/timetable grouped by day and venue.
- Announcements, FAQs, gallery, and contact page.
- Responsive navigation and footer.

### B. Authentication and participant profile
- Participant sign-up, login, and logout.
- Password hashing; never store plain-text passwords.
- Profile fields such as name, email, phone, college, and year/department.
- Optional email verification and password reset.
- Role-based access to protected pages.

### C. Event registration
- Register for an event as an individual or team.
- Validate required fields, team size, duplicate registrations, and registration deadlines.
- Generate a unique registration/reference number.
- Show confirmation and registration status.
- Allow cancellation only according to the event policy.
- Optional QR-code pass and check-in support in a later phase.

### D. Admin dashboard
- Dashboard summary: total events, participants, registrations, and pending items.
- Create, edit, publish, unpublish, and archive events.
- Set registration opening/closing dates and capacity.
- View, search, filter, and export registrations.
- Update registration status where the workflow permits.
- Publish announcements and edit the schedule.
- Manage coordinator assignments and basic reports.

### E. Communication
- Registration confirmation message/email (if an email service is configured).
- Important announcements and schedule changes.
- Contact form with validation and spam protection.
- Clear error, empty, loading, and success states throughout the website.

## 🛠️ 5. Suggested Technology Stack

The team should select one stack and keep it consistent. The following is a practical example, not a mandatory choice.

| Layer | Suggested option | Responsibility |
|---|---|---|
| Frontend | React + Vite | Pages, components, forms, dashboard |
| Styling | Tailwind CSS or CSS Modules | Responsive design and reusable styling |
| Backend | Node.js + Express | REST APIs and business logic |
| Database | MySQL | Users, events, teams, registrations, schedules |
| Authentication | Session or JWT-based auth | Secure login and authorization |
| Image storage | Cloudinary or object storage | Event and gallery images |
| Email | SMTP/email provider | Confirmation and notices |
| Version control | Git + GitHub | Collaboration and code review |
| Deployment | Vercel (frontend) + Render/Railway (API) + managed DB | Hosting |

Alternative stacks are acceptable (for example, Django + PostgreSQL). Decide the stack before creating implementation branches.

## 🖥️ 6. Website Pages

| Page | Route example | Purpose |
|---|---|---|
| Home | `/` | Fest introduction and featured events |
| About | `/about` | Fest story and organizing team |
| Events | `/events` | Browse and filter all events |
| Event details | `/events/:slug` | Rules, prizes, venue, registration |
| Schedule | `/schedule` | Day-wise timetable |
| Sponsors | `/sponsors` | Sponsor information |
| Gallery | `/gallery` | Photos and highlights |
| FAQ | `/faq` | Common questions |
| Contact | `/contact` | Contact details and enquiry form |
| Register | `/register` | Create participant account |
| Login | `/login` | Participant/admin login |
| My dashboard | `/dashboard` | Profile and own registrations |
| Admin dashboard | `/admin` | Organizer management tools |

Routes are examples and may be changed during implementation.

## 🗂️ 7. Project File Structure

Suggested structure for a React + Express + MySQL implementation:

```text
college-techfest-website/
│
├── README.md
├── .gitignore
├── .env.example
├── package.json                 # Optional root scripts/workspaces
│
├── docs/
│   ├── project-plan.md
│   ├── database-schema.md
│   ├── api-documentation.md
│   ├── wireframes/
│   └── meeting-notes/
│
├── client/
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── favicon.ico
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── layout/
│   │   │   ├── events/
│   │   │   └── forms/
│   │   ├── pages/
│   │   │   ├── Home/
│   │   │   ├── About/
│   │   │   ├── Events/
│   │   │   ├── Schedule/
│   │   │   ├── Auth/
│   │   │   ├── Dashboard/
│   │   │   └── Admin/
│   │   ├── routes/
│   │   ├── services/            # API calls
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── utils/
│   │   ├── styles/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── server/
│   ├── src/
│   │   ├── config/              # Database and environment config
│   │   ├── controllers/
│   │   ├── middleware/          # Auth, roles, validation, errors
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── validators/
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   ├── migrations/
│   ├── seeders/
│   └── package.json
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
├── tests/
│   ├── client/
│   ├── server/
│   └── integration/
│
└── .github/
    └── workflows/
        └── ci.yml                # Optional automated checks
```

**Folder responsibilities**
- `client/src/components`: reusable UI pieces such as navbar, footer, event cards, and form controls.
- `client/src/pages`: complete route-level screens.
- `client/src/services`: frontend API communication; keep fetch/axios logic out of page components.
- `server/src/routes`: API endpoint definitions.
- `server/src/controllers`: request/response handling.
- `server/src/services`: business rules such as registration capacity and duplicate checks.
- `server/src/middleware`: authentication, authorization, validation, and centralized error handling.
- `database`: SQL schema and sample data.
- `docs`: planning, diagrams, API notes, and team decisions.

## 🗄️ 8. Database Design

The following is a normalized starter schema for MySQL. Confirm the final fields with the actual event-registration rules before creating migrations.

### Entity relationship overview

```text
USERS ─────< REGISTRATIONS >───── EVENTS
  │                │                 │
  │                │                 ├────< EVENT_COORDINATORS >──── USERS
  │                │                 │
  │                └────< TEAM_MEMBERS >──── TEAMS
  │
  └────< ANNOUNCEMENTS (created_by)

EVENTS ─────< SCHEDULES
```

### Tables and important columns

#### 1. `users`
Stores participant and admin accounts.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key, auto increment |
| full_name | VARCHAR(120) | Required |
| email | VARCHAR(160) | Required, unique |
| phone | VARCHAR(20) | Optional; validate format |
| password_hash | VARCHAR(255) | Required for password login |
| college | VARCHAR(160) | Optional |
| department | VARCHAR(100) | Optional |
| year_of_study | VARCHAR(30) | Optional |
| role | ENUM | `participant`, `coordinator`, `admin`, `super_admin` |
| created_at | TIMESTAMP | Default current timestamp |
| updated_at | TIMESTAMP | Update automatically |

#### 2. `events`
Stores all fest events.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key |
| title | VARCHAR(160) | Required |
| slug | VARCHAR(180) | Unique |
| description | TEXT | Required |
| category | VARCHAR(80) | Required |
| venue | VARCHAR(160) | Optional |
| event_date | DATE | Optional until scheduled |
| start_time | TIME | Optional |
| end_time | TIME | Optional |
| registration_open_at | DATETIME | Optional |
| registration_close_at | DATETIME | Optional |
| max_participants | INT | Nullable = no fixed limit |
| min_team_size | INT | Default 1 |
| max_team_size | INT | Default 1 |
| rules | TEXT | Optional |
| prizes | TEXT | Optional |
| banner_url | VARCHAR(500) | Optional |
| status | ENUM | `draft`, `published`, `cancelled`, `completed` |
| created_by | BIGINT | FK → users.id |
| created_at | TIMESTAMP | Default current timestamp |
| updated_at | TIMESTAMP | Update automatically |

#### 3. `registrations`
One registration record per participant/event entry or team entry. The chosen registration model must be applied consistently.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key |
| registration_code | VARCHAR(40) | Unique public reference |
| event_id | BIGINT | FK → events.id |
| user_id | BIGINT | FK → users.id; registrant/team leader |
| team_id | BIGINT | Nullable FK → teams.id |
| registration_type | ENUM | `individual`, `team` |
| status | ENUM | `pending`, `confirmed`, `cancelled`, `waitlisted` |
| registered_at | TIMESTAMP | Default current timestamp |

Add a unique constraint for the chosen duplicate-registration rule, such as `(event_id, user_id)` for individual registrations. Team registrations need a clearly defined uniqueness rule too.

#### 4. `teams`
Stores teams created for team-based events.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key |
| event_id | BIGINT | FK → events.id |
| team_name | VARCHAR(120) | Required |
| leader_user_id | BIGINT | FK → users.id |
| created_at | TIMESTAMP | Default current timestamp |

#### 5. `team_members`
Maps users to teams.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key |
| team_id | BIGINT | FK → teams.id |
| user_id | BIGINT | FK → users.id |
| member_role | ENUM | `leader`, `member` |
| joined_at | TIMESTAMP | Default current timestamp |

Add a unique constraint on `(team_id, user_id)` to prevent duplicate membership.

#### 6. `event_coordinators`
Maps one or more coordinators to an event.

| Column | Type | Rules |
|---|---|---|
| event_id | BIGINT | FK → events.id |
| user_id | BIGINT | FK → users.id |
| assigned_at | TIMESTAMP | Default current timestamp |

Use `(event_id, user_id)` as the composite primary key.

#### 7. `schedules`
Stores sessions and event timings.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key |
| event_id | BIGINT | Nullable FK → events.id |
| title | VARCHAR(160) | Required |
| description | TEXT | Optional |
| venue | VARCHAR(160) | Required |
| start_at | DATETIME | Required |
| end_at | DATETIME | Required |
| created_by | BIGINT | FK → users.id |

#### 8. `announcements`
Stores official updates.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary key |
| title | VARCHAR(180) | Required |
| message | TEXT | Required |
| visibility | ENUM | `public`, `participants`, `admins` |
| published_at | DATETIME | Nullable until published |
| created_by | BIGINT | FK → users.id |
| created_at | TIMESTAMP | Default current timestamp |

### Database rules

- Use primary keys and foreign keys for referential integrity.
- Add indexes to frequently searched fields such as `events.slug`, `events.status`, `registrations.event_id`, and `registrations.user_id`.
- Store password hashes only; use a modern password-hashing library such as Argon2 or bcrypt.
- Use transactions when creating a team and its registration so partial records are not left behind.
- Check event capacity and registration deadlines on the server, not only in the browser.
- Decide how cancellations, waitlists, and duplicate entries work before implementation.
- Store timestamps consistently (prefer UTC in the database) and display them in the fest's local timezone.

## 🔌 9. API Plan

Example REST endpoints for the suggested backend:

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create account |
| POST | `/api/auth/login` | Public | Sign in |
| POST | `/api/auth/logout` | Authenticated | Sign out |
| GET | `/api/events` | Public | List published events |
| GET | `/api/events/:slug` | Public | Event details |
| POST | `/api/registrations` | Participant | Register for event |
| GET | `/api/registrations/me` | Participant | Own registrations |
| DELETE | `/api/registrations/:id` | Owner/admin | Cancel if policy allows |
| GET | `/api/schedule` | Public | View schedule |
| GET | `/api/announcements` | Public/role-filtered | View notices |
| GET | `/api/admin/dashboard` | Admin | Dashboard metrics |
| POST | `/api/admin/events` | Admin | Create event |
| PATCH | `/api/admin/events/:id` | Admin | Update event |
| GET | `/api/admin/registrations` | Admin/coordinator | Review registrations |
| PATCH | `/api/admin/registrations/:id` | Authorized staff | Update status |
| POST | `/api/admin/announcements` | Admin | Publish notice |

All endpoints should validate input, return consistent error responses, and enforce permissions on the server.

## 🔄 10. End-to-End User Activities

### Participant journey
1. Opens the website and views the fest landing page.
2. Browses events by category or searches by event name.
3. Opens an event detail page and checks eligibility, rules, date, venue, and team size.
4. Creates an account or logs in.
5. Completes the registration form.
6. For a team event, creates a team and adds members according to the event rules.
7. Server validates the deadline, capacity, eligibility, and duplicate-registration policy.
8. System creates a registration code and saves the record.
9. Participant sees a confirmation page and the entry in **My Dashboard**.
10. Participant checks announcements and the latest schedule before attending.

### Admin journey
1. Admin signs in through the protected admin route.
2. Creates an event in draft status.
3. Adds description, category, venue, schedule, rules, team size, capacity, and registration dates.
4. Reviews the event preview and publishes it.
5. Monitors registrations and filters by event/status.
6. Assigns coordinators and publishes schedule updates or announcements.
7. Exports the required participant list for event operations.
8. Marks events completed and archives outdated information after the fest.

### Event coordinator journey
1. Signs in and views assigned events.
2. Checks participant/team lists for those events only.
3. Helps verify registrations and answer event-specific queries.
4. Uses the latest schedule and venue information.
5. Updates check-in status only if that feature is implemented and permission is granted.

### Organizing team activities beyond coding
- Confirm fest name, logo, theme, dates, venues, event list, rules, prizes, and contact persons.
- Collect approved text, images, sponsor logos, and FAQs.
- Decide registration policies, team limits, cancellation rules, and capacity.
- Review page designs with the organizing committee.
- Test the website with sample participants and coordinators.
- Prepare a support process for incorrect registrations and schedule changes.
- Keep a backup/export of essential registration data before and during the fest.

## 🤝 11. Team Roles and Responsibilities

Adjust the assignments to match the actual number and skills of team members.

| Workstream | Responsibilities | Deliverables |
|---|---|---|
| Project Lead | Scope, task tracking, integration, reviews | Project board, milestones |
| UI/UX Designer | User flows, wireframes, color/type system | Figma/wireframes, design guide |
| Frontend Developer(s) | Pages, components, forms, responsive UI | Working client application |
| Backend Developer(s) | APIs, authentication, validation, permissions | Tested API |
| Database Developer | ER diagram, schema, migrations, seed data | Database scripts |
| QA/Documentation | Test cases, bug reports, README, user guide | Test report and docs |
| Content/Media | Event copy, images, sponsor assets | Approved website content |

One person may own multiple workstreams. Every task should have one directly responsible owner and a reviewer.

## 🗓️ 12. Development Roadmap

A sample six-phase plan; the team can convert these phases into weekly milestones.

| Phase | Activities | Completion criteria |
|---|---|---|
| 1. Discovery | Confirm requirements, users, pages, policies, stack | Approved scope and task list |
| 2. Design | User flows, wireframes, branding, responsive layouts | Design reviewed by team |
| 3. Foundation | Git setup, project scaffolding, DB connection, base layout | App runs locally |
| 4. Core build | Events, auth, registration, dashboard, admin tools | Main flows work end-to-end |
| 5. QA | Functional, responsive, security, and integration testing | Critical bugs resolved |
| 6. Launch | Production config, deployment, smoke tests, handover | Live site and documentation |

### Suggested task backlog

- [ ] Confirm project requirements and fest details.
- [ ] Finalize the technology stack and database.
- [ ] Create a wireframe for every required page.
- [ ] Agree on color palette, typography, logo, and design components.
- [ ] Initialize GitHub repository and branch protection.
- [ ] Create frontend and backend project structure.
- [ ] Configure database connection and migrations.
- [ ] Build responsive navbar, footer, and common layout.
- [ ] Build home, about, events, event details, schedule, FAQ, and contact pages.
- [ ] Implement authentication and role-based authorization.
- [ ] Implement individual and team registration.
- [ ] Add validation, duplicate checks, capacity checks, and registration codes.
- [ ] Build participant dashboard.
- [ ] Build admin dashboard and event management.
- [ ] Add announcements and registration exports.
- [ ] Add error handling, loading states, and empty states.
- [ ] Write unit and integration tests.
- [ ] Test on mobile, tablet, and desktop.
- [ ] Review accessibility, performance, and security.
- [ ] Deploy frontend, backend, and database.
- [ ] Run production smoke tests and prepare handover documentation.

## 🌿 13. Git and GitHub Workflow

### Branch strategy

- `main` — stable, reviewed code.
- `develop` — integrated development branch (optional for a small team).
- `feature/homepage`, `feature/event-registration` — individual features.
- `fix/login-validation` — bug fixes.
- `docs/project-readme` — documentation changes.

### Typical contribution workflow

```bash
# Clone the repository
git clone https://github.com/<organization-or-username>/college-techfest-website.git
cd college-techfest-website

# Create a feature branch
git checkout -b feature/event-listing

# Review changes
git status
git add .
git commit -m "feat: add event listing page"

# Push the branch
git push -u origin feature/event-listing
```

Then open a Pull Request, describe the change, attach screenshots for UI work, link the related issue, request a review, and merge only after checks pass.

### Commit message examples

- `feat: add participant registration`
- `fix: prevent duplicate event entries`
- `docs: add database schema`
- `style: improve mobile navigation`
- `test: cover registration validation`

Never commit `.env`, passwords, API keys, database dumps containing personal data, or private participant information.

## 🧪 14. Testing and Quality Checklist

### Functional testing
- [ ] Public pages load and navigation links work.
- [ ] Event filters and event detail pages show correct information.
- [ ] Registration rejects missing or invalid fields.
- [ ] Duplicate registrations are handled correctly.
- [ ] Closed/full events cannot accept new registrations.
- [ ] Team size and member rules are enforced.
- [ ] Participants can view only their own registrations.
- [ ] Coordinators can access only assigned event data.
- [ ] Admin actions require admin authorization.
- [ ] Announcements and schedule updates display correctly.

### UI and accessibility
- [ ] Layout works on mobile, tablet, and desktop.
- [ ] Forms have labels and understandable validation messages.
- [ ] Keyboard navigation and visible focus states work.
- [ ] Images have meaningful alt text.
- [ ] Text contrast is readable.
- [ ] Loading, empty, success, and error states are designed.

### Security and reliability
- [ ] Passwords are hashed.
- [ ] Secrets are stored in environment variables.
- [ ] Server validates all incoming data.
- [ ] Authorization is checked on every protected API.
- [ ] SQL queries use parameterized statements/ORM protections.
- [ ] Rate limiting and safe error messages are configured.
- [ ] CORS and HTTPS are configured for production.
- [ ] Database backups and recovery steps are documented.

## 🔐 15. Security and Deployment

### Environment variables

Create a local `.env` file for secrets and keep it out of Git. Use `.env.example` to document required variable names with safe placeholder values.

Example variable names:

```env
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:5173

DB_HOST=localhost
DB_PORT=3306
DB_NAME=college_techfest
DB_USER=your_local_db_user
DB_PASSWORD=replace_with_local_password

AUTH_SECRET=replace_with_a_long_random_secret
EMAIL_HOST=
EMAIL_PORT=
EMAIL_USER=
EMAIL_PASSWORD=
```

Do not use the example values as production credentials. Generate strong secrets and configure them in the hosting provider's secret manager.

### Deployment checklist
1. Create production database and apply migrations.
2. Configure backend environment variables.
3. Deploy backend and verify health/API endpoints.
4. Configure frontend API base URL and deploy frontend.
5. Configure CORS, HTTPS, and domain settings.
6. Create the first admin securely; do not expose a public admin-signup route.
7. Test registration, login, event browsing, and admin workflows in production.
8. Set up backups, logs, and an incident contact.
9. Publish the production URL in this README after launch.

**Live website:** _Add deployment URL here after launch._

## 💡 16. Future Enhancements

- QR-code tickets and event check-in.
- Email/SMS reminders and registration receipts.
- Online payment integration through a compliant payment provider.
- Certificate generation and participant downloads.
- Live event announcements and schedule notifications.
- Gallery and post-event feedback.
- Analytics for organizers.
- PWA/offline-friendly event information.
- Multi-language support.

## ▶️ 17. Getting Started

The exact commands depend on the final stack. For the suggested React + Express setup, the team can use this as a starting point after the project scaffolding is committed.

### Prerequisites
- Git
- Node.js LTS and npm
- MySQL 8 or a compatible managed MySQL service

### Setup

```bash
# Clone the repository
git clone https://github.com/<organization-or-username>/college-techfest-website.git
cd college-techfest-website

# Install frontend dependencies
cd client
npm install

# Start frontend (if scripts are configured)
npm run dev
```

In a second terminal:

```bash
cd college-techfest-website/server
npm install

# Configure server/.env using the required variables
# Run migrations/seed scripts after they are added
npm run dev
```

Before the first run, the team must add the actual `package.json` scripts, database migrations, and environment configuration for the chosen stack. These commands are a scaffold guide, not a claim that the application is already implemented.

## 🤝 18. Contribution Guidelines

1. Pick or create a GitHub Issue before starting significant work.
2. Assign an owner and define acceptance criteria.
3. Create a feature branch from the agreed development branch.
4. Keep commits focused and use clear commit messages.
5. Test the feature locally before opening a Pull Request.
6. Include screenshots for visible UI changes.
7. Request at least one teammate review.
8. Update documentation when routes, APIs, schema, or setup steps change.
9. Never commit secrets or real participant data.
10. Merge only after review and required checks pass.

---

<div align="center">

### ✨ Built together, celebrated together.

**College TechFest Website — making the fest easier to discover, join, and manage.**

_This README is the project blueprint. Update it as the team finalizes requirements and implements each module._

</div>
