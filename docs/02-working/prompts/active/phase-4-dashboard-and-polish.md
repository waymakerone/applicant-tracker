---
sync:
  type: doc
  layer: Applicant Tracker
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-communication-and-workflow"]
  started_at: null
  completed_at: null
---

# Phase 4: Dashboard & Polish

**Goal:** Hiring dashboard with key metrics and visualizations, public job posting page (shareable link, no auth), hired applicant → Commander Contact creation, mobile-responsive layouts, empty states, and deploy-ready configuration.

**PRD Reference:** `docs/01-planning/product-requirements/applicant-tracker-prd.md` — Phase 4

---

## What to Build

### 1. Hiring Dashboard (/dashboard)

A comprehensive dashboard showing hiring metrics, pipeline health, and recent activity.

**Layout: Grid of metric cards + charts + activity feed.**

**Row 1 — Summary Cards (4 cards in a row):**

- **Open Positions** — Count of jobs with status `open`. Icon: briefcase. Click → navigates to Jobs list filtered by open.
- **Active Applicants** — Count of applicants with status `active` across all open jobs. Icon: users. Click → navigates to global applicant list filtered by active.
- **Avg Time to Hire** — Average days between `applied_at` and the date status changed to `hired`, calculated from applicants hired in the last 90 days. Icon: clock. Format: "18 days". Show "—" if no hires yet.
- **Hired This Month** — Count of applicants with status `hired` where the hire date is in the current month. Icon: check-circle. Green color.

**Row 2 — Charts (2 charts side by side):**

**Source Breakdown (Pie/Donut Chart):**
- Breakdown of all active applicants by source (Website, Referral, LinkedIn, Indeed, Other)
- Each slice labeled with count and percentage
- Use `recharts` PieChart component
- Colors: Website=#7C3AED, Referral=#059669, LinkedIn=#3B82F6, Indeed=#F59E0B, Other=#6B7280
- Title: "Applicant Sources"

**Pipeline Funnel (Horizontal Bar Chart):**
- One bar per pipeline stage, showing count of active applicants in each stage across all open jobs
- Bars ordered by stage display_order (Applied at top, Offer at bottom)
- Bars colored by stage_type: applied=#7C3AED, screening=#3B82F6, interview=#D97706, offer=#059669
- Hired and Rejected shown separately as summary numbers below the funnel
- Title: "Pipeline Funnel"

**Row 3 — Recent Activity Feed:**
- Last 20 activity log entries across all applicants
- Same timeline format as the applicant detail page but aggregated
- Each entry shows: applicant name (linked), job title, action description, actor, timestamp
- "View all" link if more than 20 entries

**Row 4 — Jobs Overview Table:**
- Table of all open jobs with per-job stats:
  - Job title (linked to job detail)
  - Department
  - Days open (since published_at)
  - Applicant count
  - In-process count (applicants not in Applied, Hired, or Rejected)
  - Interviews this week
  - Hiring manager

### 2. Public Job Posting Page (/jobs/:id/apply)

A public-facing page for a specific job that does NOT require authentication. Candidates can view the job details and submit an application.

**Route:** `/jobs/:id/apply` — this route should NOT be wrapped in the Clerk auth provider (or use a public layout).

**Layout: Clean, branded, single-column.**

**Job details section:**
- Job title (large heading)
- Department + Location
- Employment type badge
- Salary range (if set): "$120K - $160K USD" or "Salary: Competitive" if not set
- Published date
- Job description (rendered markdown)
- Requirements (rendered markdown)
- Company name (from Clerk organization)

**Application form:**
- First name (text, required)
- Last name (text, required)
- Email (text, required, validated)
- Phone (text, optional)
- LinkedIn URL (text, optional)
- Portfolio URL (text, optional)
- Cover letter (textarea, optional)
- Resume upload (drag-and-drop, accepts PDF and images, max 10MB)
- Source (hidden field, set to "website")
- "Submit Application" button

