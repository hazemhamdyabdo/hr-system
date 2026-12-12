# Business Requirements Document

## Jobs and Recruitment

| | |
|---|---|
| Product | HR System |
| Module | Jobs |
| Status | Draft, derived from the approved Figma model |
| Date | 28 November 2026 |
| Source | [Jobs section in Figma](https://www.figma.com/design/Gi7MgZjNDWxBJAX9H2gb6L/HR-System--?node-id=25681-15593) |
| Audience | Product, HR operations, and engineering |

This document states what the Jobs module must do so the business can open a position, collect candidates, move them through hiring, and record the outcome. Screen images in this folder are the visual reference for each requirement. Sample names, counts, and dates in those screens are illustration data, not fixed business values.

---

## 1. Purpose

HR staff need one place to publish jobs, watch how many people apply, and move each person from application to interview, offer, hire, or rejection. The Jobs module is that place. It also lets a recruiter ask the system to score a candidate against the job, while keeping the final hiring decision with a person.

## 2. Scope

**In scope**

- The jobs catalog, including active and archived jobs
- Creating, editing, publishing, archiving, restoring, and deleting a job
- The job record: summary, description, candidate board, and activity
- Adding a candidate to a job, including the CV
- Moving a candidate between hiring stages
- Scheduling an interview and sending an offer
- AI screening for one candidate and for the candidates of a job
- Empty, no-result, and error states of the jobs list

**Out of scope for this document**

The rest of the workspace shown in the navigation: Candidates, Interviews, Saved reports, Scheduled reports, Onboarding, Offboarding, Employees, Assets, Documents, HR Letters, Disciplinary, Departments, Salary scale, User reports, and Users. Those modules may supply lookup data (departments, interviewers, users) but their own requirements are not defined here.

## 3. Users

| User | What they do in Jobs |
|---|---|
| Recruiter / HR user | Creates and maintains jobs, adds candidates, moves them through stages, schedules interviews, sends offers, and reads AI scores |
| Hiring collaborator | Can be selected as an interviewer and copied on an offer |
| Candidate | Does not use this screen. Their name, contact details, and CV are entered by HR or arrive from an application |

The signed-in user is shown in the workspace (example: Olivia Rhye). Every create, edit, stage change, interview, offer, and AI run should be attributable to that user in Recent Activity.

## 4. Business outcome

A job is successful in this module when:

1. It is published with enough detail for a candidate to understand the role.
2. Applications are visible on a board, grouped by hiring stage.
3. A recruiter can advance, pause, or reject a person without leaving the job.
4. Interviews and offers are recorded against the candidate and the job.
5. An AI score can inform the decision, and the screen states that a person still decides.

## 5. How the work flows

```text
Create job (draft or publish)
        │
        ▼
Active jobs list ──archive──► Archived list ──unarchive──► Active
        │
        ▼
Job details
   ├── Description
   ├── Candidates board
   │      ├── Add candidate + CV
   │      ├── Run AI score
   │      ├── Move to stage
   │      ├── Schedule interview
   │      ├── Send offer
   │      └── Reject / return to interview / delete CV
   └── Recent activity
```

## 6. Jobs catalog

The catalog is the home of the module. Breadcrumb: Dashboard → Jobs.

![All jobs, with the actions menu open](screenshots/01-jobs-list-menu.png)

### 6.1 What the user sees

- Page title **All Jobs**, with a short description: manage, track, and monitor job positions and their recruitment progress.
- Two lists: **Active** and **Archived**, each with a count.
- A primary action, **Add New Job**, in the page header.
- Filters: **Status**, **Department**, and a date range.
- One card per job.

### 6.2 Job card

Each card shows:

| Information | Example on the design |
|---|---|
| Department mark | UXUI, FEnd, BEnd |
| Title and department | UX/UI Designer · Product Design Department |
| Short description | One or two lines |
| Employment type | Full Time |
| Workplace | Remote |
| Experience | 5–6 Years |
| Delivery signal | 54 Delivered, Last 48 Hours |
| Candidate count | 5 Candidates, From the application |
| Age | 15 Posted Days ago |
| Status | Active, Pushed, or Archived |

**Delivered** means how many applications arrived in the recent window shown on the card (the design uses the last 48 hours). **Posted days ago** is the age of the job since it was published.

### 6.3 Status on the card

The status control on the card is a menu, not a separate screen. Statuses shown:

| Status | Meaning for the business |
|---|---|
| Active | The job is open and appears on the Active list |
| Pushed | The job has been pushed onward (for example to a board or channel). The exact destination is not defined on this screen and is an open point |
| Archived | The job is closed out of the active list and appears on the Archived list |
| Closed | Shown on a job header in the candidate board. Treated as no longer accepting the normal active workflow |

### 6.4 Card actions

On an active or pushed job, the overflow menu is:

- Edit Job
- Archive
- Add Candidate
- Delete Job

![Archived jobs, with restore in the menu](screenshots/02-jobs-list.png)

On an archived job, **Archive** is replaced by **Un Archive**. Edit, Add Candidate, and Delete Job stay available.

### 6.5 Filters and search

- **Status** limits the cards to one job status.
- **Department** limits the cards to one department.
- The date range limits the cards to jobs posted in that period. The design shows a range such as 15 May – 25 June, 2024.
- The page-header search and the sidebar search both look for jobs. A search with no match uses the no-results state in section 11.

### 6.6 Requirements

| ID | Requirement |
|---|---|
| JOB-LIST-01 | The system shall list jobs in Active and Archived, and show the count of each. |
| JOB-LIST-02 | The system shall show, on each card, title, department, short description, employment type, workplace, experience, recent delivery count, candidate count, posted age, and status. |
| JOB-LIST-03 | The user shall be able to filter by status, department, and posted-date range, and to search by text. |
| JOB-LIST-04 | From a card, the user shall be able to edit the job, archive or unarchive it, add a candidate, or delete it. |
| JOB-LIST-05 | Changing status on the card shall move the job between Active and Archived when the new status is Archived or when an archived job is unarchived. |
| JOB-LIST-06 | Opening a card shall open Job Details. |

## 7. Create a job

Breadcrumb: Dashboard → Jobs → Add New Jobs.

![Create New Job](screenshots/03-create-job.png)

The page explains that the user is adding a position, defining requirements, and starting candidate management.

Header actions: close (leave without saving), **Save Draft**, and **Publish Job**.

### 7.1 Basic information

| Field | Required | Notes |
|---|---|---|
| Job Title | Yes | Free text |
| Department | Yes | Chosen from departments |
| Location | Yes | Free text, for example a city |
| Employment Type | Yes | Examples in the model: Full-time |
| Workplace Type | Yes | Examples: Remote. The job view labels this Work Approach |
| Number of Openings | Yes | Stepper, starts at 1. The job view labels this Number of seats |
| Salary Range | No | Currency plus an amount or range |
| Application Deadline | Yes | Date |

### 7.2 Job description

| Field | Required |
|---|---|
| Short Description | Yes |
| Full Job Description | Yes |
| Responsibilities | Yes |
| Requirements | Yes |

### 7.3 Skills and experience

| Field | Required | Notes |
|---|---|---|
| Required Skills | Yes | Multi-select |
| Preferred Skills | Yes | Multi-select |
| Years of Experience | Yes | Free text, for example "5 years" |
| Seniority Level | Yes | For example Senior |

### 7.4 Requirements

| ID | Requirement |
|---|---|
| JOB-CREATE-01 | The user shall create a job with the fields in this section. Fields marked required shall block publish until they are filled. |
| JOB-CREATE-02 | **Save Draft** shall store the job without making it active. A draft is not shown as an open position. |
| JOB-CREATE-03 | **Publish Job** shall validate required fields and then place the job on the Active list. |
| JOB-CREATE-04 | Close shall leave the form. If there are unsaved changes, the user must be able to abandon them only after a confirmation. The confirmation itself is not drawn and is an open point. |
| JOB-CREATE-05 | Department, employment type, workplace type, skills, and seniority shall come from maintained lists, not from free typing, except where the field is explicitly free text. |

## 8. Edit a job

Breadcrumb: Dashboard → Jobs → Edit Job.

![Edit Job, filled](screenshots/04-edit-job.png)

The form is the same as create, with the current values filled in. Header actions are **Cancel** and **Save**. There is no second publish button; saving an already published job updates it in place.

| ID | Requirement |
|---|---|
| JOB-EDIT-01 | Edit shall open the same sections as create, prefilled with the current job. |
| JOB-EDIT-02 | Save shall persist the changes and return the user to the job context they came from. |
| JOB-EDIT-03 | Cancel shall discard unsaved edits and return without changing the job. |
| JOB-EDIT-04 | The user shall reach edit from the jobs list menu and from **Edit Job** on Job Details. |

## 9. Job details

Breadcrumb: Dashboard → Jobs → Job Details.

The header of every job-details screen shows the job identity, a status control, four metrics, and a facts strip. Actions in the top bar are **Edit Job** and **AI Screen Candidates**.

![Job description tab](screenshots/05-job-description.png)

### 9.1 Metrics

| Metric | Meaning |
|---|---|
| All Applications | Everyone who has applied or been added to this job |
| Shortlisted | Candidates the team has chosen to take forward |
| Interviews | Candidates with an interview on this job |
| Status Queue | Candidates waiting on a status change. The design spells this "Status Que"; the product should use "Status Queue" |

### 9.2 Facts

Location, Work Approach, Employment type, Experience, Number of seats, Department, Salary, Posted on.

One candidate-board variant swaps **Posted on** for **Education** (Bachelor's in Design). Education belongs to a candidate, not to the job. The job facts strip shall keep Posted on. Education is shown on the candidate AI panel only.

### 9.3 Tabs

| Tab | Purpose |
|---|---|
| Job Description | About, key responsibilities, skills, preferred qualifications |
| Candidates | Hiring board |
| Recent Activity | Timeline of what happened on the job |

Long description text collapses behind **see more**.

### 9.4 Requirements

| ID | Requirement |
|---|---|
| JOB-DETAIL-01 | Job Details shall show identity, status, the four metrics, and the facts strip on every tab. |
| JOB-DETAIL-02 | The description tab shall show about, responsibilities, skill tags, and preferred qualifications, with long text expandable. |
| JOB-DETAIL-03 | **AI Screen Candidates** shall run screening for the candidates of this job and record the run in Recent Activity. |
| JOB-DETAIL-04 | Metrics shall update when candidates are added, shortlisted, interviewed, or moved. |

## 10. Candidates board

![Candidates on the four-stage board](screenshots/06-applicants-board.png)

The board is a set of columns. Each column is a hiring stage, with a count and a column menu. A control at the end of the column header lets the user add a stage, so the pipeline is not a single fixed list.

Two layouts are drawn:

| Layout | Stages shown |
|---|---|
| Compact | Application, Interview, Hired, Rejected |
| Extended | Application, Interview, Offer, Applied, Rejected |

![Extended pipeline, scrolled](screenshots/07-candidates-extended-pipeline.png)

The fourth extended column is labeled **Applied**. That name conflicts with Application, which is the entry stage. Treat the column as a configurable stage and confirm the intended label before build (see open points).

Above the board: an **AI Score** sort or filter, and **Add Candidate**.

### 10.1 Candidate card

A card shows photo, name, candidate number, match score, current stage chip when relevant, applied-jobs label, role, employment and workplace, years of experience, salary expectation, and how long ago they applied.

Score presentation:

| Band | Shown as |
|---|---|
| Low | Red, for example 20% |
| Mid | Blue, for example 60% |
| High | Green, for example 90% or 95% |

### 10.2 What the user can do from a card

| Current stage | Primary action | Overflow menu |
|---|---|---|
| Application | Schedule Interview | Move to Stage, Run AI score, Delete CV |
| Interview | Send Offer | Card menu |
| Hired | None drawn as a primary button | Card menu |
| Rejected | Return to interview | Card menu |

**Delete CV** removes the candidate's CV from this application. It is not the same as deleting the job. A confirmation is not drawn; see open points.

**Return to interview** moves a rejected candidate back to the Interview stage.

### 10.3 Requirements

| ID | Requirement |
|---|---|
| JOB-BOARD-01 | Candidates of a job shall be grouped into stage columns, each with a count. |
| JOB-BOARD-02 | The user shall be able to add a stage. Existing stages shall remain configurable rather than hard-coded only to the sample columns. |
| JOB-BOARD-03 | The default stages shall include Application, Interview, Offer, Hired, and Rejected. The extra "Applied" label shall not ship until the open point is resolved. |
| JOB-BOARD-04 | Each card shall show identity, score, role, work arrangement, experience, salary expectation, and applied time. |
| JOB-BOARD-05 | Stage-specific actions shall match the table above. |
| JOB-BOARD-06 | The user shall be able to sort or filter the board by AI score. |
| JOB-BOARD-07 | Returning a rejected candidate to interview shall place them in the Interview column and write an activity entry. |

## 11. Add a candidate

Opened from **Add Candidate** on a job card or **Add Candidate** on the board. The board stays visible behind a dimmed overlay.

![Add New Candidate](screenshots/08-add-candidate.png)

| Field | Required | Notes |
|---|---|---|
| Name | Yes | |
| Email | Yes | The empty field's hint currently says "Enter Name"; the hint shall say to enter an email |
| Phone number | No | Country code plus number |
| Notes | No | |
| CV | Yes | PDF or DOCX, maximum 20 MB. Drag and drop or click to upload |

![CV upload in progress, completed, and failed](screenshots/11-add-candidate-files.png)

Upload states:

| State | What the user sees |
|---|---|
| Uploading | File name, size transferred, progress, percent, remove |
| Completed | Same, marked completed at 100% |
| Failed | Marked failed, with **Try again** and remove |

Actions: **Cancel** and **Save Candidate**.

| ID | Requirement |
|---|---|
| JOB-CAND-01 | The user shall add a candidate to the current job with name, email, optional phone and notes, and a CV. |
| JOB-CAND-02 | The system shall accept only PDF and DOCX up to 20 MB. |
| JOB-CAND-03 | The user shall see upload progress, success, and failure, and shall be able to remove a file or retry a failed upload. |
| JOB-CAND-04 | Save Candidate shall be available only when required fields are valid and the CV has finished uploading. |
| JOB-CAND-05 | A saved candidate shall appear in the Application column of this job, and the All Applications metric shall increase. |
| JOB-CAND-06 | Cancel and the close control shall dismiss the panel without creating the candidate. |

## 12. Move to a stage

![Choose the new stage](screenshots/13-move-to-stage.png)

![New stage set to Interview](screenshots/14-move-to-stage-filled.png)

The panel title is **Move to Stage**. Copy: move the candidate to the next stage and keep their journey up to date.

| Field | Required | Notes |
|---|---|---|
| Current Stage | Yes, read-only | For example Application Stage |
| New Stage | Yes | Chosen from the job's stages |
| Reason for Change | No | Free text |

When the new stage needs an interview, the same panel collects the interview:

![Move to stage, with interview details](screenshots/12-confirm-move-stage.png)

Extra fields in that case: Email to, Interview Type, Interview Date, Interview Time, Duration, Interviewer(s), Location / Meeting Link, Notes. Location / Meeting Link is required on this path.

Actions: **Cancel** and **Move to**.

| ID | Requirement |
|---|---|
| JOB-MOVE-01 | The user shall move a candidate from the current stage to another stage of the same job. |
| JOB-MOVE-02 | Current stage shall be shown and not editable. New stage shall be required. |
| JOB-MOVE-03 | A reason may be entered and shall be stored on the activity entry. |
| JOB-MOVE-04 | Choosing a stage that schedules an interview shall require the interview fields, including a location or meeting link, before the move is saved. |
| JOB-MOVE-05 | On success the card shall leave the old column and appear in the new one, and both column counts shall update. |

## 13. Schedule an interview

![Schedule Interview](screenshots/09-schedule-interview.png)

Opened from **Schedule Interview** on an application card. Copy: plan the interview by date, time, and details.

| Field | Required |
|---|---|
| Email to | Yes |
| Interview Type | Yes |
| Interview Date | Yes |
| Interview Time | Yes |
| Duration | Yes |
| Interviewer(s) | Yes |
| Notes | No |

Actions: **Cancel** and **Schedule Interview**.

This panel does not show Location / Meeting Link. The move-to-interview panel does. Both paths shall collect a location or meeting link so an interview is never saved without a place to attend. That alignment is a requirement, not an extra feature.

| ID | Requirement |
|---|---|
| JOB-INT-01 | The user shall schedule an interview for a candidate on this job. |
| JOB-INT-02 | Email, type, date, time, duration, interviewers, and location or meeting link shall be required. |
| JOB-INT-03 | Saving shall move the candidate to the Interview column if they are not already there, increase the Interviews metric, and add an activity entry. |
| JOB-INT-04 | The selected interviewers shall be users of the HR system. |

## 14. Send an offer

![Send Offer](screenshots/10-send-offer.png)

Opened from **Send Offer** on an interview card. Copy: review and send an official offer with the proposed employment details.

| Field | Required | Notes |
|---|---|---|
| Subject | Yes | Prefilled, for example "Job Offer – UI/UX Designer" |
| Email to | Yes | Candidate |
| Email CC | Yes | The design marks it required |
| Employment Type | Yes | |
| Salary Amount | No | Currency plus amount |
| Start Date | Yes | |
| Offer Expiry Date | Yes | Must be after the start date is an assumed rule; confirm in open points |
| Notes | No | |
| Attachments | Yes | The offer document |

Actions: **Cancel** and **Send Offer**. The attachment control sits at the bottom of the panel and must remain reachable when the form is scrolled.

| ID | Requirement |
|---|---|
| JOB-OFFER-01 | The user shall send an offer email to the candidate with the fields above. |
| JOB-OFFER-02 | Subject shall default to "Job Offer – {job title}" and remain editable. |
| JOB-OFFER-03 | At least one attachment shall be required before send. |
| JOB-OFFER-04 | A sent offer shall place the candidate in the Offer stage and write an activity entry. |
| JOB-OFFER-05 | The system shall not send when the expiry date is before the start date, once that rule is confirmed. |

## 15. AI score

![Run AI score for one candidate](screenshots/19-ai-score.png)

Opened from **Run AI score** on a candidate card. Copy: analyze the candidate with AI and generate a compatibility score from the job requirements.

The panel shows:

- Candidate identity, match percent, and stage (example: Hired)
- Profile: location, experience, education, department, phone, email, applied date, salary
- **AI Screening Analysis**
  - Match Score
  - Experience score
  - Skills score
- **Strengths**, as bullet points
- **Potential Gaps**, as bullet points
- **AI Recommendation**, for example Highly Recommended
- A warning that the recommendation is generated by AI and the final hiring decision belongs to a human reviewer

| ID | Requirement |
|---|---|
| JOB-AI-01 | The user shall run an AI score for one candidate from the card menu. |
| JOB-AI-02 | The result shall show match, experience, and skills scores, strengths, gaps, and a recommendation. |
| JOB-AI-03 | The panel shall always state that a human makes the hiring decision. |
| JOB-AI-04 | **AI Screen Candidates** on the job shall score the job's candidates in one action and record "AI screening completed" in Recent Activity, including how many people were scored. |
| JOB-AI-05 | The match percent on the candidate card shall update from the latest successful score. |
| JOB-AI-06 | AI output is advisory. It shall not by itself move a candidate to Hired, Rejected, or any other stage. |

## 16. Recent activity

![Recent activity](screenshots/15-recent-activity.png)

A numbered timeline, newest or in the order the design shows, each line with a description and a relative time.

Examples drawn on the screen:

1. Sarah Johnson applied for this position — 2 hours ago
2. AI screening completed for 5 candidates — 5 hours ago
3. Interview scheduled with Michael Chen — 1 day ago

| ID | Requirement |
|---|---|
| JOB-ACT-01 | The job shall keep an activity timeline visible on the Recent Activity tab. |
| JOB-ACT-02 | The timeline shall include applications, candidate adds, stage moves, interviews, offers, archives, edits that change hiring terms, and AI screening runs. |
| JOB-ACT-03 | Each entry shall include what happened, who it concerns, and when. |

## 17. Empty, no-result, and error states

These replace the card list. Filters and tabs stay in place.

![No jobs, with a way to add one](screenshots/16-empty-jobs.png)

| State | Title | Action | When |
|---|---|---|---|
| No jobs yet | No Jobs found | **Add New Job** | The selected list has no jobs and the user did not search |
| No search match | No Jobs found | **Clear Search** | A search or filter returned nothing |
| Failed to load | Error | **Reload** | The list could not be loaded |

![Search with no match](screenshots/17-empty-search.png)

![List failed to load](screenshots/18-jobs-error.png)

The no-jobs illustration is a briefcase. The no-match illustration is a magnifying glass. The error illustration is a monitor. The sentences under the no-jobs and error states currently repeat the search-miss sentence ("Your search … did not match"). Those two sentences shall be rewritten: the empty list should invite the user to add a job, and the error should say the list could not be loaded.

| ID | Requirement |
|---|---|
| JOB-EMPTY-01 | An empty Active or Archived list, with no search applied, shall offer Add New Job. |
| JOB-EMPTY-02 | A search or filter with no rows shall offer Clear Search, which clears the search and shows the unfiltered list. |
| JOB-EMPTY-03 | A failed load shall offer Reload and shall not be presented as an empty catalog. |

## 18. Archive, restore, and delete

| ID | Requirement |
|---|---|
| JOB-LIFE-01 | Archive shall remove the job from Active, place it on Archived, and set status to Archived. |
| JOB-LIFE-02 | Unarchive shall return the job to Active. |
| JOB-LIFE-03 | Delete Job shall remove the job. The design does not show a confirm dialog; deletion of a job that still has candidates shall require confirmation and shall state what happens to those candidates. |
| JOB-LIFE-04 | An archived job shall still open, and the user shall still be able to edit it, add a candidate, or delete it, as the archived menu shows. |

## 19. Information the module must keep

**Job:** title, department, location, employment type, workplace type, openings, salary range and currency, application deadline, short description, full description, responsibilities, requirements, required skills, preferred skills, years of experience, seniority, status (draft, active, pushed, archived, closed), published date, created by, updated by.

**Candidate on a job:** name, email, phone, notes, CV file, current stage, match score, experience score, skills score, strengths, gaps, recommendation, applied date, salary expectation, education, source job title shown on the card.

**Interview:** email, type, date, time, duration, interviewers, location or meeting link, notes, related candidate and job.

**Offer:** subject, to, cc, employment type, salary, currency, start date, expiry date, notes, attachments, sent time.

**Activity:** job, actor, event type, description, time.

## 20. Business rules

1. A job cannot be published until every required create-field is filled.
2. A candidate cannot be saved on a job without a completed CV.
3. A candidate sits in exactly one stage of a job at a time.
4. Moving into an interview stage creates the interview record in the same action.
5. An offer is an email plus files, not only a stage change.
6. AI never moves a stage by itself.
7. Archive hides a job from the active catalog. It does not delete candidates.
8. Column counts and the four job metrics are calculated, not typed.

## 21. Screen index

| File | Screen |
|---|---|
| `screenshots/01-jobs-list-menu.png` | Active jobs and the card menu |
| `screenshots/02-jobs-list.png` | Archived jobs and Un Archive |
| `screenshots/03-create-job.png` | Create New Job |
| `screenshots/04-edit-job.png` | Edit Job |
| `screenshots/05-job-description.png` | Job Details, description tab |
| `screenshots/06-applicants-board.png` | Candidates, four stages, card menu |
| `screenshots/07-candidates-extended-pipeline.png` | Candidates, five stages |
| `screenshots/08-add-candidate.png` | Add New Candidate |
| `screenshots/09-schedule-interview.png` | Schedule Interview |
| `screenshots/10-send-offer.png` | Send Offer |
| `screenshots/11-add-candidate-files.png` | CV upload states |
| `screenshots/12-confirm-move-stage.png` | Move to stage with interview details |
| `screenshots/13-move-to-stage.png` | Move to stage, empty |
| `screenshots/14-move-to-stage-filled.png` | Move to stage, Interview chosen |
| `screenshots/15-recent-activity.png` | Recent Activity |
| `screenshots/16-empty-jobs.png` | No jobs |
| `screenshots/17-empty-search.png` | No search results |
| `screenshots/18-jobs-error.png` | List error |
| `screenshots/19-ai-score.png` | Run AI score |

## 22. Open points

These are visible in the model and need a business answer before build, because the screens disagree or stay silent.

1. **Pushed.** The list uses this status and does not say where the job is pushed.
2. **Closed versus Archived.** Both appear. Confirm whether Closed is a separate end state or another label for Archived.
3. **Stage named Applied** on the five-column board. Confirm the real name, likely a custom stage rather than a second "applied" step.
4. **Shortlisted.** It is a metric, not a column. Confirm whether shortlisted is a stage, a flag, or a count of people past Application.
5. **Status Queue.** Confirm which candidates are counted.
6. **Delete Job and Delete CV.** No confirmation screen is drawn. Confirm the warning text and whether candidates survive a job delete.
7. **Drafts.** Save Draft exists, and the catalog only shows Active and Archived. Confirm where drafts are listed.
8. **Offer expiry.** Confirm that expiry must be on or after the start date, and what happens when an offer expires.
9. **Email CC required.** Confirm that an offer cannot be sent without a CC.
10. **Empty-state copy.** Replace the reused search sentence on the empty catalog and on the error state.
11. **Add Candidate email hint** currently says "Enter Name".
12. **Education on the job facts strip** in one frame. Keep education on the candidate, not on the job.

## 23. Acceptance

The module is fit for use when a recruiter can:

1. Publish a job, find it on Active, and open it.
2. Save a draft and not see it as an open job.
3. Edit, archive, unarchive, and delete a job, with delete confirmed.
4. Add a candidate with a CV and see them on Application.
5. Schedule an interview, send an offer, reject, and return a person to interview, and see the board and metrics follow.
6. Run an AI score for one person and for the job, read strengths and gaps, and see the human-decision warning.
7. Read the activity timeline for those events.
8. See the correct empty, no-result, and error states.
