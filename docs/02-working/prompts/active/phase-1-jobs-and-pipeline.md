---
sync:
  type: doc
  layer: Applicant Tracker
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Jobs & Pipeline

**Goal:** App scaffold with auth, data schema, job CRUD, a Kanban pipeline board with drag-and-drop for applicants, applicant list with resume upload, and an applicant detail page. Default pipeline stages seeded.

**PRD Reference:** `docs/01-planning/product-requirements/applicant-tracker-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app with @dnd-kit for drag-and-drop.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/jobs/:id`, `/applicants/:id`, `/dashboard`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/storage.ts` — Supabase Storage helper for resume uploads
- `src/lib/types.ts` — TypeScript interfaces for Job, PipelineStage, Applicant, Interview, Evaluation
- `src/index.css` — Tailwind base + design tokens

**Auth pattern:**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'ats_jobs', filters: {} } }),
})
```

**Dependencies to install:**
```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**ats_pipeline_stages** — Seed with defaults:

| display_order | name | stage_type |
|---|---|---|
| 1 | Applied | applied |
| 2 | Phone Screen | screening |
| 3 | Interview | interview |
| 4 | Technical Assessment | interview |
| 5 | Offer | offer |
| 6 | Hired | hired |
| 7 | Rejected | rejected |

These are org-level defaults (`job_id = null`). When a job is created, it uses the org defaults. Users can add job-specific stages later.

**ats_jobs** — See PRD for full schema. Key fields: title, department, location, employment_type, salary_min, salary_max, salary_currency, description, requirements, status, hiring_manager_id, created_by.

**ats_applicants** — See PRD. Key fields: job_id, stage_id (FK → pipeline_stages), first_name, last_name, email, resume_url, source, status, overall_rating, applied_at.

**ats_interviews** — See PRD. Created now but populated in Phase 2.

**ats_evaluations** — See PRD. Created now but populated in Phase 2.

### 3. API Layer

Create a service module for each entity:

```
src/services/
├── jobs.ts           — list, get, create, update, delete, publish, pause, close
├── applicants.ts     — list, get, create, update, delete, moveStage, reject, hire
├── pipeline.ts       — listStages, createStage, reorderStages, deleteStage
├── interviews.ts     — list, get, create, update, delete (populated Phase 2)
├── evaluations.ts    — list, get, create (populated Phase 2)
└── storage.ts        — uploadResume, getResumeUrl, deleteResume
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

Resume uploads use Supabase Storage directly:
```typescript
// Upload resume to storage
const filePath = `${organizationId}/${applicantId}/${file.name}`
const { data, error } = await supabase.storage
  .from('resumes')
  .upload(filePath, file, { upsert: true })

// Get public URL
const { data: { publicUrl } } = supabase.storage
  .from('resumes')
  .getPublicUrl(filePath)
```

### 4. Jobs List (/)

The home page. A grid of job cards showing all positions.

**Job Cards:**
- Title (bold, large)
- Department + Location (subtitle line)
- Employment type badge (full-time=violet, part-time=blue, contract=amber, internship=green)
- Salary range (formatted: "$120K - $160K USD")
- Status badge: draft=grey, open=green, paused=yellow, closed=grey, filled=violet
- Applicant count (e.g., "24 applicants")
- Hiring manager name/avatar
- Published date (or "Draft" if unpublished)

**Filters:**
- Status dropdown (All, Draft, Open, Paused, Closed, Filled)
- Department dropdown (populated from existing jobs)
- Search by job title

**Actions:**
- "New Job" button → opens job form modal
- Click card → navigate to job detail + pipeline board
- Card menu (three dots): Edit, Pause/Resume, Close, Delete (draft only)

**Empty state:** "No jobs yet. Create your first job listing to start hiring." with New Job button.

### 5. Job Form (Modal)

A modal form for creating or editing a job listing.

**Fields:**
- Title (text input, required) — e.g., "Senior Frontend Developer"
- Department (text input with suggestions from existing jobs) — e.g., "Engineering"
- Location (text input) — e.g., "Remote", "Hybrid — Sydney", "On-site — Melbourne"
- Employment type (radio: Full-time, Part-time, Contract, Internship)
- Salary range:
  - Min (number input, optional)
  - Max (number input, optional)
  - Currency (dropdown, defaults to USD)
- Description (textarea / rich text, required) — Job description in markdown
- Requirements (textarea / rich text) — Skills and requirements in markdown
- Hiring manager (dropdown of org users, defaults to current user)

**On submit:**
1. Create job with status `draft`
2. Close modal, refresh jobs list
3. User can publish separately via the job detail page

### 6. Job Detail + Pipeline Board (/jobs/:id)

The core view. Job info at the top, pipeline Kanban board below.

**Job header:**
- Title, department, location, salary range
- Status badge with actions: Publish (draft→open), Pause (open→paused), Resume (paused→open), Close (→closed), Mark Filled (→filled)
- Edit button → opens job form modal in edit mode
- Applicant count total

**Pipeline Board (Kanban):**

Columns for each pipeline stage (from `ats_pipeline_stages` where `job_id = this job's id` OR `job_id IS NULL`, ordered by `display_order`).

**Column layout:**
- Column header: stage name + applicant count in that stage
- "Hired" and "Rejected" are terminal columns — visually distinct (green and red headers respectively)
- Each column is scrollable vertically if many applicants

**Applicant Cards:**
- Full name (bold)
- Current title @ Current company (subtitle, if available)
- Source badge (small, muted): website, referral, linkedin, indeed, other
- Overall rating: 1-5 stars (empty if no evaluations yet)
- Applied date: "3 days ago" relative format
- Days in current stage: "In this stage: 5 days" (muted text)
- Resume indicator: paperclip icon if resume_url is set