**On submit:**
1. Upload resume to Supabase Storage (public upload endpoint or a dedicated edge function)
2. Create applicant in `ats_applicants`:
   - job_id = this job
   - stage_id = "Applied" stage (first stage by display_order)
   - status = "active"
   - source = "website"
   - applied_at = now()
3. Log activity: "Applied via job posting"
4. Show success page: "Thank you for applying! We'll review your application and get back to you."
5. Do NOT redirect to the main app (candidate is not a team member)

**Error handling:**
- If job is not `open`: show "This position is no longer accepting applications" with company name
- If job doesn't exist: 404 page
- Form validation errors shown inline
- Duplicate email check: warn if same email already applied for this job (allow re-submission with confirmation)

**SEO/sharing:**
- Page title: "{Job Title} at {Company Name}"
- Meta description: first 160 chars of job description
- Open Graph tags for social sharing

**Rate limiting:**
- Basic client-side rate limiting: disable submit button for 5 seconds after submission
- Note: server-side rate limiting is a future enhancement

### 3. Hired Applicant → Commander Contact

When an applicant is moved to the "Hired" stage (or has their status set to `hired`), automatically create a Commander Contact.

**Trigger:** When `applicant.status` changes to `hired` (either via drag-and-drop to Hired column, or via "Hire" button on applicant detail).

**Hire confirmation modal:**
- Message: "Hire {applicant name} for {job title}?"
- Start date (date picker, optional)
- Notes (textarea, optional)
- "Confirm Hire" button

**On confirm:**
1. Update applicant status to `hired`
2. Move applicant to "Hired" pipeline stage
3. Create Commander Contact via `commander-contacts` → `create_contact`:
   ```typescript
   {
     action: 'create_contact',
     data: {
       first_name: applicant.first_name,
       last_name: applicant.last_name,
       email: applicant.email,
       phone: applicant.phone,
       company: organizationName, // They now work for your company
       job_title: job.title,
       notes: `Hired on ${hireDate}. Applied via ${applicant.source}. Previous: ${applicant.current_title} at ${applicant.current_company}.`,
     }
   }
   ```
4. Save `commander_contact_id` on the applicant record
5. Close the job if this was the only open position (optional prompt: "Close this job listing? All other applicants will remain in their current stages.")
6. Log activity: "Hired — Commander Contact created"
7. Show success toast with link to the Commander Contact

**Mark job as filled:**
- After hiring, prompt: "Mark {job title} as filled?" (optional)
- If yes: job status → `filled`, closed_at set to now()
- Remaining active applicants stay in their stages (not auto-rejected — hiring manager decides)

### 4. Mobile-Responsive Layouts

Ensure the entire app works well on tablets and mobile devices.

**Pipeline Board (mobile):**
- Horizontal scroll with snap-to-column behavior
- Column width: min 280px
- Swipe gestures to navigate between columns
- Current column indicator (dots or stage name tabs at top)
- Applicant cards: full-width within column, stacked vertically
- Drag-and-drop still works (long press to pick up on touch devices)
- Stage tabs at the top for quick navigation: tap a stage name to scroll to that column

**Jobs List (mobile):**
- Switch from grid to single-column card stack
- Cards show: title, department, location, status badge, applicant count
- Filter bar collapses into a "Filter" button that opens a bottom sheet

**Applicant Detail (mobile):**
- Single-column layout (resume preview below info, not beside it)
- Tabs become a horizontal scrollable tab bar
- Actions become a bottom action bar (sticky)
- Resume preview: full-width, swipe to zoom on images

**Dashboard (mobile):**
- Summary cards: 2x2 grid
- Charts: full-width, stacked vertically
- Activity feed: full-width

**Global patterns:**
- Modals become bottom sheets on mobile (full-width, slide up from bottom)
- Tables become card lists on screens < 768px
- Touch targets minimum 44x44px
- No hover-only interactions (everything accessible via tap)

### 5. Empty States

Add meaningful empty states for every view in the app.

**Jobs List (no jobs):**
- Illustration or icon: briefcase with sparkle
- Title: "No jobs yet"
- Description: "Create your first job listing to start hiring."
- Action: "Create Job" button

