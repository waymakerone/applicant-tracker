# Applicant Tracker — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03
**Last Updated:** 2026-03-03

## Problem Statement

Every growing business needs to hire people. The workflow is universal: post a job, collect applications, screen candidates, interview them, evaluate as a team, and make a hire/reject decision. Yet most SMBs are stuck between two bad options: pay $170-400/month for Breezy HR, Workable, or Lever and fight with bloated features designed for enterprise recruiting teams — or track candidates in a spreadsheet and lose resumes in email threads.

The core workflow is a pipeline. An applicant enters at "Applied" and moves through stages — phone screen, interview, technical assessment, offer — until they're hired or rejected. This is structurally identical to a sales pipeline: cards in columns, drag-and-drop to advance, data captured at each stage. The difference is what you're tracking (people, not deals) and what the stages mean (hiring steps, not sales steps).

The hard parts of hiring for SMBs aren't complex: Where do I see all applicants for this role? Who's interviewing them and when? What did the team think? Did we send the rejection email? These are coordination problems, not technology problems.

This blueprint builds an applicant tracking system as a WaymakerOS app. Jobs and applicants live in Commander Tables (the same database that holds tasks, contacts, and deals). Resumes are stored in Supabase Storage. Interviews sync to Commander Calendar. Hired candidates become Commander Contacts. The app is the view and logic layer — Commander is the data layer. The result is an ATS that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **Job management** — Create, publish, pause, and close job listings with full descriptions, requirements, and salary ranges
2. **Visual hiring pipeline** — Kanban board showing applicants as cards in stage columns, with drag-and-drop to advance or reject
3. **Resume collection** — Upload and store resumes (PDF, image) with inline preview on the applicant detail page
4. **Interview scheduling** — Schedule interviews that sync to Commander Calendar, with type (phone, video, on-site, technical), interviewer assignment, and meeting links
5. **Team evaluation** — Scorecards with ratings, strengths, concerns, and hire/no-hire recommendations to drive collaborative hiring decisions
6. **Hiring dashboard** — At-a-glance view of open positions, pipeline health, time-to-hire, and source effectiveness

## Non-Goals

- This is NOT a payroll or HR management system — no salary processing, benefits, or employee records
- This is NOT an AI resume screening tool — no automated scoring or bias-prone filtering
- This is NOT a job board — no public aggregation of jobs from multiple companies
- This is NOT a background check platform — no criminal record or reference verification automation
- This is NOT an onboarding tool — the lifecycle ends at "hired" (onboarding is a separate workflow)

## Data Model

### Core Objects

**Job** — An open position the organization is hiring for.
- Core fields: title, department, location (remote/hybrid/on-site + city), employment type (full-time/part-time/contract/internship)
- Compensation: salary_min, salary_max, salary_currency
- Content: description (rich text), requirements (rich text)
- Status: draft → open → paused → closed | filled
- Ownership: hiring_manager_id (Clerk user), created_by
- Timestamps: published_at, closed_at

**Pipeline Stage** — A step in the hiring process. Can be org-wide defaults or job-specific.
- Fields: name, display_order, stage_type (applied/screening/interview/offer/hired/rejected)
- If job_id is null, the stage is an org default. If job_id is set, it overrides defaults for that job.
- Default stages seeded: Applied → Phone Screen → Interview → Technical Assessment → Offer → Hired | Rejected

**Applicant** — A person who has applied (or been added) for a specific job.
- Identity: first_name, last_name, email, phone
- Position: job_id, stage_id (FK → pipeline_stages, determines Kanban column)
- Documents: resume_url (Supabase Storage), cover_letter (text)
- Links: linkedin_url, portfolio_url
- Source: source (website/referral/linkedin/indeed/other)
- Background: current_company, current_title
- Assessment: overall_rating (numeric 1-5, calculated average from evaluations), notes
- Status: active → hired | rejected | withdrawn
- Rejection: rejected_reason (text)
- Integration: commander_contact_id (nullable — populated when hired)
- Timestamps: applied_at

