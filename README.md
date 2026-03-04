# Applicant Tracker

A complete applicant tracking system built on WaymakerOS. Post jobs, track candidates through your hiring pipeline, schedule interviews, collect team evaluations, and make data-driven hiring decisions — all integrated with Commander Tables, Calendar, Contacts, Tasks, and Docs.

## What You Get

- **Job Listings** — Create and manage open positions with department, location, salary range, and requirements
- **Applicant Pipeline** — Kanban board to visually track candidates through hiring stages (Applied, Phone Screen, Interview, Assessment, Offer, Hired/Rejected)
- **Resume Upload** — Drag-and-drop resumes and CVs into Supabase Storage with inline preview
- **Interview Scheduling** — Schedule phone, video, and on-site interviews that sync to Commander Calendar
- **Team Evaluations** — Scorecards with 1-5 ratings, strengths, concerns, and hire/no-hire recommendations
- **Hiring Dashboard** — Open positions, applicants by stage, time-to-hire metrics, source breakdown

## Replaces

Breezy HR, Workable, Lever, Greenhouse, JazzHR — without the $170-400/month price tag.

## Commander Tools Used

| Tool | How the Applicant Tracker Uses It |
|------|------|
| **Tables** | All ATS data (jobs, applicants, pipeline stages, interviews, evaluations) |
| **Storage** | Resume and CV file storage (PDFs and images) |
| **Calendar** | Interview scheduling — events sync to Commander Calendar |
| **Contacts** | Hired candidates become Commander Contacts |
| **Tasks** | Hiring action items (send offer, check references, etc.) |
| **Docs** | Offer letter generation via Commander Docs |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 3-4 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Jobs & Pipeline | App scaffold, schema, job CRUD, Kanban pipeline board with drag-and-drop, applicant list, resume upload |
| 2 — Interviews & Evaluations | Schedule interviews (syncs to Calendar), evaluation scorecards, team consensus view, resume viewer |
| 3 — Communication & Workflow | Email applicants, rejection templates, offer generation (Docs), bulk actions, search + filters, activity timeline |
| 4 — Dashboard & Polish | Hiring dashboard, public job posting page, hired → Commander Contact, mobile responsive, deploy |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- Supabase Storage bucket for resumes
- (Optional) Commander Calendar for interview scheduling
- (Optional) Commander Contacts for hired candidate records
