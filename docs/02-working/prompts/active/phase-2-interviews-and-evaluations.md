---
sync:
  type: doc
  layer: Applicant Tracker
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-jobs-and-pipeline"]
  started_at: null
  completed_at: null
---

# Phase 2: Interviews & Evaluations

**Goal:** Schedule interviews that sync to Commander Calendar. Collect team evaluations via scorecards with ratings and recommendations. View team consensus at a glance. Inline resume/CV viewer for reviewing candidates during interviews.

**PRD Reference:** `docs/01-planning/product-requirements/applicant-tracker-prd.md` — Phase 2

---

## What to Build

### 1. Schedule Interview Modal

A modal for scheduling an interview with an applicant. Accessible from the applicant detail page and from the pipeline board (right-click or card menu on an applicant card).

**Fields:**
- Interview type (radio: Phone, Video, On-site, Technical)
- Date (date picker, required)
- Time (time picker, required)
- Duration (dropdown: 15, 30, 45, 60, 90, 120 minutes — default 30)
- Interviewer (dropdown of org users, required — populated from Clerk org members)
- Location or meeting link (text input):
  - If Phone: phone number field
  - If Video: meeting link (Zoom, Google Meet, Teams URL)
  - If On-site: address text input
  - If Technical: meeting link + note about assessment format
- Notes (textarea, optional — prep notes for the interviewer)

**On submit:**
1. Create interview record in `ats_interviews` with status `scheduled`
2. Create Commander Calendar event via `commander-calendar-operations` → `create_event`:
   ```typescript
   {
     action: 'create_event',
     data: {
       title: `Interview: ${applicant.first_name} ${applicant.last_name} — ${job.title}`,
       start: scheduledAt,
       end: addMinutes(scheduledAt, durationMinutes),
       description: `${interviewType} interview\nApplicant: ${applicant.first_name} ${applicant.last_name}\nJob: ${job.title}\n\n${notes}`,
       attendees: [interviewer.email],
       location: locationOrLink,
     }
   }
   ```
3. Save `commander_event_id` on the interview record
4. Close modal, refresh interview list

### 2. Interview List (Applicant Detail — Interviews Tab)

Display all interviews for an applicant on their detail page, replacing the placeholder from Phase 1.

**Layout: Timeline-style list, newest at top.**

**Each interview card shows:**
- Interview type icon (phone, video, building, code)
- Date + time (formatted: "Tue, Mar 4 at 2:00 PM")
- Duration (e.g., "30 min")
- Interviewer name + avatar/initials
- Location/link (clickable if URL)
- Status badge: scheduled=blue, completed=green, cancelled=grey
- Notes preview (truncated to 2 lines)

**Actions per interview:**
- "Mark Complete" button (scheduled → completed) — opens a quick notes modal
- "Cancel" button (scheduled → cancelled) — with confirmation
- "Edit" button (scheduled only) — re-opens schedule modal in edit mode
- "Add Evaluation" button (completed interviews) — opens evaluation scorecard

**Complete Interview Modal:**
When marking an interview as completed, prompt for post-interview notes:
- Textarea: "How did the interview go?" (optional)
- These notes are saved on the interview record (separate from evaluations)

### 3. Evaluation Scorecard Form

A modal form for submitting a structured evaluation after interacting with an applicant. Accessible from the applicant detail page (Evaluations tab) and after completing an interview.

**Fields:**
- Rating (1-5 stars, required):
  - Visual: 5 clickable stars, filled/empty
  - Labels: 1=Poor, 2=Below Average, 3=Average, 4=Good, 5=Excellent
  - Hover tooltip shows the label
- Strengths (textarea, required):
  - Placeholder: "What stood out positively about this candidate?"
  - Min 10 characters to encourage thoughtful input
- Concerns (textarea, optional):
  - Placeholder: "Any concerns or areas of weakness?"
- Recommendation (radio, required):
  - Strong Yes — "Definitely hire, would be a great addition"
  - Yes — "Would recommend hiring"
  - Neutral — "Could go either way"
  - No — "Would not recommend hiring"
  - Strong No — "Definitely do not hire"
- Additional notes (textarea, optional):
  - Placeholder: "Any other observations or context?"

**On submit:**
1. Create evaluation record in `ats_evaluations`
2. Recalculate applicant's `overall_rating` as average of all evaluation ratings
3. Update the `overall_rating` on the applicant record
4. Close modal, refresh evaluations list

**Validation:**
- Rating is required (cannot submit without selecting stars)
- Strengths is required (minimum 10 characters)
- Recommendation is required

