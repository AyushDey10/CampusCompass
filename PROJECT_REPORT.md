# CampusCompass — Project Report

**A Centralized Student Companion Platform**

---

## 1. Project Title

**CampusCompass: A Web-Based Student Companion for Campus Events, Deadlines, Study Planning and Learning Resources**

Team: **Pixel Pioneers**
Live application: https://campus-compass-alpha-teal.vercel.app/
Source code: https://github.com/PixelPioneersBU/CampusCompass

---

## 2. Abstract

CampusCompass is a browser-based student companion application that consolidates four common academic needs — knowing what is happening on campus, tracking assignment and exam deadlines, planning study sessions, and finding useful learning resources — into one authenticated workspace. The frontend is implemented with HTML5, CSS3 and vanilla JavaScript as a static multi-page application. Supabase provides email/password authentication, email verification, password recovery and PostgreSQL storage, while Vercel hosts the static site. Each student signs in with a university enrollment number, which the application converts into a Bennett University email address. Personal records are queried per user, and Supabase Row Level Security is the intended database-level authorization mechanism. The current release implements account management, profile editing, a data-driven dashboard, a complete deadline tracker and a complete study planner; the events and resource modules are functional but rely on in-file sample data and browser storage rather than shared database records. The project demonstrates a lightweight, serverless architecture for a small academic web application.

---

## 3. Introduction

University students rely on a mixture of notice boards, messaging groups, learning-management portals and personal notes to keep up with campus life. Information is fragmented: an event may be announced in one place, an assignment deadline in another, and study material somewhere else. This fragmentation makes it easy to miss deadlines or overlook opportunities.

CampusCompass was developed as a university Web Development mini-project to explore whether a simple, framework-free web application backed by a hosted backend-as-a-service can reduce that fragmentation. The application offers a single login and a consistent navigation layout across all modules. It deliberately avoids a custom server: Supabase exposes authentication and database APIs directly to the browser, and Vercel serves static files, keeping the deployment model small and inexpensive.

The report describes the problem, objectives, architecture, modules, database usage, security approach, implementation and limitations of the delivered application. It distinguishes features that are fully integrated with Supabase from those that currently operate only in the browser.

---

## 4. Problem Statement

Students at a large university manage several parallel responsibilities: lectures, assignments, quizzes, examinations, projects, extracurricular events and self-directed study. Existing information channels are not organized around the individual student:

- Campus event information is distributed through posters, chat groups and word of mouth, with no single searchable catalogue.
- Academic deadlines are recorded in different places for different courses, so students lack one consolidated view of what is pending or overdue.
- Study time is rarely planned explicitly, making it difficult to judge how much work has been scheduled or completed.
- Useful learning links are scattered across bookmarks and messages and are difficult to rediscover.

Generic note-taking or calendar tools can store this information, but they do not combine campus-specific modules, do not enforce university email identities, and require manual setup. There is a need for a focused application that groups these tasks together and presents them in a single, low-friction interface.

---

## 5. Objectives

The project aimed to:

1. Provide a single authenticated workspace for student academic and campus information.
2. Restrict account creation to valid university enrollment identities.
3. Implement secure sign-up, login, email verification, session handling and password recovery using a managed authentication provider.
4. Allow students to create, update, complete and delete their own academic deadlines and study sessions.
5. Summarize upcoming work and planned study time on a dashboard.
6. Offer a searchable and filterable campus events catalogue with personal bookmarks.
7. Offer a curated learning resource hub with search, categories and personal saved links.
8. Let students maintain their own display name and view their enrollment and university email.
9. Deploy the application publicly with a simple, maintainable static hosting setup.
10. Keep the implementation understandable and editable by a small student team, without a frontend framework or build pipeline.

---

## 6. Proposed Solution

CampusCompass is a multi-page web application with a shared visual layout. After authentication, the student sees a sidebar with five modules:

