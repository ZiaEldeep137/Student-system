# Student System

A university student-management web app built with Next.js. It covers the
day-to-day records a faculty office deals with — students, professors,
departments, courses, exams and graduation projects — behind a login, with a
dashboard for each role.

## What's inside

- **Students & professors** — profiles and management pages
  (`/dashboard/students`, `/dashboard/professors`)
- **Departments & courses** — department list and course pages, with
  enrollments connecting students to courses
- **Exams** — exam pages with per-student results
- **Graduation projects** — projects with their members and supervising
  professors
- **Chats** — messaging between users (`/dashboard/chats`)
- **Reports** — generated reports by type and record
- **Auth** — registration and login with NextAuth (credentials), passwords
  hashed with bcrypt
- **Chatbot widget** — an in-app help button/drawer

## Tech stack

- [Next.js 15](https://nextjs.org) (App Router) + React 19 + TypeScript
- [Prisma](https://www.prisma.io) ORM with MongoDB
- [NextAuth](https://next-auth.js.org) for authentication
- [MUI](https://mui.com) + Tailwind CSS 4 for the UI
- TanStack React Query, Axios, Recharts, Framer Motion

## Getting started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create your environment file from the example and fill in real values:

   ```bash
   cp .env.example .env
   ```

   | Variable          | What it's for                                  |
   | ----------------- | ---------------------------------------------- |
   | `DATABASE_URL`    | MongoDB connection string used by Prisma       |
   | `NEXTAUTH_SECRET` | Secret used to sign NextAuth session tokens    |
   | `NEXTAUTH_URL`    | Base URL of the app (e.g. `http://localhost:3000`) |

3. Generate the Prisma client:

   ```bash
   npx prisma generate
   ```

4. Run the development server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Script          | Description                                  |
| --------------- | -------------------------------------------- |
| `npm run dev`   | Start the dev server (Turbopack)             |
| `npm run build` | Generate Prisma client, then production build |
| `npm start`     | Start the production server                  |

## API overview

Route handlers live under `src/app/api/`:

| Route                                  | Purpose                              |
| -------------------------------------- | ------------------------------------ |
| `/api/auth/register`, `/api/auth/[...nextauth]` | Registration and NextAuth login |
| `/api/students`, `/api/students/[id]`  | Student records                      |
| `/api/professors`, `/api/professors/[id]` | Professor records                 |
| `/api/departments`, `/api/departments/[id]` | Departments                    |
| `/api/courses`, `/api/courses/[id]`    | Courses                              |
| `/api/enrollments`                     | Student course enrollments           |
| `/api/exams`, `/api/exams/[id]`, `/api/exams/[id]/results` | Exams and results |
| `/api/graduation`, `/api/graduation/[id]` (+ `/members`, `/professors`) | Graduation projects |
| `/api/messages`                        | Chat messages                        |
| `/api/reports`, `/api/reports/[type]/[id]` | Reports                          |
| `/api/tables`, `/api/tables/[id]`      | Timetable tables                     |

## Project structure

```
prisma/schema.prisma   Database schema (MongoDB)
src/app/               Pages (App Router) and API route handlers
src/app/dashboard/     Dashboard pages per section
src/components/        UI components (layout, dashboards, chatbot)
src/lib/               Prisma client and auth helpers
```
