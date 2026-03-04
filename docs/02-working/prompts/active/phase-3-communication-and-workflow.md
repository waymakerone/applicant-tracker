---
sync:
  type: doc
  layer: Applicant Tracker
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-interviews-and-evaluations"]
  started_at: null
  completed_at: null
---

# Phase 3: Communication & Workflow

**Goal:** Email applicants directly from the app, use rejection email templates with variable substitution, generate offer letters via Commander Docs, perform bulk actions on the pipeline (advance/reject multiple), search and filter applicants, and display an activity timeline on the applicant detail page. Create hiring tasks via Commander Tasks.

**PRD Reference:** `docs/01-planning/product-requirements/applicant-tracker-prd.md` — Phase 3

---

## What to Build

### 1. Email Applicant Modal

A compose modal for sending an email to an applicant. Accessible from the applicant detail page and from the pipeline board (card menu).

**Layout:**
- To: pre-filled with applicant email (read-only, with applicant name displayed)
- Subject: text input (required)
- Body: textarea with basic formatting (or rich text if feasible)
- Template selector: dropdown to load a saved template (see section 2)
- "Send" button

**On submit:**
1. Send email via Commander Journeys or a transactional email edge function
2. Log the email as an activity on the applicant timeline (type: "email_sent", with subject and body stored)
3. Close modal, show success toast

**If email infrastructure is not configured:**
- Show a "Copy to clipboard" alternative that copies a formatted email (To, Subject, Body) for pasting into their email client
- Still log the action on the timeline as "email_drafted"

### 2. Rejection Email Templates

Configurable email templates for rejecting applicants at different stages. Templates support variable substitution.

**Template data model (stored in a new table or as JSON in a config table):**

```
ats_email_templates
├── id (uuid, PK)
├── organization_id (text)
├── name (text) — e.g., "Phone Screen Rejection", "Post-Interview Rejection"
├── subject (text) — e.g., "Update on your application for {{job_title}}"
├── body (text) — template body with variables
├── stage_type (text, nullable) — auto-suggest this template when rejecting from a specific stage
├── is_default (boolean) — one default rejection template
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

**Available template variables:**
- `{{first_name}}` — Applicant first name
- `{{last_name}}` — Applicant last name
- `{{full_name}}` — First + last name
- `{{job_title}}` — Job title
- `{{department}}` — Job department
- `{{company_name}}` — Organization name
- `{{stage_name}}` — Stage the applicant was rejected from

**Default templates seeded:**

**Template 1: "Early Stage Rejection"** (stage_type: screening)
```
Subject: Update on your application for {{job_title}}

Hi {{first_name}},

Thank you for your interest in the {{job_title}} position at {{company_name}} and for taking the time to apply.

After careful review, we've decided to move forward with other candidates whose experience more closely matches our current needs.

We appreciate your interest in {{company_name}} and wish you the best in your job search.

Best regards,
{{company_name}} Hiring Team
```

**Template 2: "Post-Interview Rejection"** (stage_type: interview)
```
Subject: Following up on your {{job_title}} interview

Hi {{first_name}},

Thank you for taking the time to interview with us for the {{job_title}} position. We enjoyed getting to know you and learning about your experience.

After thoughtful consideration, we've decided to proceed with another candidate for this role. This was a difficult decision, and it does not diminish our respect for your skills and experience.

We'll keep your resume on file and reach out if a more suitable opportunity arises. We encourage you to apply again in the future.