- **Dashboard** — an overview of upcoming events, pending deadlines, planned study sessions and completed tasks.
- **Events** — a browsable campus event catalogue with search, category filters and bookmarks.
- **Deadlines** — a personal task manager for assignments, quizzes, exams and projects.
- **Study Planner** — a personal schedule of study sessions with duration and completion tracking.
- **Resources** — a curated library of learning links with categories, search, bookmarks and personal additions.

An **Edit Profile** modal is available in the shared top bar on every protected page, and a **Logout** button ends the session.

The proposed architecture separates presentation (static HTML/CSS), client logic (JavaScript modules per page) and backend services (Supabase Auth and PostgreSQL). No custom API layer is introduced: the browser uses the Supabase JavaScript client directly, with Row Level Security intended to constrain access at the database level. This reduces operational complexity and is appropriate for a small coursework project, at the cost of placing data-access logic in the client and requiring careful policy configuration.

---

## 7. Technology Stack

| Component | Technology | Justification |
|---|---|---|
| Markup | HTML5 | Semantic structure, native form validation, no build step. |
| Styling | CSS3 | A single shared stylesheet with custom properties, grid/flex layouts and media queries. |
| Client logic | JavaScript (ES6+) | Native modules per page, async/await for API calls, DOM APIs for rendering. |
| Authentication | Supabase Auth | Managed email/password auth, verification emails, recovery links and session persistence. |
| Database | Supabase PostgreSQL | Relational storage exposed through a REST API. |
| Supabase client | `@supabase/supabase-js@2` via jsDelivr | Official client, loaded from a CDN. |
| Hosting | Vercel | Static hosting with Git-based deployment. |
| Version control | Git and GitHub | Collaboration and source hosting under the Pixel Pioneers organization. |

The application uses no React/Vue/Angular, no Node.js server, no bundler and no npm dependencies. This keeps the project accessible to team members with fundamental web development skills.

---

## 8. System Architecture

CampusCompass follows a three-tier, serverless architecture:

```text
┌─────────────────────────────────────────────────────────────┐
│ Presentation tier (browser)                                 │
│  HTML pages + style.css                                     │
│  Page scripts: script.js, deadlines.js, study.js,           │
│  events.js, resources.js, profile.js, auth.js,              │
│  reset-password.js, auth-guard.js                           │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS (Supabase JS client)
┌──────────────────────────▼──────────────────────────────────┐
│ Backend-as-a-Service tier (Supabase)                        │
│  Auth: users, email verification, sessions, recovery        │
│  PostgreSQL: profiles, deadlines, study_sessions, events    │
│  Row Level Security policies                                │
└─────────────────────────────────────────────────────────────┘

Static assets are served by Vercel; Supabase is accessed directly
from the browser, so no application server sits between them.
```

### 8.1 Page load and session flow

1. The page loads `@supabase/supabase-js` from the CDN.
2. `supabase.js` creates a single client with `persistSession`, `autoRefreshToken` and `detectSessionInUrl`, and exposes it as `window.supabaseClient`.
3. On protected pages, `auth-guard.js` runs immediately, calls `auth.getSession()` and redirects to `auth.html` if no session exists. It also fills the student's name and avatar initial and attaches the logout handler.
4. The page-specific script waits for the document to load (or calls `getSession()` directly), reads the signed-in user, and performs Supabase queries.
5. Results are rendered with DOM APIs rather than injected HTML for user-supplied values, reducing cross-site scripting risk in the deadline and study modules.

### 8.2 Client structure

There is no central router or state store. Each page is a separate document with its own script and in-memory state (`tasks`, `studySessions`, `savedBookmarks`, etc.). Shared behaviour is limited to the Supabase client, the authentication guard and the profile modal. The design is simple to follow but duplicates small utilities such as date parsing and formatting across modules.

### 8.3 Hosting