**Pipeline Board (no applicants for this job):**
- Illustration or icon: users with magnifying glass
- Title: "No applicants yet"
- Description: "Share the job posting link to start receiving applications, or add applicants manually."
- Actions: "Copy Posting Link" button + "Add Applicant" button

**Pipeline Column (no applicants in this stage):**
- Dashed border drop zone
- Text: "Drag applicants here" (muted)

**Applicant Detail — Interviews Tab (no interviews):**
- Icon: calendar
- Text: "No interviews scheduled"
- Action: "Schedule Interview" button

**Applicant Detail — Evaluations Tab (no evaluations):**
- Icon: star
- Text: "No evaluations yet"
- Action: "Add Evaluation" button

**Dashboard (no data):**
- Summary cards show 0 values
- Charts show empty state: "Start hiring to see your metrics"
- Activity feed: "No recent activity"

**Global Applicant List (no applicants matching filters):**
- Text: "No applicants match your filters"
- Action: "Clear filters" button

### 6. waymaker.config.ts Manifest

Create the Host Schema manifest declaring which Commander tools and tables this app uses.

**File:** `waymaker.config.ts`

```typescript
import { defineConfig } from '@waymakerone/sdk'

export default defineConfig({
  app: {
    name: 'Applicant Tracker',
    slug: 'applicant-tracker',
    type: 'ex',
  },
  tables: {
    consumes: [
      'ats_jobs',
      'ats_pipeline_stages',
      'ats_applicants',
      'ats_interviews',
      'ats_evaluations',
      'ats_email_templates',
      'ats_activity_log',
    ],
  },
  storage: {
    buckets: ['resumes'],
  },
  integrations: {
    commander: {
      calendar: true,
      contacts: true,
      tasks: true,
      docs: true,
    },
  },
})
```

### 7. Deploy-Ready Configuration

Ensure the app is ready for deployment to Waymaker Host.

**Vite config:**
```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    sourcemap: true,
  },
})
```

**Environment variables:**
```env
VITE_CLERK_PUBLISHABLE_KEY=pk_live_xxx
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
```

**Build verification:**
```bash
npm run build
# Verify dist/ is created with index.html + assets
```

**Deployment:**
```bash
waymaker push
# Or via MCP: host_app_upload with files from dist/
```

---

## Acceptance Criteria

- [ ] Dashboard loads with all 4 summary metric cards (open positions, active applicants, avg time to hire, hired this month)
- [ ] Source breakdown pie chart renders correctly with all sources
- [ ] Pipeline funnel bar chart shows applicant counts per stage
- [ ] Recent activity feed shows last 20 entries across all applicants
- [ ] Jobs overview table shows per-job stats
- [ ] Dashboard cards are clickable — navigate to correct filtered views
- [ ] Public job posting page renders without authentication
- [ ] Job posting shows full job details: title, department, location, salary, description, requirements
- [ ] Application form collects all fields and uploads resume
- [ ] Submitting application creates applicant in "Applied" stage
- [ ] Success message shown after application (no redirect to main app)
- [ ] Closed/non-existent jobs show appropriate error pages
- [ ] Hiring an applicant creates a Commander Contact with correct data
- [ ] commander_contact_id saved on the applicant record
- [ ] "Mark as filled" option offered after hiring
- [ ] Pipeline board scrolls horizontally on mobile with snap behavior
- [ ] Stage tabs visible on mobile for quick column navigation
- [ ] Jobs list switches to card stack on mobile
- [ ] Applicant detail is single-column on mobile
- [ ] Dashboard cards are 2x2 grid on mobile
- [ ] Modals become bottom sheets on mobile
- [ ] All touch targets are minimum 44x44px
- [ ] Empty states present for: jobs list, pipeline board, pipeline columns, interviews tab, evaluations tab, dashboard, applicant list
- [ ] waymaker.config.ts manifest declares all tables, storage, and integrations
- [ ] App builds without errors: `npm run build` succeeds
- [ ] dist/ output is ready for deployment