Best regards,
{{company_name}} Hiring Team
```

**Template management:**
- Settings page or modal for managing templates
- Create, edit, delete templates
- Preview with sample data
- Set default template per stage type

**Integration with rejection flow:**
- When rejecting an applicant (drag to "Rejected" or reject button):
  1. Rejection reason modal appears (from Phase 1)
  2. Below the reason, add: "Send rejection email?" toggle (default on)
  3. If on: template selector (auto-selects template matching the applicant's current stage_type)
  4. Preview of the email with variables filled in
  5. Option to edit before sending
  6. On confirm: reject applicant + send email (or copy to clipboard)

### 3. Offer Letter Generation

Generate an offer letter for applicants in the "Offer" stage using Commander Docs.

**Trigger:** "Generate Offer" button on applicant detail page (visible when applicant is in Offer stage).

**Offer data modal:**
- Position title (pre-filled from job)
- Department (pre-filled from job)
- Start date (date picker)
- Salary (number input, pre-filled from job salary_max or midpoint)
- Employment type (pre-filled from job)
- Manager name (text, pre-filled from hiring manager)
- Additional terms (textarea, optional)

**On submit:**
1. Create a Commander Doc via `commander-document-operations` → `create_document`:
   ```typescript
   {
     action: 'create_document',
     data: {
       title: `Offer Letter — ${applicant.first_name} ${applicant.last_name} — ${job.title}`,
       content: generateOfferLetterContent({
         applicantName: `${applicant.first_name} ${applicant.last_name}`,
         jobTitle: job.title,
         department: job.department,
         startDate,
         salary,
         employmentType,
         managerName,
         additionalTerms,
         companyName: organizationName,
       }),
       document_type: 'general',
     }
   }
   ```
2. Log the action on the applicant timeline: "Offer letter generated"
3. Show link to the generated document in Commander

**Offer letter template (generated as markdown content):**
```markdown
# Offer of Employment

**Date:** {today}
**To:** {applicant name}

Dear {first_name},

We are pleased to extend an offer of employment for the position of **{job_title}** in the **{department}** department at **{company_name}**.

## Position Details

- **Title:** {job_title}
- **Department:** {department}
- **Employment Type:** {employment_type}
- **Start Date:** {start_date}
- **Reporting To:** {manager_name}

## Compensation

- **Annual Salary:** {salary} {currency}

{additional_terms}

We are excited about the prospect of you joining our team and look forward to your response.

Sincerely,
{manager_name}
{company_name}
```

### 4. Bulk Actions on Pipeline

Allow hiring managers to take actions on multiple applicants at once from the pipeline board.

**Selection mode:**
- "Select" toggle button on the pipeline board header
- When active: checkboxes appear on each applicant card
- Select individual cards or "Select All" per column
- Selection count badge: "4 selected"

**Bulk action toolbar (appears when 1+ cards selected):**
- "Advance Stage" → moves all selected to the next pipeline stage
- "Move to Stage..." → dropdown to pick a specific stage
- "Reject" → rejection reason modal (same reason applied to all) + optional bulk rejection email
- "Cancel" → deselect all

**Advance stage logic:**
- Each applicant moves to the stage with `display_order = current_display_order + 1`
- If an applicant is already at the last non-terminal stage (before Hired/Rejected), show a warning
- Cannot bulk-move to Hired (that requires individual action with Commander Contact creation)

**Reject logic:**
- All selected applicants move to "Rejected" stage
- Same rejection reason applied to all
- If email toggle is on: queue rejection emails for all (using the template or custom message)
- Status updated to `rejected`

### 5. Applicant Search & Filters

Add comprehensive search and filtering to the pipeline board and a dedicated applicant list view.

**Global Applicant List (`/applicants`):**
A new route showing all applicants across all jobs in a table view.

**Table columns:**
- Name (sortable)
- Email
- Job title (which job they applied for, clickable → job detail)
- Current stage (colored badge)
- Source badge
- Overall rating (stars)
- Applied date (sortable)
- Status (active/hired/rejected/withdrawn)

**Search:**
- Text search across: first_name, last_name, email, current_title
- Instant search (debounced, 300ms)

**Filters:**
- Job (dropdown — filter to a specific job)
- Stage (multi-select dropdown)
- Rating (minimum rating slider or dropdown: Any, 3+, 4+, 5)
- Source (multi-select: Website, Referral, LinkedIn, Indeed, Other)
- Date range (applied_at date range picker)
- Status (multi-select: Active, Hired, Rejected, Withdrawn)

**Pipeline board search:**
- Search bar above the pipeline board
- Filters applicant cards across all columns (non-matching cards are dimmed or hidden)
- Same search fields: name, email, title

### 6. Activity Timeline

Replace the placeholder timeline on the applicant detail page (Overview or Timeline tab) with a real activity log.

**Activity events (stored as computed from existing data, not a separate table):**

Build the timeline by querying and merging:
- **Applied:** from `applicant.applied_at` — "Applied for {job_title}"
- **Stage changes:** inferred from current stage vs timestamps (or tracked via a simple `ats_activity_log` table)
- **Interviews scheduled:** from `ats_interviews` — "Phone interview scheduled with {interviewer} for {date}"
- **Interviews completed:** from `ats_interviews` where status=completed — "Interview completed with {interviewer}"
- **Evaluations submitted:** from `ats_evaluations` — "{evaluator} submitted an evaluation: {rating} stars, {recommendation}"
- **Emails sent:** logged when emails are sent (store in activity log)
- **Offer generated:** logged when offer letter is created
- **Status changes:** hired, rejected, withdrawn

**Activity log table (optional but recommended):**

```
ats_activity_log
├── id (uuid, PK)
├── organization_id (text)
├── applicant_id (uuid, FK → ats_applicants)
├── activity_type (text: applied, stage_change, interview_scheduled, interview_completed, evaluation_submitted, email_sent, offer_generated, status_change)
├── description (text) — human-readable description
├── metadata (jsonb, nullable) — extra data (e.g., from_stage, to_stage, email_subject)
├── actor_id (text, Clerk user ID — who performed the action)
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