Vercel serves all files as static assets. There are no serverless functions, rewrites or environment variables in the deployment; the Supabase URL and publishable key are read from the committed `supabase.js`. Navigation uses ordinary relative links between `.html` files.

---

## 9. Major Modules and Features

### 9.1 Authentication Module (`auth.html`, `auth.js`)

The module presents three switchable forms: sign-up, login and forgot password. Sign-up collects a full name, enrollment number, password and confirmation. The enrollment value is normalized to uppercase alphanumerics; a full `@bennett.edu.in` address is also accepted, but other domains are rejected. The derived email is `<enrollment>@bennett.edu.in`, shown to the student before submission.

Client-side validation checks the name, enrollment format, password length (minimum eight characters) and confirmation match. `supabase.auth.signUp()` stores `full_name` and `enrollment_number` as user metadata. If Supabase returns a session immediately, the student is redirected to the dashboard; otherwise the interface instructs them to verify the university email. Login uses `signInWithPassword()` and translates an unconfirmed-email error into a verification reminder. Forgot password calls `resetPasswordForEmail()` with a redirect to the recovery page and returns a deliberately generic success message so that account existence is not disclosed.

### 9.2 Session Guard and Profile Module (`auth-guard.js`, `profile.js`)

The guard protects the dashboard, events, deadlines, study and resources pages. It prevents duplicate execution with a global flag, redirects unauthenticated visitors, injects the user's name and initial, and exposes a shared logout function. The profile modal loads `full_name`, `enrollment_number` and `email` from the `profiles` table, permits editing only the full name, and updates both Auth metadata and the profile row. If the database update fails, the metadata change is reverted so the two sources remain consistent.

### 9.3 Dashboard (`index.html`, `script.js`)

The dashboard greets the student, shows today's date and issues three parallel Supabase queries: upcoming events (`event_date` greater than or equal to today, ascending), the student's deadlines (ascending by `due_date`) and the student's study sessions (ascending by `session_date`). It computes counts for upcoming events, pending deadlines, pending study sessions and completed deadlines, renders the next three events and the first three pending deadlines, and labels each deadline as overdue, due today or "N days left". Loading failures replace the affected lists with an inline error message rather than breaking the page.

### 9.4 Deadline Tracker (`deadlines.html`, `deadlines.js`)

The tracker supports the full lifecycle of an academic task. Students provide a title, a category (Assignment, Quiz, Exam, Project or Other), a due date and an optional description. The due date cannot be earlier than today. Tasks can be edited in place, marked completed or pending, and deleted after confirmation. Summary cards show total, pending, completed and overdue counts. Tasks can be filtered by status and sorted by nearest deadline, farthest deadline or title. Every insert, update and delete is scoped to the signed-in user's `user_id`.

### 9.5 Study Planner (`study.html`, `study.js`)

The planner records study sessions with a topic, subject (Digital Design, Calculus, Physics, Python Programming, Web Development or Other), date, start time, duration (25 to 180 minutes, selectable) and optional notes. Sessions can be created, edited, marked completed or upcoming, and deleted. Statistics include total sessions, planned hours, completed hours and completion-rate percentage, calculated from the loaded rows. Sessions can be filtered by upcoming/completed status and sorted by date ascending, date descending or subject. As with deadlines, all operations are restricted to the current user's rows.

### 9.6 Events Explorer (`events.html`, `events.js`)

The events page displays nine sample campus events defined in JavaScript, covering technical, cultural, sports and workshop categories. Students can search across title, category and location, filter by category, bookmark events, and toggle a saved-only view. Bookmarks are stored in `localStorage` under the key `campusBookmarks`. Each card links to an enquiry email draft. The page does not query Supabase, and students cannot create or edit events.

### 9.7 Resource Hub (`resources.html`, `resources.js`)

