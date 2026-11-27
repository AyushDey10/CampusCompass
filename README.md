# CampusCompass 🎓

**Your university life, organized in one place.**

CampusCompass is a student companion web application that brings campus events, academic deadlines, study planning and learning resources together in a single dashboard. It is built as a static, multi-page frontend with Supabase providing student authentication and PostgreSQL-backed storage.

<p align="center">
  <a href="https://campus-compass-alpha-teal.vercel.app/"><strong>🌐 Live Website</strong></a> ·
  <a href="https://github.com/PixelPioneersBU/CampusCompass"><strong>💻 GitHub Repository</strong></a>
</p>

---

## 📖 Overview

University students juggle classes, assignments, exams, club events and self-study across scattered notes, chats and reminders. CampusCompass addresses this by giving each student one authenticated workspace with:

- a dashboard summarizing what is coming up,
- a deadline tracker with status and filters,
- a study planner with planned/completed hours,
- a browsable campus events catalogue, and
- a curated learning resource hub.

The application is implemented with plain HTML5, CSS3 and JavaScript. There is no build step, framework or custom server: pages are served as static files, and the browser talks directly to Supabase Auth and the Supabase REST API.

> **Project status:** The deadline tracker, study planner and profile management are fully wired to Supabase. The events and resource modules are implemented but work with in-file sample data and browser `localStorage` rather than the database. See [Implementation Status](#-implementation-status) for the exact breakdown.

---

## ✨ Key Features

### Implemented

| Feature | What it does |
|---|---|
| **Student sign-up and login** | Accounts are created with a full name, enrollment number and password. The enrollment number is converted into a Bennett University email address (`<enrollment>@bennett.edu.in`). |
| **Email verification** | Supabase sends a verification email after sign-up; unverified accounts are told to verify before signing in. |
| **Password recovery** | A reset link is emailed to the university address and handled by `reset-password.html`, which validates the recovery session and updates the password. |
| **Protected pages** | `auth-guard.js` checks the Supabase session on every application page and redirects signed-out visitors to `auth.html`. Logout is available from the shared sidebar top bar. |
| **Student dashboard** | Shows the current date, live counts for upcoming events, pending tasks, pending study sessions and completed tasks, plus the next three events and three pending deadlines. |
| **Profile management** | A modal on every protected page reads the `profiles` table and updates the student's full name in both Supabase Auth metadata and the `profiles` table. Enrollment number and university email are read-only. |
| **Deadline tracker** | Full create, edit, complete/reopen and delete flow stored in the `deadlines` table, scoped to the signed-in student. Includes total/pending/completed/overdue statistics, status filters, three sort orders and a due-date minimum of today. |
| **Study planner** | Full create, edit, complete/reopen and delete flow stored in the `study_sessions` table. Tracks subject, date, start time, duration in minutes and notes, with planned hours, completed hours and completion-rate statistics, filters and sorting. |
| **Events explorer** | Search by title, category or location; filter by Technical, Cultural, Sports or Workshop; bookmark events and view only bookmarks. Bookmarks persist in the browser. |
| **Resource hub** | Nine curated learning resources, search, category filters, bookmarking, and a form to add, edit and delete personal resources with HTTP/HTTPS URL validation. Data persists in the browser. |
| **Responsive interface** | A shared dark theme with a collapsible layout at 1100 px, 800 px and 600 px breakpoints across all pages. |

### Partial or local-only

| Feature | Current behaviour |
|---|---|
| **Events catalogue** | `events.html` renders nine events hard-coded in `events.js`; events are not read from or written to Supabase, and students cannot create events. The dashboard separately reads the `events` table, so the two views can show different data. |
| **Event bookmarks** | Stored in `localStorage` under `campusBookmarks`; they are per-browser and are not tied to the student account. |
| **Resource hub** | Curated resources, custom resources and bookmarks live in `localStorage` (`campusCustomResources`, `campusResourceBookmarks`), so they do not sync across devices. |
| **Event enquiries** | The "Enquire" link opens a `mailto:` draft addressed to `campuscompass@example.com`, a placeholder address rather than a real inbox. |
| **Row Level Security** | The frontend scopes personal queries by `user_id`. The SQL policies themselves are configured in the Supabase dashboard and are **not** committed to this repository, so their exact definitions cannot be verified from the code. |

### Planned (not implemented)

- Supabase-backed events with student event submission and moderation.
- Account-level resource and bookmark storage shared across devices.
- Notifications or reminders for deadlines and study sessions.
- Administrative tools for managing events and campus resources.

---

## 🛠️ Technology Stack

| Layer | Technology | Role in the project |
|---|---|---|
| Structure | HTML5 | Seven static pages with semantic sections, forms and a shared sidebar layout. |
| Styling | CSS3 | Central `style.css` design system: dark navy theme, cards, grids, modals and responsive breakpoints. |
| Behaviour | JavaScript (ES6+) | DOM rendering, form validation, filtering/sorting, CRUD calls, session handling. |
| Authentication | Supabase Auth | Email/password accounts, email verification, password recovery, session persistence. |
| Database | Supabase PostgreSQL | `profiles`, `deadlines`, `study_sessions` and `events` tables accessed through the Supabase JavaScript client. |
| Supabase SDK | `@supabase/supabase-js@2` | Loaded from jsDelivr CDN on every page and initialized once in `supabase.js`. |
| Hosting | Vercel | Serves the static site; no build step is required. |
| Version control | Git and GitHub | Source hosted by the Pixel Pioneers organization. |

No frontend framework, bundler, package manager dependency or backend server is used.

---

## 🏗️ Architecture

CampusCompass is a client-side, multi-page application (MPA):

```text
Browser
│
├── HTML pages (index, events, deadlines, study, resources, auth, reset-password)
│      │
│      ├── style.css ................ shared visual design
│      ├── page script .............. rendering, validation, UI state
│      ├── profile.js ............... shared edit-profile modal
│      └── auth-guard.js ............ session check + logout (protected pages)
│
├── supabase.js
│      └── creates one Supabase client with session persistence,
│          automatic token refresh and URL session detection
│
└── Supabase (hosted)
       ├── Auth ............... sign-up, login, email verification, recovery
       └── PostgreSQL REST .... profiles, deadlines, study_sessions, events
```

**Request flow for personal data** — the page waits for `supabase.auth.getSession()`, keeps the returned user in memory, and then queries or mutates rows with `.eq("user_id", user.id)` (or `.eq("id", user.id)` for the profile). Database authorization is expected to be enforced by Supabase Row Level Security, independently of these client-side filters.

**Data flow per module**

| Module | Data source | Write path |
|---|---|---|
| Dashboard | Supabase `events`, `deadlines`, `study_sessions` | Read-only |
| Deadlines | Supabase `deadlines` | Insert, update, delete |
| Study Planner | Supabase `study_sessions` | Insert, update, delete |
| Profile | Supabase `profiles` + Auth metadata | Update |
| Events | `events.js` array + `localStorage` bookmarks | localStorage only |
| Resources | `resources.js` array + `localStorage` | localStorage only |

---

## 📁 Project Structure

```text
CampusCompass/
│
├── index.html               # Dashboard (protected)
├── auth.html                # Sign-up, login and forgot-password forms (public)
├── reset-password.html      # Password recovery form (public, requires recovery session)
├── events.html              # Campus events explorer (protected)
├── deadlines.html           # Deadline tracker (protected)
├── study.html               # Study planner (protected)
├── resources.html           # Learning resource hub (protected)
│
├── style.css                # Global styling and responsive rules
│
├── supabase.js              # Supabase client initialization
├── auth.js                  # Sign-up, login, password-reset request logic
├── auth-guard.js            # Session guard, shared user display and logout
├── profile.js               # Edit-profile modal used on every protected page
├── script.js                # Dashboard data loading and statistics
├── deadlines.js             # Deadline tracker CRUD and statistics
├── study.js                 # Study planner CRUD and statistics
├── events.js                # Static event catalogue, search, filters, bookmarks
├── resources.js             # Resource catalogue, custom resources, bookmarks
├── reset-password.js        # Recovery-session validation and password update
│
├── logo.jpg                 # Site icon / logo
├── .gitignore
└── README.md
```

---

## 🔐 Authentication and Student Accounts

1. **Enrollment-based identity.** A student enters an enrollment number (for example `S26CSEU2828`) or a full `@bennett.edu.in` address. `auth.js` normalizes it to uppercase alphanumerics and derives the login email `<enrollment>@bennett.edu.in`. Invalid input, non-Bennett domains, passwords shorter than eight characters and mismatched confirmations are rejected in the browser.
2. **Sign-up.** `supabase.auth.signUp()` stores `full_name` and `enrollment_number` in the user's metadata and sets the email redirect to `index.html`.
3. **Email verification.** If Supabase returns no session for the new account, the student is told to verify the university inbox before signing in. Supabase's "email not confirmed" error is translated into the same guidance at login.
4. **Login and session.** `signInWithPassword()` creates a session. The client is configured with `persistSession`, `autoRefreshToken` and `detectSessionInUrl`, so the session survives reloads and recovery links are processed automatically.
5. **Route protection.** Every protected page loads `auth-guard.js` before its page script. It calls `getSession()`, redirects to `auth.html` when there is no session, and injects the student's name and avatar initial into the top bar. The guard is idempotent via `window.campusCompassGuardRunning`.
6. **Logout.** `window.campusCompassLogout()` calls `supabase.auth.signOut()` and returns the student to `auth.html`.
7. **Password recovery.** `resetPasswordForEmail()` sends a link with `redirectTo` set to `reset-password.html`. That page accepts input only when `getSession()` returns a recovery session or Supabase emits `PASSWORD_RECOVERY`; otherwise it displays an invalid-link message. On success it updates the password, signs out and redirects to login.
8. **Profile.** The modal in `profile.js` reads `full_name`, `enrollment_number` and `email` from `profiles`. Saving updates Auth metadata first, then the `profiles` row; if the database update fails, the metadata change is rolled back to the previous name.

---

## 🗄️ Supabase Integration and Row Level Security

### Database objects used by the frontend

The repository does not contain SQL migrations, so the following columns are those **observed in frontend queries**, not a published schema:

| Table | Columns referenced in code | Used by |
|---|---|---|
| `profiles` | `id`, `full_name`, `enrollment_number`, `email` | `profile.js` (select by `id`, update `full_name`) |
| `deadlines` | `id`, `user_id`, `title`, `subject`, `due_date`, `description`, `completed` | `script.js`, `deadlines.js` |
| `study_sessions` | `id`, `user_id`, `title`, `subject`, `session_date`, `session_time`, `duration`, `notes`, `completed` | `script.js`, `study.js` |
| `events` | `id`, `title`, `category`, `event_date`, `location` | `script.js` (dashboard read only) |

Column types, defaults, constraints, indexes and foreign keys live in the Supabase project and must be created there.

### Row Level Security

Personal tables are queried per student:

```js
supabase.from("deadlines").select("*").eq("user_id", user.id)
supabase.from("study_sessions").update({ completed }).eq("id", id).eq("user_id", user.id)
supabase.from("profiles").select("*").eq("id", user.id).single()
```

These filters are defence in depth, **not** the security boundary. A new Supabase project must enable Row Level Security on `profiles`, `deadlines` and `study_sessions` and add policies that restrict `select`, `insert`, `update` and `delete` to rows whose `user_id`/`id` equals `auth.uid()`. The exact policy SQL for the live project is managed in the Supabase dashboard and is not part of this repository, so it could not be verified here.

The `events` table is read by the dashboard. If it is intended to be shared campus-wide, it needs a read policy for authenticated students; this too is configured in Supabase.

### Client configuration

`supabase.js` initializes one shared client and exposes it as `window.supabaseClient`:

```js
const SUPABASE_URL = "https://<project-ref>.supabase.co";
const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_...";

const supabaseClient = window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_PUBLISHABLE_KEY,
    {
        auth: {
            autoRefreshToken: true,
            persistSession: true,
            detectSessionInUrl: true
        }
    }
);
```

Only the public project URL and publishable/anon key may appear in browser code. Never place the service-role key, secret keys or the database password in this repository.

---

## 🚀 Setup and Installation

### Prerequisites

- A modern browser.
- [Visual Studio Code](https://code.visualstudio.com/) with the **Live Server** extension.
- A [Supabase](https://supabase.com/) account and project.
- Git (to clone the repository).

### 1. Clone the repository

```bash
git clone https://github.com/PixelPioneersBU/CampusCompass.git
cd CampusCompass
```

### 2. Create the Supabase tables

In the Supabase SQL editor, create the tables the frontend expects. A minimal starting point consistent with the queries is:

```sql
-- Student profiles, one row per auth user
create table public.profiles (
  id uuid primary key references auth.users (id) on delete cascade,
  full_name text,
  enrollment_number text,
  email text
);

-- Academic deadlines
create table public.deadlines (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users (id) on delete cascade,
  title text not null,
  subject text,
  due_date date not null,
  description text,
  completed boolean not null default false
);

-- Study sessions
create table public.study_sessions (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users (id) on delete cascade,
  title text not null,
  subject text,
  session_date date not null,
  session_time time not null,
  duration integer not null,
  notes text,
  completed boolean not null default false
);

-- Campus events shown on the dashboard
create table public.events (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  category text,
  event_date date not null,
  location text
);
```

> The live database may use different types or defaults; this script describes the minimum structure the current JavaScript expects. It is setup guidance, not an export of the production schema.

### 3. Enable Row Level Security

```sql
alter table public.profiles enable row level security;
alter table public.deadlines enable row level security;
alter table public.study_sessions enable row level security;
alter table public.events enable row level security;

create policy "Students read own profile"
  on public.profiles for select
  using (auth.uid() = id);

create policy "Students update own profile"
  on public.profiles for update
  using (auth.uid() = id)
  with check (auth.uid() = id);

create policy "Students manage own deadlines"
  on public.deadlines for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);

create policy "Students manage own study sessions"
  on public.study_sessions for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);

create policy "Authenticated students read events"
  on public.events for select
  to authenticated
  using (true);
```

If profiles are created by a database trigger on `auth.users`, add that trigger separately. The application does not insert profile rows itself; it only reads and updates them.

### 4. Configure authentication redirects

In **Supabase → Authentication → URL Configuration**:

- Set the **Site URL** to your deployed origin (for example `https://campus-compass-alpha-teal.vercel.app`).
- Add redirect URLs for local development and production, including:
  - `http://127.0.0.1:5500/index.html`
  - `http://127.0.0.1:5500/reset-password.html`
  - `https://campus-compass-alpha-teal.vercel.app/index.html`
  - `https://campus-compass-alpha-teal.vercel.app/reset-password.html`

Live Server normally uses port `5500`; adjust the origin if yours differs.

### 5. Point the app at your Supabase project

Update `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in `supabase.js` with your own project's public values.

### 6. Run the app

Start Live Server (see below) and sign up with an enrollment number. In Supabase, email confirmation is enabled by default; either confirm through the emailed link or disable confirmation for local testing in **Authentication → Providers → Email**.

---

## 💻 Local Development with VS Code Live Server

1. Open the project folder in VS Code.
2. Install the **Live Server** extension (Ritwick Dey) from the Extensions view.
3. Right-click `auth.html` or `index.html` and choose **Open with Live Server**, or click **Go Live** in the status bar.
4. The site opens at `http://127.0.0.1:5500/` (or `http://localhost:5500/`).
5. Because the project is static, there is nothing to build or install. Edit HTML, CSS or JavaScript and reload the page; Live Server also auto-reloads on save.
6. Sign in through `auth.html`. Directly opening a protected page without a session redirects to the login page, which is expected.

**Notes**

- Serve over HTTP rather than opening files with `file://`; Supabase redirects and browser storage behave correctly only with an origin.
- Add whichever local origin Live Server uses to the Supabase redirect allow list.
- If Supabase is unreachable or the tables are missing, page scripts log the error to the console and show an inline or alert failure message.

---

## 🌐 Deployment

CampusCompass is deployed on **Vercel** as a static site.

- **Live URL:** https://campus-compass-alpha-teal.vercel.app/
- **Repository:** https://github.com/PixelPioneersBU/CampusCompass

Deployment steps:

1. Import the GitHub repository into Vercel.
2. Use the default static configuration — no framework preset, build command, output directory or environment variables are required, because all configuration is in the committed client files.
3. Deploy. Vercel serves the HTML, CSS, JavaScript and image assets directly.
4. Add the production domain to Supabase's Site URL and redirect allow list so verification and recovery emails return to the deployed site.
5. Vercel project settings (configured in the dashboard, not in this repository) determine which branch triggers production deployments; the existing workflow deploys from `main`.

The repository contains no `vercel.json`, so routing follows Vercel's static-file defaults.

---

## 📋 Implementation Status

| Area | Status | Evidence |
|---|---|---|
| Sign-up, login, logout, email verification | ✅ Implemented | `auth.js`, `auth-guard.js` |
| Password recovery | ✅ Implemented | `auth.js`, `reset-password.js` |
| Protected routes | ✅ Implemented | `auth-guard.js` loaded on all five app pages |
| Profile editing | ✅ Implemented | `profile.js`, `profiles` table |
| Deadline CRUD and statistics | ✅ Implemented | `deadlines.js`, `deadlines` table |
| Study planner CRUD and statistics | ✅ Implemented | `study.js`, `study_sessions` table |
| Dashboard aggregation | ✅ Implemented | `script.js` reads three tables |
| Events search/filter/bookmarks | ⚠️ Local data only | `events.js` static array + `localStorage` |
| Resource hub | ⚠️ Local data only | `resources.js` static array + `localStorage` |
| Events page reading Supabase | ❌ Not implemented | Dashboard uses `events`; events page does not |
| Cross-device bookmarks/resources | ❌ Not implemented | No Supabase table or query for them |
| Notifications/reminders | ❌ Not implemented | No notification code |

---

## 👥 Team

**Pixel Pioneers**

- GitHub Organization: [@PixelPioneersBU](https://github.com/PixelPioneersBU)
- Repository: [PixelPioneersBU/CampusCompass](https://github.com/PixelPioneersBU/CampusCompass)

*Think. Code. Create. Repeat.*

CampusCompass was developed as a university Web Development mini-project at Bennett University.

---

## 📄 Academic Use

This project was created for academic coursework. It is not affiliated with or endorsed by Bennett University. Third-party learning resources listed in the Resource Hub belong to their respective owners.