**Interview** — A scheduled meeting between an applicant and an interviewer.
- Fields: applicant_id, interviewer_id (Clerk user), scheduled_at (timestamptz), duration_minutes
- Type: interview_type (phone/video/onsite/technical)
- Location: location_or_link (text — URL for video, address for on-site)
- Status: scheduled → completed | cancelled
- Notes: notes (post-interview)
- Integration: commander_event_id (nullable — Calendar event ID)

**Evaluation** — A scorecard submitted by a team member after interacting with an applicant.
- Fields: applicant_id, evaluator_id (Clerk user)
- Rating: rating (integer 1-5)
- Feedback: strengths (text), concerns (text), recommendation (strong_yes/yes/neutral/no/strong_no)
- Notes: notes

### Tables Schema (Commander Tables)

```
ats_jobs
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── title (text, required)
├── department (text, nullable)
├── location (text, nullable — "Remote", "Hybrid — Sydney", "On-site — Melbourne")
├── employment_type (text: full-time, part-time, contract, internship)
├── salary_min (numeric, nullable)
├── salary_max (numeric, nullable)
├── salary_currency (text, default 'USD')
├── description (text, rich text / markdown)
├── requirements (text, rich text / markdown)
├── status (text: draft, open, paused, closed, filled)
├── hiring_manager_id (text, Clerk user ID)
├── created_by (text, Clerk user ID)
├── published_at (timestamptz, nullable)
├── closed_at (timestamptz, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

ats_pipeline_stages
├── id (uuid, PK)
├── organization_id (text)
├── job_id (uuid, nullable, FK → ats_jobs — null means org default)
├── name (text, required)
├── display_order (integer, required)
├── stage_type (text: applied, screening, interview, offer, hired, rejected)
├── created_at (timestamptz)
└── updated_at (timestamptz)

ats_applicants
├── id (uuid, PK)
├── organization_id (text)
├── job_id (uuid, FK → ats_jobs)
├── stage_id (uuid, FK → ats_pipeline_stages)
├── first_name (text, required)
├── last_name (text, required)
├── email (text, required)
├── phone (text, nullable)
├── resume_url (text, nullable — Supabase Storage URL)
├── cover_letter (text, nullable)
├── linkedin_url (text, nullable)
├── portfolio_url (text, nullable)
├── source (text: website, referral, linkedin, indeed, other)
├── current_company (text, nullable)
├── current_title (text, nullable)
├── notes (text, nullable)
├── overall_rating (numeric, nullable — 1 to 5, calculated from evaluations)
├── status (text: active, hired, rejected, withdrawn)
├── rejected_reason (text, nullable)
├── commander_contact_id (text, nullable — populated when hired)
├── applied_at (timestamptz, default now())
├── created_at (timestamptz)
└── updated_at (timestamptz)

ats_interviews
├── id (uuid, PK)
├── organization_id (text)
├── applicant_id (uuid, FK → ats_applicants)
├── interviewer_id (text, Clerk user ID)
├── scheduled_at (timestamptz, required)
├── duration_minutes (integer, default 30)
├── interview_type (text: phone, video, onsite, technical)
├── location_or_link (text, nullable)
├── notes (text, nullable)
├── status (text: scheduled, completed, cancelled)
├── commander_event_id (text, nullable — Calendar event ID)
├── created_at (timestamptz)
└── updated_at (timestamptz)

ats_evaluations
├── id (uuid, PK)
├── organization_id (text)
├── applicant_id (uuid, FK → ats_applicants)
├── evaluator_id (text, Clerk user ID)
├── rating (integer, required — 1 to 5)
├── strengths (text, nullable)
├── concerns (text, nullable)
├── recommendation (text: strong_yes, yes, neutral, no, strong_no)
├── notes (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

### Default Pipeline Stage Seeds

| display_order | name | stage_type |
|---|---|---|
| 1 | Applied | applied |
| 2 | Phone Screen | screening |
| 3 | Interview | interview |
| 4 | Technical Assessment | interview |
| 5 | Offer | offer |
| 6 | Hired | hired |
| 7 | Rejected | rejected |

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All ATS data | Tables | `commander-table-operations` → CRUD on ats_jobs, ats_applicants, ats_pipeline_stages, ats_interviews, ats_evaluations |
| Resume storage | Storage | Upload to Supabase Storage `resumes` bucket, store URL on applicant record |
| Interview scheduling | Calendar | `commander-calendar-operations` → `create_event` with date, time, duration, attendees |
| Hired candidate | Contacts | `commander-contacts` → `create_contact` with name, email, phone, company (your org) |
| Hiring tasks | Tasks | `commander-task-operations` → `create_task` for actions like "send offer", "check references" |
| Offer letters | Docs | `commander-document-operations` → `create_document` to generate offer letter from template |

## Proposed Solution

### Overview

An internal (EX) app deployed to Waymaker Host that provides complete applicant tracking: job management, visual hiring pipeline (Kanban), resume collection, interview scheduling, team evaluations, and a hiring dashboard. All data lives in Commander Tables. Resumes in Supabase Storage. Interviews sync to Commander Calendar. Hired applicants become Commander Contacts.

The app is the view layer and the hiring logic. Commander is the data layer and the integration layer.

### Key Views

1. **Jobs List** (`/`) — Home page. Grid or table of all jobs with status badges, applicant counts, and hiring manager. Filter by status (draft/open/paused/closed/filled) and department.

2. **Job Detail + Pipeline Board** (`/jobs/:id`) — Left panel: job details (title, department, location, salary, description, requirements). Main area: Kanban pipeline board showing applicants as cards in stage columns. Drag-and-drop to advance or reject. Applicant cards show name, rating, source, and days in stage.

3. **Applicant Detail** (`/applicants/:id`) — Full candidate profile: personal info, resume preview, cover letter, links. Tabs for: Timeline (stage changes, interviews, evaluations), Interviews (scheduled and completed), Evaluations (all scorecards), Notes. Actions: advance stage, reject, schedule interview, add evaluation, hire.

4. **Schedule Interview** (modal) — Interview type, date/time picker, duration, interviewer (dropdown of org users), location or meeting link. Creates a Commander Calendar event.

5. **Evaluation Scorecard** (modal) — 1-5 star rating, strengths (text), concerns (text), recommendation (strong yes / yes / neutral / no / strong no), additional notes.

6. **Dashboard** (`/dashboard`) — Open positions count, total active applicants, average time-to-hire, source breakdown (pie chart), pipeline funnel (bar chart), recent activity feed.

7. **Job Posting** (`/jobs/:id/apply`) — Public-facing page (no auth required). Shows job title, description, requirements, location, salary range. Apply form: name, email, phone, resume upload, cover letter, LinkedIn URL. On submit: creates applicant in "Applied" stage.

### User Flow

1. Hiring manager opens Applicant Tracker from Host
2. Creates a new job: "Senior Frontend Developer", Engineering, Remote, $120K-160K
3. Publishes the job — status moves from draft to open
4. Shares the job posting link with candidates
5. Applications come in → applicants appear in "Applied" column
6. Manager reviews resumes, drags promising candidates to "Phone Screen"
7. Schedules phone screens → interviews appear on Commander Calendar
8. After phone screen, interviewer submits an evaluation scorecard
9. Strong candidates dragged to "Interview" → on-site interview scheduled
10. Interview panel each submit evaluations → team views average rating and recommendation breakdown
11. Top candidate dragged to "Offer" → hiring manager creates offer letter via Commander Docs
12. Candidate accepts → dragged to "Hired" → Commander Contact created automatically
13. Rejected candidates get rejection email from templates

## Scope

### Phase 1 (MVP) — Jobs & Pipeline

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth + @dnd-kit
- [ ] Tables schema: ats_jobs, ats_pipeline_stages, ats_applicants, ats_interviews, ats_evaluations
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Seed default pipeline stages
- [ ] Jobs list with status badges, applicant counts, filtering
- [ ] Job form: create/edit job (title, department, location, employment type, salary range, description, requirements)
- [ ] Job detail page with pipeline board
- [ ] Kanban pipeline board with @dnd-kit drag-and-drop
- [ ] Applicant cards: name, current stage, rating, applied date, source
- [ ] Add applicant modal with resume upload to Supabase Storage
- [ ] Applicant detail page: personal info, resume preview, stage history
- [ ] Pipeline stage management (reorder, add custom stages per job)

### Phase 2 — Interviews & Evaluations

- [ ] Schedule interview modal: type, date/time, duration, interviewer, link/location
- [ ] Interview creates Commander Calendar event (linked via commander_event_id)
- [ ] Interview list on applicant detail page (scheduled, completed, cancelled)
- [ ] Evaluation scorecard form: 1-5 star rating, strengths, concerns, recommendation
- [ ] Team evaluation summary: average rating, recommendation breakdown (pie chart)
- [ ] Resume/CV viewer: PDF inline viewer, image viewer with zoom
- [ ] Mark interview as completed with notes
- [ ] Interviewer assignment from org user list

### Phase 3 — Communication & Workflow

- [ ] Email applicant button: compose modal with to/subject/body
- [ ] Rejection email templates: configurable per stage, variable substitution ({{first_name}}, {{job_title}})
- [ ] Offer letter generation via Commander Docs (template with applicant + job data merged)
- [ ] Bulk actions on pipeline: advance multiple applicants, reject multiple with reason
- [ ] Applicant search: by name, email, current job title
- [ ] Filters: by stage, rating, source, date range
- [ ] Activity timeline on applicant detail: applied, stage changes, interviews scheduled/completed, evaluations submitted
- [ ] Create hiring task via Commander Tasks (e.g., "Check references for Jane Doe")

### Phase 4 — Dashboard & Polish

- [ ] Hiring dashboard: open positions count, total active applicants, average time-to-hire, source breakdown pie chart, pipeline funnel visualization, recent activity feed
- [ ] Public job posting page: shareable link (no auth required), apply form (name, email, resume, cover letter)
- [ ] Hired applicant → create Commander Contact (name, email, phone, linked via commander_contact_id)
- [ ] Mobile-responsive layouts: pipeline scrolls horizontally, card-based views on small screens
- [ ] Empty states for all views
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- AI resume screening or automated candidate scoring
- Background check or reference verification automation
- Video interview recording or live video platform
- Payroll integration or salary negotiation tools
- Multi-company job board aggregation
- HRIS integration (BambooHR, Gusto, etc.) — hired candidates become Commander Contacts
- Onboarding workflows — the lifecycle ends at "hired"
- Social media job posting distribution

## Success Criteria

| Metric | Target |
|--------|--------|
| Job creation | < 3 minutes to create and publish a job listing |
| Applicant pipeline | Drag-and-drop stage change persists in < 1 second |
| Interview scheduling | < 60 seconds to schedule and sync to Commander Calendar |
| Evaluation entry | < 2 minutes to complete a scorecard |
| Team consensus | Average rating and recommendation visible at a glance |
| Build time (with AI) | < 4 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- Supabase Storage for resume files
- (Optional) Commander Calendar for interview scheduling
- (Optional) Commander Contacts for hired candidate records
- (Optional) Commander Tasks for hiring action items
- (Optional) Commander Docs for offer letter generation

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Large resume files | Low | Low | Max file size 10MB; Storage handles large files natively |
| Complex pipeline customization | Medium | Low | Sensible defaults; per-job overrides for advanced users |
| Calendar not configured | Medium | Low | Interviews still tracked in ATS; Calendar sync is optional |
| Team evaluation disagreements | Medium | Low | Show all individual scores; app surfaces data, humans decide |
| Public job posting spam | Medium | Medium | Rate limiting on apply form; CAPTCHA in future iteration |

## Open Questions

- [x] Internal (EX) or external (CX)? **EX — team members only (except public job posting page)**
- [x] AI resume screening? **Out of scope — humans review resumes**
- [x] Video interview integration? **Out of scope — use Zoom/Google Meet links in location_or_link field**
- [x] Multi-company support? **Organization-scoped via Clerk — each org has its own jobs and applicants**
- [ ] GDPR/privacy compliance for applicant data? **Future iteration — data retention policies and right-to-delete**
