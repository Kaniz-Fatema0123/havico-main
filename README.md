# Havico

**Build better habits. Manage your money. Live smarter.**

Havico is a personal life-management workspace that brings tasks, focus sessions, habits, calendars, study, goals, finance, recovery, and reflection into one calm, connected experience.

Instead of asking you to use a separate tool for every part of life, Havico helps turn intentions into daily actions. Plan meaningful work, protect time for focus, follow routines, track learning, manage personal finances, and review progress from a single dashboard.

## A connected personal workspace

Havico is designed around the way an ordinary day actually works: prepare, work, learn, recover, and reflect.

### Focus & Work
- **Tasks** for organizing work and breaking it into manageable subtasks.
- **Focus Timer** for sustained sessions with pause, resume, and recovery support.
- **Smart Planner** for building a practical plan around available time and priorities.
- **Projects** for grouping milestones and keeping larger efforts moving.

### Time & Learning
- **Calendar** for events, schedules, routines, and deadlines in one view.
- **Study** for subjects, topics, study sessions, and learning progress.
- **Exams** for exam dates, preparation plans, and syllabus-linked tasks.
- **Notes** for a rich-text personal knowledge and writing space.

### Life & Balance
- **Habits** for flexible routines, check-ins, streaks, and consistency tracking.
- **Goals** for defining outcomes, milestones, and measurable progress.
- **Finance** for transactions, budgets, categories, and savings goals.
- **Recovery** for private, personal check-ins and milestone tracking.

### Reflect & Improve
- **Analytics** for understanding productivity and progress over time.
- **Achievements** for recognition and motivating milestones.
- **Daily Review** for closing the day with an honest, focused reflection.

The dashboard adapts to the user. Widgets can be selected and reordered, so the first screen reflects the parts of life that matter most right now.

## Built for consistency

Havico does more than collect information. It connects different kinds of progress:

- A study session can contribute to subject and focus progress.
- A completed task can become part of the daily and productivity picture.
- Habit schedules and streaks are calculated from real check-in history.
- Projects and goals can be broken into smaller, visible milestones.
- Calendar planning brings routines, events, tasks, and exam deadlines together.
- Notifications and reminders keep important moments within reach.

Personal information remains private to the signed-in account, with every authenticated request tied to the current user.

## Technology

Havico uses a modern full-stack JavaScript architecture:

- **Frontend:** React 18, Vite, React Router, Context API, and Lucide icons
- **Backend:** Node.js and Express REST API
- **Database:** MySQL or a compatible hosted alternative
- **Authentication:** Firebase Authentication with email/password and Google sign-in
- **Validation & Security:** Zod, Helmet, CORS controls, rate limiting, and parameterized database queries
- **Notifications:** In-app reminders and optional Firebase Cloud Messaging browser push

For implementation details, request flow, database decisions, and module structure, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Run locally

**Requirements:** Node.js 20 or newer, MySQL 8 or compatible, and a Firebase project.

### 1. Create the database

```sql
CREATE DATABASE havico CHARACTER SET utf8mb4;
CREATE USER 'havico'@'localhost' IDENTIFIED BY 'your-password';
GRANT ALL ON havico.* TO 'havico'@'localhost';
```

### 2. Configure the backend

Create a root `.env` file with:

```dotenv
NODE_ENV=development
PORT=4000
CORS_ORIGINS=http://localhost:5173

DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=havico
DB_PASSWORD=your-password
DB_NAME=havico

FIREBASE_PROJECT_ID=your-firebase-project-id
FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json
```

Place the Firebase Admin service-account JSON in `backend/firebase-service-account.json`. The path `./firebase-service-account.json` matches the documented `cd backend` workflow. Alternatively, provide `FIREBASE_SERVICE_ACCOUNT_JSON`. Keep credentials out of version control.

Then install and migrate:

```bash
cd backend
npm install
npm run migrate
npm run dev
```

The API runs at `http://localhost:4000` by default.

### 3. Configure the frontend

Create `frontend/.env`:

```dotenv
VITE_API_URL=/api
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_APP_ID=your-app-id

# Optional browser push settings
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_VAPID_KEY=your-vapid-key
```

Enable Email/Password and Google providers in Firebase Authentication, then add `localhost` to the authorized domains.

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Project status

Havico is an actively developed personal productivity application. The core task, focus, habit, project, study, finance, goal, recovery, calendar, notification, analytics, and reflection surfaces are implemented across the frontend and backend.

Before deployment, review [KNOWN_ISSUES.md](KNOWN_ISSUES.md), apply migrations to the target database, and verify Firebase credentials and live database behavior in the deployment environment.

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - system design and technical decisions
- [DEVELOPMENT_PROGRESS.md](DEVELOPMENT_PROGRESS.md) - implementation progress
- [KNOWN_ISSUES.md](KNOWN_ISSUES.md) - current limitations and remaining verification