The hub contains nine curated external resources across Programming, Mathematics, Physics, Web Development and Tools. It supports search, category filters, a bookmarks-only view, and adding personal resources with a title, category, type, URL and description. Only HTTP and HTTPS URLs are accepted. Personal resources can be edited or deleted, and both personal resources and bookmarks persist in `localStorage` (`campusCustomResources`, `campusResourceBookmarks`). The module does not use Supabase.

### 9.8 Password Recovery (`reset-password.html`, `reset-password.js`)

Supabase processes the recovery link and creates a temporary session. The page enables the form only when `getSession()` returns a session or the `PASSWORD_RECOVERY` event fires; otherwise it shows an invalid-link message. The new password must be at least eight characters and match its confirmation. After a successful update, the recovery session is signed out and the student is redirected to the login page.

### 9.9 Shared Interface (`style.css`)

All pages share a dark navy design with cyan accents, card-based content panels, a fixed sidebar on desktop and responsive stacking at 1100 px, 800 px and 600 px. Forms, statistics cards, empty states and modals are styled centrally.

---

## 10. Database Design

The application uses four PostgreSQL tables in Supabase. Because the repository contains no migration files, the schema below reflects the columns referenced by the frontend; types and constraints must be maintained in the Supabase project.

### 10.1 `profiles`

| Column | Purpose |
|---|---|
| `id` | Primary key and reference to the Supabase Auth user. |
| `full_name` | Student's display name, editable from the profile modal. |
| `enrollment_number` | University enrollment identifier, displayed read-only. |
| `email` | Derived university email address, displayed read-only. |

The application reads one row by `id` and updates `full_name`. It does not create profile rows, so a new deployment needs a trigger or manual insert to provision them.

### 10.2 `deadlines`

| Column | Purpose |
|---|---|
| `id` | Task identifier. |
| `user_id` | Owner; references the authenticated student. |
| `title` | Task name. |
| `subject` | Category: Assignment, Quiz, Exam, Project or Other. |
| `due_date` | Due date (`YYYY-MM-DD`). |
| `description` | Optional details. |
| `completed` | Boolean completion flag. |

### 10.3 `study_sessions`

| Column | Purpose |
|---|---|
| `id` | Session identifier. |
| `user_id` | Owner; references the authenticated student. |
| `title` | Topic or session name. |
| `subject` | Subject area. |
| `session_date` | Planned date. |
| `session_time` | Start time. |
| `duration` | Length in minutes. |
| `notes` | Optional study notes. |
| `completed` | Boolean completion flag. |

### 10.4 `events`

| Column | Purpose |
|---|---|
| `id` | Event identifier. |
| `title` | Event name. |
| `category` | Event category. |
| `event_date` | Date used to select upcoming events. |
| `location` | Venue displayed on the dashboard. |

### 10.5 Relationships

`profiles.id`, `deadlines.user_id` and `study_sessions.user_id` logically reference `auth.users.id`. The repository does not define foreign-key constraints, cascading behaviour or indexes; these are expected to be configured in Supabase. `events` is independent of student records and is read-only in the application.

There is no table for event bookmarks, custom resources or resource bookmarks; those are stored only in browser `localStorage`.

---

## 11. Authentication and Security

### 11.1 Identity model

CampusCompass does not maintain its own password store. Supabase Auth handles credential storage, hashing and token issuance. Accounts are keyed by a university email derived from the enrollment number, which provides a basic institutional identity check at the application layer. The rule is enforced in client code, so a determined user could call the Supabase API directly with another email address; stronger enforcement would require a database trigger or server-side validation that restricts the email domain.

### 11.2 Session management

The Supabase client persists sessions in browser storage, refreshes tokens automatically and detects session parameters in URLs for recovery links. Protected pages verify the session before loading data. Logout clears the session and redirects to the login page. The guard is client-side only; it improves usability but is not a substitute for database authorization.

### 11.3 Row Level Security