### 4. Evaluations List (Applicant Detail — Evaluations Tab)

Display all evaluations for an applicant, replacing the placeholder from Phase 1.

**Layout: Card list, newest at top.**

**Each evaluation card shows:**
- Evaluator name + avatar/initials
- Date submitted (relative: "2 days ago")
- Rating: filled stars (1-5)
- Recommendation badge: strong_yes=dark green, yes=green, neutral=grey, no=orange, strong_no=red
- Strengths text (full display)
- Concerns text (full display, muted if empty)
- Notes (collapsed by default, expand on click)

### 5. Team Evaluation Summary

A summary panel at the top of the Evaluations tab showing the team's collective assessment.

**Layout: Horizontal summary bar.**

**Shows:**
- **Average rating:** Large number (e.g., "4.2") + filled stars + "(N evaluations)"
- **Recommendation breakdown:** Mini horizontal bar chart or pill badges showing count per recommendation:
  - Strong Yes: 2 | Yes: 3 | Neutral: 1 | No: 0 | Strong No: 0
  - Color-coded to match recommendation badges
- **Quick verdict:**
  - If majority Strong Yes/Yes: "Team recommends hiring" (green text)
  - If majority No/Strong No: "Team does not recommend" (red text)
  - If mixed/neutral: "Mixed feedback — more evaluations needed" (amber text)

**Only visible when at least 2 evaluations exist.** Show "Need more evaluations for team summary" message if only 1 evaluation.

### 6. Resume/CV Viewer

Upgrade the resume preview on the applicant detail page for a better review experience during interviews.

**PDF resumes:**
- Embedded PDF viewer using `<iframe>` with Supabase Storage URL
- Page navigation if multi-page (previous/next buttons)
- Zoom controls (fit width, fit page, zoom in/out)
- Full-screen toggle (opens in a larger overlay)
- Download button

**Image resumes (JPG, PNG):**
- Display inline at full width of the preview column
- Click to zoom (lightbox overlay)
- Rotate button (some resumes are scanned at angles)
- Download button

**No resume:**
- "No resume on file" message
- Upload button → same drag-and-drop upload as the add applicant modal
- Upload updates the applicant's `resume_url`

### 7. Interviewer Assignment

When scheduling an interview, the interviewer dropdown should show org members with useful context.

**Dropdown items show:**
- User name + avatar
- Email (muted, for disambiguation)
- Role/title if available
- Number of interviews already scheduled this week (to help balance load)

**Interview count query:**
```typescript
// Count interviews per user this week
const thisWeekInterviews = await query('ats_interviews', {
  filters: {
    interviewer_id: userId,
    scheduled_at: { gte: startOfWeek, lte: endOfWeek },
    status: 'scheduled',
  },
})
```

### 8. Pipeline Card Update

Update the applicant cards on the pipeline board to reflect interview and evaluation data.

**Enhanced card shows:**
- Full name (bold)
- Current title @ Company (if available)
- Source badge
- Overall rating: filled stars (colored if evaluations exist, grey outline if none)
- Applied date (relative)
- **New:** Interview indicator — calendar icon + "Interview: Tue 2:00 PM" if next scheduled interview exists
- **New:** Evaluation count — "3 reviews" with average star display

---

## Acceptance Criteria

- [ ] Schedule interview modal opens from applicant detail and pipeline card menu
- [ ] All interview fields work: type, date, time, duration, interviewer, location/link
- [ ] Interview creates a Commander Calendar event with correct title, time, and attendees
- [ ] commander_event_id saved on the interview record
- [ ] Interview list on applicant detail shows all interviews with correct status badges
- [ ] Mark interview complete works and prompts for notes
- [ ] Cancel interview works with confirmation
- [ ] Edit interview updates the existing record (and Calendar event if applicable)
- [ ] Evaluation scorecard form validates: rating required, strengths required (10+ chars), recommendation required
- [ ] Submitting evaluation recalculates and updates applicant overall_rating
- [ ] Evaluations list shows all scorecards with full details
- [ ] Team evaluation summary shows average rating and recommendation breakdown
- [ ] Quick verdict text updates based on team majority recommendation
- [ ] PDF resume viewer works with page navigation, zoom, and full-screen
- [ ] Image resume viewer works with zoom and rotate
- [ ] Resume upload from applicant detail page (if no resume exists)
- [ ] Interviewer dropdown shows org members with interview load count
- [ ] Pipeline cards updated with interview indicator and evaluation count
- [ ] Graceful fallback if Calendar is not configured (interviews still tracked, no Calendar sync)