**Timeline display:**
- Vertical timeline, newest at top
- Each entry: icon (by type) + description + actor name + relative timestamp
- Icons: briefcase (applied), arrow-right (stage change), calendar (interview), star (evaluation), mail (email), file-text (offer), check-circle (hired), x-circle (rejected)
- Grouped by date ("Today", "Yesterday", "March 1, 2026")

### 7. Hiring Tasks via Commander Tasks

Allow users to create action items related to the hiring process that appear on Commander Taskboard.

**"Create Task" button on applicant detail page.**

**Task creation modal:**
- Task name (text, required) — e.g., "Check references for Jane Doe"
- Description (textarea, optional) — e.g., "Contact 2 professional references before interview"
- Assignee (dropdown of org users)
- Due date (date picker)

**On submit:**
1. Create Commander Task via `commander-task-operations` → `create_task`:
   ```typescript
   {
     action: 'create_task',
     data: {
       name: taskName,
       description: `${description}\n\nRelated to: ${applicant.first_name} ${applicant.last_name} — ${job.title}`,
       assignee_id: assigneeId,
       due_date: dueDate,
     }
   }
   ```
2. Log on applicant timeline: "Task created: {task_name}"
3. Show success toast with link to Commander Taskboard

---

## Acceptance Criteria

- [ ] Email compose modal opens from applicant detail and pipeline card menu
- [ ] Email pre-fills applicant's email address
- [ ] Template selector loads saved email templates
- [ ] Template variables ({{first_name}}, {{job_title}}, etc.) are substituted correctly
- [ ] Email send works (or graceful fallback to copy-to-clipboard)
- [ ] Email actions logged on applicant timeline
- [ ] Default rejection templates seeded (early stage + post-interview)
- [ ] Template management: create, edit, delete, preview
- [ ] Rejection flow includes email toggle with template auto-selection
- [ ] Offer letter generation creates a Commander Doc with merged data
- [ ] Offer letter accessible via link from applicant detail
- [ ] Bulk select mode: checkboxes appear on pipeline cards
- [ ] "Select All" per column works
- [ ] Bulk advance stage moves all selected to next stage
- [ ] Bulk move to specific stage works via dropdown
- [ ] Bulk reject applies same reason to all + optional email
- [ ] Cannot bulk-move to Hired (individual action required)
- [ ] Global applicant list shows all applicants across jobs
- [ ] Search by name, email, title works with instant results
- [ ] Filters work: job, stage, rating, source, date range, status
- [ ] Pipeline board search dims/hides non-matching cards
- [ ] Activity timeline shows all events in chronological order
- [ ] Timeline entries have correct icons, descriptions, and timestamps
- [ ] Activity log captures: applied, stage changes, interviews, evaluations, emails, offers
- [ ] "Create Task" creates a Commander Task linked to the applicant
- [ ] Task logged on applicant timeline