Personal tables are queried with explicit user filters, and Supabase Row Level Security is the intended enforcement layer. For a secure deployment, RLS must be enabled on `profiles`, `deadlines` and `study_sessions`, with policies comparing `auth.uid()` to `id` or `user_id` for select, insert, update and delete. The shared `events` table needs a read policy for authenticated users. The exact policies used by the live project are configured in the Supabase dashboard and are not present in this repository, so they could not be audited as part of this report.

### 11.4 Client-side safeguards

- Only the Supabase project URL and publishable key are used in the browser; no service-role or secret key is present.
- Deadline and study-session content is rendered with `textContent` and `createElement`, avoiding HTML injection from user data.
- Resource URLs are parsed with the `URL` constructor and restricted to HTTP/HTTPS before being saved.
- Password length and confirmation are validated before submission.
- The password-reset request returns a generic response to avoid revealing whether an account exists.

### 11.5 Known security limitations

- The Supabase URL and publishable key are committed. This is normal for a public client but ties the repository to one project; a production system should use environment-specific configuration.
- Domain restriction and profile provisioning are client-side concerns rather than database-enforced rules.
- Content Security Policy, rate limiting and audit logging are not configured in the repository.
- `localStorage` data is accessible to any script running on the origin and is not protected by RLS.

---

## 12. Implementation Details

### 12.1 Rendering approach

Pages render dynamic content by creating DOM elements (`createElement`, `textContent`, `append`) instead of building HTML strings. The events module uses template strings for its static sample cards, where the data is trusted. Empty states are shown explicitly when a query returns no rows or a filter matches nothing.

### 12.2 Date handling

Dates are stored as `YYYY-MM-DD`. The application parses them into local `Date` objects component by component (`new Date(year, month - 1, day)`) to avoid timezone shifts that occur with `new Date("YYYY-MM-DD")`. "Today" is normalized to midnight for day-difference calculations. The dashboard queries upcoming events using an `en-CA` formatted local date, which produces `YYYY-MM-DD`.

### 12.3 Validation and feedback

Forms use native `required`, `minlength`, `maxlength` and `type` attributes together with JavaScript checks. Submit buttons are disabled and relabelled during network calls to prevent duplicate submissions. Errors are surfaced through inline messages on authentication and profile forms, and through `alert()` in the deadline and study modules. Empty and failure states are handled without leaving blank panels.

### 12.4 Date and statistics logic

Deadline status is derived at render time: completed rows are "completed"; otherwise a negative day difference makes the row "overdue". Study statistics sum the `duration` values of all loaded sessions and of completed sessions, then compute a rounded completion percentage. All calculations happen in the browser over the current user's rows.

### 12.5 Persistence choices

The dashboard, deadlines, study planner and profile use Supabase. Events and resources use JavaScript constants plus `localStorage`. This mixed approach reflects the project's incremental development: the authenticated, multi-user modules were integrated first, while catalogue-style modules remained local.

### 12.6 Code organization

Scripts are not bundled or imported as ES modules; each page includes the Supabase CDN script, `supabase.js`, the guard, the profile modal and its own page script in order. Shared helpers such as date formatting are duplicated in `script.js`, `deadlines.js` and `study.js`. This is acceptable for the project size but is a clear refactoring opportunity.

---

## 13. Deployment

The application is deployed on Vercel at:

**https://campus-compass-alpha-teal.vercel.app/**

Deployment is straightforward because the project is entirely static:

1. The GitHub repository is connected to a Vercel project.
2. No framework preset, build command or output directory is required; Vercel serves the repository files directly.
3. Every production deployment publishes the HTML, CSS, JavaScript and image assets. The repository has no `vercel.json`, so default static routing applies.
4. Supabase's Site URL and redirect allow list must include the production origin for verification and password-recovery emails to return to the correct page.

Supabase remains a separate hosted service; Vercel does not proxy or host the database. The browser therefore requires network access to both the Vercel origin and the Supabase project. Because configuration is committed, deploying a fork requires updating `supabase.js` and the Supabase redirect settings.

The GitHub repository is:

**https://github.com/PixelPioneersBU/CampusCompass**

---

## 14. Current Limitations

1. **Two data sources for events.** The dashboard reads the `events` table, while `events.html` renders a hard-coded array. The two can display different events, and there is no administrative interface for maintaining the table.
2. **No event creation.** Students can browse, search and bookmark events but cannot submit or manage them.
3. **Browser-only resources and bookmarks.** Event bookmarks, custom resources and resource bookmarks are stored in `localStorage`. They do not follow the student across browsers or devices and are lost if site data is cleared.
4. **Placeholder enquiry address.** The event enquiry link uses `campuscompass@example.com`, which is not a monitored inbox.
5. **Client-side domain restriction.** The Bennett email rule is enforced in `auth.js`; it is not backed by a database constraint or server-side validation.
6. **Profile provisioning is external.** The application never inserts into `profiles`. Without a trigger or manual row creation, the profile modal cannot load data for a new account.
7. **RLS is not version-controlled.** Policy definitions are not in the repository, so they cannot be reviewed, reproduced or migrated with the code.
8. **Duplicated logic.** Date helpers and rendering patterns are repeated across page scripts.
9. **No automated tests.** Verification is manual; there is no unit, integration or end-to-end test suite.
10. **No offline support or notifications.** There is no service worker, push notification or reminder mechanism.
11. **Accessibility is partial.** Forms have labels and some controls have ARIA attributes, but focus management in modals and broader screen-reader testing are not implemented.
12. **Error handling uses alerts.** Several modules report failures with `alert()`, which is functional but not consistent with the inline message pattern used elsewhere.

---

## 15. Future Scope

- Move the events catalogue to Supabase and add an admin or moderator role for creating and editing events.
- Add student event submissions with an approval workflow.
- Store bookmarks and custom resources in Supabase, keyed to the student, so they sync across devices.
- Enforce the university email domain with a Supabase Auth hook or database trigger.
- Provision `profiles` rows automatically with an `auth.users` insert trigger.
- Add reminders and notifications for approaching deadlines and study sessions.
- Commit SQL migrations and RLS policies to the repository so environments are reproducible.
- Consolidate shared utilities into reusable JavaScript modules and adopt a consistent notification component.
- Add automated tests for authentication flows and CRUD operations.
- Improve accessibility with keyboard-trapped modals, visible focus styles and screen-reader testing.
- Introduce a configurable Supabase environment setup for forks and staging deployments.

---

## 16. Conclusion

CampusCompass delivers a working, publicly deployed student companion that unifies authentication, a summary dashboard, deadline tracking and study planning in a single interface. The project met its core objective of building an authenticated multi-user application without a custom backend: Supabase provides identity and relational storage, while Vercel serves a static frontend built with fundamental web technologies. The deadline tracker, study planner and profile module demonstrate complete create, read, update and delete flows scoped to the signed-in student, and the authentication module covers verification, recovery and session handling.

The project also exposes the boundary between a prototype and a production system. The events page and resource hub are functional but local to the browser, the university email rule is enforced only on the client, and Row Level Security policies are maintained outside version control. These limitations are documented rather than presented as complete. Addressing them — particularly database-backed catalogues, account-level bookmarks, enforced identity rules and versioned policies — would be the natural next step. For an academic mini-project, the application meets its stated scope and provides a clear, extensible foundation for that work.

---

## 17. Team Information

**Team name:** Pixel Pioneers

**GitHub organization:** [@PixelPioneersBU](https://github.com/PixelPioneersBU)

**Repository:** [PixelPioneersBU/CampusCompass](https://github.com/PixelPioneersBU/CampusCompass)

**Live application:** https://campus-compass-alpha-teal.vercel.app/

**Project type:** University Web Development mini-project, Bennett University

**Team motto:** *Think. Code. Create. Repeat.*

Individual member names and role assignments are not recorded in the repository and should be added to this section before submission.
