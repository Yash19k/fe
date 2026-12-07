# TaskFlow

TaskFlow is a full-stack project and task management platform for teams. It covers organizations, projects, sprints and work items, plus real-time chat, a collaborative whiteboard, notifications, SLA tracking and an audit log. The frontend uses React + TypeScript and the backend uses Node.js/Express + TypeORM on PostgreSQL.

## Features

- **Organizations & RBAC**: onboarding, email invitations, organization roles (Admin / Manager / Teammate) and project roles (Admin / Lead / Member)
- **Projects**: public/private visibility, custom labels and workflows, project settings
- **Work items**: assignees, comments, attachments (Cloudinary), dependencies, subtasks, recurrence, time entries
- **Sprints** and project dashboards
- **Real-time chat**: conversations and messages over Socket.IO
- **Whiteboard**: Excalidraw-based boards with revision history
- **Notifications** and **SLA** policies per organization
- **Audit log** with undo support
- **Auth**: JWT access tokens + HTTP-only cookies, sessions, password reset

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, dnd-kit, Excalidraw, Socket.IO client, DOMPurify |
| Backend | Node.js, Express 5, TypeORM, Joi, Socket.IO, Multer, Nodemailer, Croner |
| Database | PostgreSQL |
| Storage | Cloudinary (attachments) |
| Tooling | pnpm, oxlint, Node test runner |

## Project structure

```
backend/     Express API: controllers, routes, services, entities, migrations, tests
frontend/    React SPA: src/features (auth, chat, home, my-tasks, onboarding, project, projects, settings)
docs/        Feature requirements and audits (chat, RBAC, auth cooldown)
*.md         Security, RBAC and production-readiness reports
```

## Getting started

### Prerequisites
- Node.js 20+
- pnpm (`npm install -g pnpm`)
- PostgreSQL

### Backend

```bash
cd backend
cp .env.example .env     # fill in DB credentials, ACCESS_TOKEN_SECRET, etc.
pnpm install
pnpm dev                 # http://127.0.0.1:3000
```

Optional: `pnpm seed` loads demo data. For production: `pnpm build` then `pnpm start`.

### Frontend

```bash
cd frontend
cp .env.example .env     # VITE_API_URL=http://localhost:3000
pnpm install
pnpm dev                 # http://localhost:5173
```

### Scripts

| Command | Where | Description |
|---|---|---|
| `pnpm dev` | both | Start in development mode |
| `pnpm build` | both | Production build |
| `pnpm test` | both | Run tests |
| `pnpm typecheck` | both | TypeScript check |
| `pnpm lint` | frontend | Lint with oxlint |
| `pnpm start` | backend | Run the compiled server |

## API overview

| Prefix | Area |
|---|---|
| `/api/auth` | Login, logout, refresh, password reset |
| `/api/users` | Users and sessions |
| `/api/organizations`, `/api/organization` | Organizations, members, invitations, SLA |
| `/api/projects` | Projects, members, sprints, dashboards, settings |
| `/api/work-items` | Work items and collaboration |
| `/api/chat`, `/api/conversations` | Chat |
| `/api/notifications` | Notifications |

## Configuration

See [`backend/.env.example`](backend/.env.example) and [`frontend/.env.example`](frontend/.env.example) for all variables, including the database, token secret, CORS origins, SMTP and Cloudinary settings.