**Drag and Drop:**
- Use `@dnd-kit/core` and `@dnd-kit/sortable`
- Dragging an applicant card to a new column calls `applicants.moveStage(applicantId, newStageId)`
- If moved to "Rejected": prompt for rejection reason (modal with text input + common reasons dropdown)
- If moved to "Hired": trigger hire flow (Phase 4 creates Commander Contact — for now just update status)
- Visual feedback: drop zone highlights on hover, card has a lifted shadow while dragging
- Persist new stage_id to database immediately on drop

**"Add Applicant" button (per column or global):**
- Quick-add: first name, last name, email, source, resume upload
- Applicant added to "Applied" stage by default (or to the column where the button was clicked)

**Click applicant card → navigate to applicant detail**

### 7. Add Applicant (Modal)

A modal form for manually adding an applicant to a job.

**Fields:**
- First name (text, required)
- Last name (text, required)
- Email (text, required)
- Phone (text, optional)
- Source (dropdown: Website, Referral, LinkedIn, Indeed, Other)
- LinkedIn URL (text, optional)
- Portfolio URL (text, optional)
- Current company (text, optional)
- Current title (text, optional)
- Cover letter (textarea, optional)
- Notes (textarea, optional)
- Resume upload (drag-and-drop zone: accepts application/pdf, image/*)

**Resume upload zone:**
- Drag-and-drop area: "Drop resume here or click to upload"
- Accept: application/pdf, image/jpeg, image/png
- Max file size: 10MB
- Show file name + size after upload
- "Remove" button to clear the upload

**On submit:**
1. If resume file provided: upload to Supabase Storage first, get URL
2. Create applicant in `ats_applicants` with stage_id set to "Applied" stage
3. Status defaults to `active`
4. applied_at set to now()
5. Close modal, refresh pipeline board

### 8. Applicant Detail (/applicants/:id)

Full view of a single applicant.

**Layout:**
- Left column (60%): applicant info + tabs
- Right column (40%): resume preview

**Applicant header:**
- Full name (large)
- Current title @ Current company
- Email + phone (clickable links)
- LinkedIn + portfolio URLs (icon links)
- Source badge
- Overall rating (stars)
- Current stage badge (colored by stage_type)
- Status badge: active=blue, hired=green, rejected=red, withdrawn=grey

**Tabs:**
- **Overview** — All personal info fields, editable if status is active. Notes textarea.
- **Timeline** — Activity feed (stage changes, interviews, evaluations). Built as a vertical timeline with date, action, and actor. Placeholder entries for now — populated as features are added in later phases.
- **Interviews** — List of interviews (scheduled, completed, cancelled). Placeholder — populated in Phase 2.
- **Evaluations** — List of scorecards. Placeholder — populated in Phase 2.

**Resume preview (right column):**
- If PDF: embedded PDF viewer (iframe or lightweight library)
- If image: display with zoom-on-click
- If none: "No resume uploaded" with upload button
- Download button

**Actions:**
- Advance to next stage (button → moves to next stage in order)
- Reject (button → rejection reason modal)
- Edit applicant (button → inline edit)
- Delete applicant (if no interviews/evaluations — confirm dialog)
- Back to job pipeline

### 9. Pipeline Stage Management

Allow users to customize pipeline stages for a specific job.

**On job detail page:**
- "Customize Pipeline" button opens a stage management panel/modal
- Shows current stages in order with drag handles for reordering
- "Add Stage" button: name input + stage_type dropdown
- Delete stage (only if no applicants in that stage)
- Reorder via drag-and-drop
- Changes create job-specific stages (copies org defaults to job-specific, then allows edits)

**Stage types and their meaning:**
- `applied` — Entry point, first stage
- `screening` — Initial review stages (phone screen, etc.)
- `interview` — In-person or deep-dive stages
- `offer` — Offer extended
- `hired` — Terminal positive (green)
- `rejected` — Terminal negative (red)

### 10. Design Tokens

Use a professional, accessible design:
- Font: `Geist` (load from Google Fonts)
- Primary: `#7C3AED` (violet) — primary buttons, links, active states, job badges
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, pipeline board background
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Green: `#059669` — hired status, positive indicators
- Red: `#DC2626` — rejected status, negative indicators
- Blue: `#3B82F6` — interview scheduled, info states
- Amber: `#D97706` — contract/pending states
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Pipeline columns: `border-radius: 8px`, slightly darker surface background
- Applicant cards in pipeline: white, `border-radius: 8px`, `border-left: 3px solid` colored by stage_type
- Spacing: 8px base grid

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required)
- [ ] Jobs list shows all jobs as cards with correct status badges and applicant counts
- [ ] Search by job title works
- [ ] Filter by status and department works
- [ ] Job form creates a job with all fields
- [ ] Job detail page shows job info and pipeline board
- [ ] Pipeline board shows applicants as cards in stage columns
- [ ] Drag-and-drop moves applicants between stages and persists to DB
- [ ] Moving to "Rejected" prompts for rejection reason
- [ ] Moving to "Hired" updates applicant status
- [ ] Add applicant modal creates an applicant with resume upload
- [ ] Resume stored in Supabase Storage, URL saved on applicant
- [ ] Applicant detail page shows all info + resume preview
- [ ] Edit applicant works (active status only)
- [ ] Delete applicant works (no interviews/evaluations) with confirmation
- [ ] Default pipeline stages seeded on first load
- [ ] Pipeline stage management: add, reorder, delete custom stages
- [ ] Empty states for all views (no jobs, no applicants in a stage)
- [ ] Responsive: pipeline scrolls horizontally on mobile, job cards stack
