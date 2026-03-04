# Applicant Tracker

Post jobs, track applicants through your hiring pipeline, schedule interviews, and collaborate on hiring decisions — powered by Commander Tables, Calendar, and Contacts.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Storage | Supabase Storage (resumes bucket) |
| Drag & Drop | @dnd-kit/core + @dnd-kit/sortable |
| Charts | recharts |
| Hosting | Waymaker Host (EX app) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Jobs & Pipeline | `docs/02-working/prompts/active/phase-1-jobs-and-pipeline.md` | todo |
| 2 — Interviews & Evaluations | `docs/02-working/prompts/active/phase-2-interviews-and-evaluations.md` | todo |
| 3 — Communication & Workflow | `docs/02-working/prompts/active/phase-3-communication-and-workflow.md` | todo |
| 4 — Dashboard & Polish | `docs/02-working/prompts/active/phase-4-dashboard-and-polish.md` | todo |

## Data Model (Quick Reference)

```
ats_jobs ──< ats_applicants ──< ats_interviews
                  │                    │
                  │               ats_evaluations
                  │
             ats_pipeline_stages
                  │
             resume files
             (Supabase Storage)
```

- **Job** defines an open position with department, location, salary range, and requirements
- **Pipeline Stage** defines the hiring workflow — org defaults or job-specific overrides
- **Applicant** is a candidate for a specific job, moves through pipeline stages via Kanban drag-and-drop
- **Interview** is a scheduled conversation between an applicant and an interviewer, linked to Commander Calendar
- **Evaluation** is a scorecard submitted by a team member after meeting an applicant (rating + recommendation)

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All ATS data | Tables | `commander-table-operations` → CRUD on ats_jobs, ats_applicants, ats_pipeline_stages, ats_interviews, ats_evaluations |
| Resume storage | Storage | Supabase Storage `resumes` bucket |
| Interview scheduling | Calendar | `commander-calendar-operations` → `create_event` |
| Hired candidate record | Contacts | `commander-contacts` → `create_contact` |
| Hiring tasks | Tasks | `commander-task-operations` → `create_task` |
| Offer letters | Docs | `commander-document-operations` → `create_document` |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Resume uploads go to Supabase Storage, URL saved on the applicant record
- Scheduling an interview also creates a Commander Calendar event (linked via `commander_event_id`)
- Hiring an applicant creates a Commander Contact (linked via `commander_contact_id`)
- Design tokens: Violet `#7C3AED` primary, Green `#059669` for hired, Red `#DC2626` for rejected, Blue `#3B82F6` for interviews scheduled
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/applicant-tracker-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Storage API | Supabase Storage → `resumes` bucket |
| Calendar API | `commander-calendar-operations` → `create_event` |
| Contacts API | `commander-contacts` → `create_contact` |
| Tasks API | `commander-task-operations` → `create_task` |
| Docs API | `commander-document-operations` → `create_document` |
