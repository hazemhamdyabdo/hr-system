# Business Requirements Document

## HR System

| | |
|---|---|
| Product | HR System |
| Status | Draft v2. v1 was taken from the full Figma file; v2 adds the modules agreed in product discovery |
| Date | 12 December 2026 (v1: 28 November 2026) |
| Reference market | Egypt. Reference customer: a car rental company with about 200 employees |
| Source | [HR System Figma file](https://www.figma.com/design/Gi7MgZjNDWxBJAX9H2gb6L/HR-System--) |
| Product pages | UI design, Employees Module / UI Design |
| Audience | Product, HR operations, and engineering |

This document covers the business model drawn across the file. The Jobs module already has a field-level chapter in [BRD-Jobs.md](jobs/BRD-Jobs.md). This document places Jobs in the whole system and specifies every other designed module.

Screens in `docs/brd/screenshots/` and `docs/brd/jobs/screenshots/` are the visual reference. Names, counts, and dates on those screens are sample data.

Pages that are not part of the business model, and are excluded here: Foundations, Base Components, Application Components, Application Examples, inspiration, Draft, and the component board named Com.

### What changed in v2

v1 described what the Figma file draws. Product discovery found that the drawn modules cover recruitment and the employee record well, but leave out several core HR modules, Egyptian labour-law rules, and the needs of a workforce that does not sit at a desk. v2 adds them:

- Core HR modules not drawn yet: Leave, Attendance and Shifts, Payroll, Contracts, Employee Requests, Loans and Advances, Performance, Training, and Reports (sections 23 to 30, and 33).
- Egyptian labour compliance built into the rules (section 22).
- One-line AI summaries on the main screens and in the employee app, in place of reading many charts (section 33.1).
- Automation workflows, gamification (points and rewards), scheduled reports, and HR email triage (section 33.2).
- Requirements for a car rental business: geofenced attendance at the garage, 24/7 shifts, driver licence and drug-test tracking, traffic fines and damage, counter commissions, seasonal staff, branches, and a mobile app (sections 24, 25, 26, 31, 32, 33).

v2 sections describe requirements. First designs for the new identity, the main v2 web screens, and the employee mobile app (English and Arabic) are in `docs/design/` (see its README). The system stays generic: Egypt and car rental are the first configuration, not hard-coded logic. Every legal number in section 22 shall be a setting with an effective date, so the system can follow later changes in the law and serve other countries.

The product scope is the people and the work they are accountable for. Bookings, pricing, vehicle maintenance planning, and delivery tracking are operations and are out of scope.

## 1. What the system is for

HR System is the workspace where a company hires people, keeps their employment record, and runs the work that follows employment: onboarding, documents, assets, letters, pay grades, discipline, suspension, tasks, and exit.

One signed-in user works inside one workspace. The sample user is Olivia Rhye. The sidebar is the map of the product:

| Area | Designed |
|---|---|
| Overview | Yes |
| Jobs | Yes. See the Jobs chapter |
| Candidates | Yes |
| Interviews | Yes |
| AI Screening | Yes, as its own flow |
| Onboarding | Yes |
| Offboarding | Yes |
| Employees | Yes |
| Assets | Yes |
| Documents | Yes |
| HR Letters | Yes |
| Disciplinary | Yes |
| Suspending Employees | Yes |
| Tasks | Yes |
| Departments / Hierarchy | Yes |
| Salary scale / Grades | Yes |
| Roles and permissions | Yes |
| Saved reports | Named in the menu, no screens |
| Scheduled reports | Named in the menu, no screens |
| User reports | Named in the menu, no screens |
| Users | Named in the menu, no screens |
| Leave | Added in v2, not designed |
| Attendance and Shifts | Added in v2, not designed (today only a profile tab) |
| Payroll | Added in v2, not designed (today only a profile tab) |
| Contracts | Added in v2, not designed |
| Loans and Advances | Added in v2, not designed |
| Employee Requests | Added in v2, not designed |
| Performance | Added in v2, not designed |
| Training and Certifications | Added in v2, not designed |
| Driver Compliance | Added in v2, not designed |
| Fines and Damage | Added in v2, not designed |
| Branches | Added in v2, not designed |

### 1.1 The workforce the system must serve

The reference customer has three groups of people. Most of the HR load comes from the second and third.

| Group | Examples | How they work |
|---|---|---|
| Office | HR, finance, sales, reservations | At a desk, during office hours |
| Field | Chauffeurs, transfer drivers | From the garage, on the road, in shifts, mostly by phone |
| Branch and garage | Counter agents, airport staff, washers, technicians | At a branch or garage, often 24/7, mostly by phone |

## 2. Who uses it

| Role drawn in the design | What they are for |
|---|---|
| HR Admin | Full access to manage the system |
| HR Officer | Day-to-day HR work |
| HR Manager | A team, with view and management of that team |
| Employee | Self-service access to their own record |
| Legal Reviewer | Final documents and cases that need a legal review |
| Payroll User | Pay and settlement data, often read-only |

A role is a name, a description, an active flag, and a permission grid. The grid is split by area: Employee, Documents, Assets, and Payroll Data. Inside each area the actions are View, Create, Edit, Delete, Approve, and Export.

![Roles](screenshots/roles/01-list.png)

![Add a role](screenshots/roles/02-add-role.png)

| ID | Requirement |
|---|---|
| SYS-ROLE-01 | An administrator shall create, view, edit, and delete roles. |
| SYS-ROLE-02 | Each role shall be active or inactive. An inactive role shall not grant access. |
| SYS-ROLE-03 | Permissions shall be stored per area and per action, as drawn. |
| SYS-ROLE-04 | The role list shall show how many users hold the role and when it was last updated. |
| SYS-ROLE-05 | v2: each permission shall also have a data scope: Own record, My team, My branch, or All. The drawn grid cannot express "a team" for HR Manager or "own record" for Employee without it. |
| SYS-ROLE-06 | v2: the permission areas shall cover every module, not only Employee, Documents, Assets, and Payroll Data. Add at least Recruitment, Leave, Attendance, Discipline, Letters, Loans, Performance, and Reports. |
| SYS-ROLE-07 | v2: add a Branch Manager role: approves leave, shifts, and requests for the people in their branch. |

## 3. Shared behavior

These rules apply to every list in the file unless a module says otherwise.

| ID | Requirement |
|---|---|
| SYS-01 | Every list shall search, filter, paginate, and choose a page size. |
| SYS-02 | Lists that show Export shall download the current filtered rows. |
| SYS-03 | A row menu shall contain only the actions drawn for that module. |
| SYS-04 | Create and edit forms shall validate required fields before save. |
| SYS-05 | Where Save as Draft is drawn, the draft shall be stored and shall not count as a completed record. |
| SYS-06 | File upload shall accept PDF and DOCX up to 20 MB, show progress, allow remove, and block save while an upload is still running. Image types are additionally allowed for employee documents, as the documents list shows JPG and PNG. |
| SYS-07 | Empty catalogs, searches with no rows, and failed loads shall be distinct. The Jobs chapter shows all three. The employee modules draw empty and no-result states for assets, documents, letters, discipline, suspension, tasks, and grades. |
| SYS-08 | Destructive actions (delete, deactivate, cancel a journey, reject a case) shall ask the user to confirm. Several menus do not yet draw the confirm dialog. That dialog is required. |
| SYS-09 | v2: the product shall support Arabic and English, with right-to-left layout for Arabic, on web and mobile. |
| SYS-10 | v2: employees shall have a mobile app for self-service (section 27). Field and branch staff shall never need a desktop. |
| SYS-11 | v2: requests (leave, loans, shift swaps, letters, data changes) shall go through a configurable approval chain: direct manager, branch manager, HR, finance. |
| SYS-12 | v2: every create, change, approval, and deduction shall be written to an audit log with user, time, and old and new values. |
| SYS-13 | v2: the system shall notify by in-app message, push, and email for approvals, expiries, and reminders. |
| SYS-14 | v2: currency, labour-law values, leave types, and the work week shall be settings. The first configuration is Egypt and EGP. |

## 4. How a person moves through the system

```text
Job published
    → Candidate applied or added
    → AI score and hiring stages
    → Interview and feedback
    → Hire / Reject / Hold
    → Employee record created
    → Onboarding (tasks, documents, assets)
    → Active employment
         documents, letters, assets, grades, tasks, discipline, suspension
    → Offboarding (clearance, settlement)
    → Inactive
```

Hiring someone is the handoff from recruitment to the employee record. Reject and Hold stay in recruitment. A hired candidate must be able to become an employee without retyping the name, email, phone, and role already captured on the application.

## 5. Overview

![Workforce overview](screenshots/overview/01-dashboard.png)

The home page is a live picture of the workforce.

| Block | What it tells HR |
|---|---|
| Employees | Current headcount |
| Expiring Documents | Documents near their expiry date |
| New Employees | People who recently joined |
| Pending Actions | Work waiting on HR |
| Employees Headcount | Headcount across the year, with the count on a chosen date |
| Schedule Meetings | Meetings on a selected day |
| Recent Activity | Hires, uploads, contract reviews |
| Recent Added Employees | Newest people, with employee number and department |
| Tasks | Share of tasks completed |

| ID | Requirement |
|---|---|
| OV-01 | Overview shall calculate the four headline numbers from live records. |
| OV-02 | The headcount chart shall cover the current year and show the value for the date the user points at. |
| OV-03 | Meetings, activity, new employees, and task completion shall be the same records used in Interviews, Employees, Documents, and Tasks. |
| OV-04 | Add Employee on this page shall open the same create flow as the Employees list. |
| OV-05 | Export shall export the overview figures for the current period. |

## 6. Jobs

Jobs is where a position is published and where applicants are moved until a hiring decision. The full rules, fields, and screens are in [BRD-Jobs.md](jobs/BRD-Jobs.md).

In short, the module shall:

- List active and archived jobs, and let HR create, draft, publish, edit, archive, restore, and delete a job.
- Show each job’s description, facts, and metrics.
- Run a candidate board with the stages Application, Interview, Offer, Hired, and Rejected.
- Add a candidate with a CV, schedule an interview, send an offer, move stages, and score a person with AI without letting AI change the stage by itself.

Screens: `docs/brd/jobs/screenshots/`.

## 7. Candidates

![All candidates](screenshots/candidates/01-list.png)

This is the cross-job list. The job board is the pipeline for one job. This list is every person the company is considering.

Columns: name, email, phone, job, experience, AI score, status.

Filters: status, department. Actions: export, add candidate, and a row menu.

| ID | Requirement |
|---|---|
| CAN-01 | The list shall include every candidate on every job, one row per candidate-job application. |
| CAN-02 | Status shall be the candidate’s current hiring stage. |
| CAN-03 | AI score shall be the latest score from Jobs or from AI Screening. |
| CAN-04 | Add Candidate shall create a person and attach them to a job. The job-level form in the Jobs chapter is the same capture. |
| CAN-05 | Opening a row shall open Application Details. |

## 8. Application details and the hiring decision

![Application, hiring stages](screenshots/application/01-details.png)

A candidate file has a header (photo, name, number, score, stage) and these tabs:

| Tab | What it holds |
|---|---|
| Hiring Stages | Screening, Application, Interview, Hired, Rejected, each with a progress value and the people involved |
| Personal Information | Address, birth date, portfolio, university, graduation year, current salary, expected salary, social links |
| Resume / CV | Skills, tools, specialities |
| Application Form | The submitted application and attachments |
| AI Screening | Match analysis, strengths, and gaps |

The header action is Make Decision (the design spells the button "Mack Decision"; the product shall say Make Decision).

![Make hiring decision](screenshots/application/02-hiring-decision.png)

| Decision | Effect |
|---|---|
| Hire Candidate | Moves the person to Hired and starts the path into an employee record |
| Reject Candidate | Closes the application for this job |
| Put on Hold | Keeps the person for later, with no final decision |

A reason is required.

| ID | Requirement |
|---|---|
| APP-01 | Application Details shall show the five tabs above for one candidate on one job. |
| APP-02 | Make Decision shall require one of Hire, Reject, or Hold, plus a reason. |
| APP-03 | Hire shall set the stage to Hired and shall offer creation of the employee record from the application. |
| APP-04 | Reject shall set the stage to Rejected and shall stop further interview and offer actions for that application. |
| APP-05 | Hold shall leave the person in the pipeline, marked on hold, and shall not create an employee. |
| APP-06 | Export on this page shall export the application file. |

## 9. Interviews

![Interview calendar](screenshots/interviews/01-list.png)

Interviews are scheduled from a job and also managed on their own calendar.

Counts: Upcoming, Pending Feedback, Completed, Cancelled.

Each card shows the candidate, the role, time, date, participants, and a status of Scheduled, Pending Feedback, or Completed. Actions are Join Now, Add Feedback, Edit meeting, and Cancel meeting. The user can also schedule an interview from this page and filter by status.

Join Now opens the meeting room. The room shows the candidate and the other participants, and ends in a feedback panel.

![Interview rating](screenshots/interviews/02-feedback.png)

Feedback is a written summary plus five scores out of 5:

- Overall
- Technical skills
- Communication
- Culture fit
- Problem solving

| ID | Requirement |
|---|---|
| INT-01 | The calendar shall list interviews by day and by status. |
| INT-02 | Join Now shall open the meeting for a scheduled interview that has started or is about to start. |
| INT-03 | After the meeting, each interviewer shall be able to submit one feedback with the five ratings and a summary. |
| INT-04 | Submitting feedback shall move that interview to Completed when every required interviewer has responded, and shall raise Pending Feedback until then. |
| INT-05 | Cancel meeting shall set the interview to Cancelled and shall free the slot. |
| INT-06 | Edit meeting shall change time, participants, or link without creating a second interview. |
| INT-07 | An interview created from a job and an interview created here shall be the same record. |

## 10. AI screening

This is a guided run, separate from the one-person score inside a job.

Step 1, choose a job. Each row shows how many candidates are available.

![Select a job to screen](screenshots/ai-screening/01-select-job.png)

Step 2, choose which of those candidates to analyze.

Step 3, the system scores them and ranks the result.

![Ranked screening results](screenshots/ai-screening/02-results.png)

The result page shows how many people were analyzed, the average score, how many are recommended, and a ranked card per person with skills match, experience, strengths, and a label such as Recommended or Consider. HR can compare the top 3 and export the results.

| ID | Requirement |
|---|---|
| AI-01 | A run shall start from one job and a chosen subset of its candidates. |
| AI-02 | The result shall rank those candidates and shall show skills match, experience, strengths, and a recommendation label. |
| AI-03 | Compare Top 3 shall put the three highest side by side. |
| AI-04 | Export Results shall download the ranking. |
| AI-05 | The score shall write back to the candidate card and to the candidates list. |
| AI-06 | A recommendation shall not hire, reject, or move a stage. A person still uses Make Decision. |

## 11. Employees

![Employee directory](screenshots/employees/01-list.png)

Columns: name, employee number, email, department, job title, manager, status, joined date.

Statuses drawn: Active, Onboarding, Offboarding, Suspended. v2 adds Inactive, which OFF-06 and EMP-05 already set but the design does not draw.

Row actions: View, Edit, Deactivate.

Filters: status, department, search. Header: Export, Add Employee.

![Employee profile](screenshots/employees/02-profile.png)

The profile header shows name, title, department, and status. Tabs:

Overview, Personal Info, Job Info, Documents, Assets, Letters, Disciplinary, Attendance, Payroll, Timeline.

Overview shows employment status, joining date, direct manager, tenure, email, phone, employee ID, contract type, and open tasks.

Add Employee is a three-step panel: Personal Info, Job Info, Salary.

![Add employee, personal step](screenshots/employees/03-add.png)

Personal step: name, email, phone, nationality, national ID, date of birth, and documents (employment contract, national ID, certificates). Certificates are PDF or DOCX, max 20 MB. The user can save a draft or continue. Job Info and Salary are the next two steps and are drawn as their own panels, including the edit versions.

| ID | Requirement |
|---|---|
| EMP-01 | The directory shall list every employee with the columns and statuses above. |
| EMP-02 | Add Employee shall collect personal data, job data, and salary, and shall allow a draft before the last step. |
| EMP-03 | A completed add shall create an employee number and an Active or Onboarding status. |
| EMP-04 | View shall open the profile. Edit shall open the same three steps with current values. |
| EMP-05 | Deactivate shall end active access and shall not delete history. |
| EMP-06 | Profile tabs shall show that employee’s own documents, assets, letters, cases, attendance, pay, and timeline. |
| EMP-07 | Open tasks on the overview shall be the tasks assigned to that employee. |

## 12. Onboarding

![Onboarding journeys](screenshots/onboarding/01-list.png)

HR manages new-hire journeys. Counts: Total, In Progress, Completed, Overdue.

Columns: employee, department, start date, progress, manager, status. Statuses: Completed, Overdue, Draft, and in progress (shown by the progress bar).

Row actions: View, Mark Complete, Cancel. Header: Templates, Start Onboarding. Filters: status, department.

A journey has Overview, Tasks, Documents, Assets, and Timeline.

![Onboarding journey](screenshots/onboarding/02-journey.png)

Overview shows completion rate, tasks completed, overdue tasks, and missing documents. HR can send a reminder or complete the onboarding. The journey also supports adding a task, uploading a document, and assigning an asset. Templates define the standard set of tasks and documents, and HR can create a template.

| ID | Requirement |
|---|---|
| ONB-01 | Start Onboarding shall open a journey for an employee, from a template or from a blank plan. |
| ONB-02 | Progress shall be the share of required tasks and documents that are done. |
| ONB-03 | A journey shall become Overdue when a required item passes its due date and is not done. |
| ONB-04 | Mark Complete shall finish the journey only when required items are done, or shall warn when they are not. |
| ONB-05 | Cancel shall stop the journey and shall record who cancelled it. |
| ONB-06 | Send Reminder shall notify the employee and the manager about open items. |
| ONB-07 | Templates shall be reusable. Starting from a template shall copy its tasks and document requests onto the new journey. |
| ONB-08 | Completing onboarding shall set the employee status to Active when they are not already active. |
| ONB-09 | v2: every journey shall include a social-insurance registration task due within the legal window (EG-12), required courses for the role (TRN-02), and, for drivers, the driver documents (DRV-01 to DRV-03). |

## 13. Offboarding

![Exit cases](screenshots/offboarding/01-list.png)

HR manages exits. Counts: Total, In Progress, Clearance Blocked, Completed.

Columns: employee, department, reason, last day, clearance, settlement, status.

Reasons drawn: Resignation, Contract End, Retirement, Probation Failure, Termination.

v2, Egypt: dismissal for misconduct is decided by the labour court, not by the employer alone (section 22). Termination shall therefore record the court case reference and ruling date before the case can be completed.

Clearance: Cleared, In Progress, Pending, Blocked.

Settlement: Approved, Pending, Calculated, Completed, N/A.

Case status: Completed, Overdue, Draft.

Row actions: View, Mark Complete, Cancel. Header: Templates, Start Offboarding.

A case has Overview, Clearance Checklist, and Final Settlement.

![Final settlement](screenshots/offboarding/02-settlement.png)

Settlement lines:

| Line | Sign |
|---|---|
| Years of service | Fact |
| End of service benefit | Addition |
| Remaining salary | Addition |
| Unpaid leaves | Deduction |
| Other deductions | Deduction |
| Assets deductions | Deduction |
| Final settlement amount | Net |

HR can approve the settlement and download it. Send Reminder and Complete Offboarding sit on the case header.

| ID | Requirement |
|---|---|
| OFF-01 | Start Offboarding shall open an exit case with a reason and a last day. |
| OFF-02 | The employee status shall become Offboarding while the case is open. |
| OFF-03 | Clearance shall be a checklist. Blocked clearance shall stop completion. |
| OFF-04 | Final settlement shall calculate the net from the lines above. Deductions shall reduce the net. |
| OFF-05 | Approve Settlement shall lock the figures. A later change shall require a new approval. |
| OFF-06 | Complete Offboarding shall require clearance cleared and settlement approved, then set the employee inactive. |
| OFF-07 | Cancel shall withdraw the case and restore the previous employee status. |
| OFF-08 | v2: settlement lines shall be configurable per country. For Egypt, the settlement shall include payment for unused annual leave, open loan balances, and fines approved under section 32. End of service benefit shall be a company-policy line, not a fixed formula. |
| OFF-09 | v2: a Termination case shall not complete without the labour-court reference (EG-09). |
| OFF-10 | v2: offboarding shall record a structured exit reason, for the turnover report (section 33). |

## 14. Assets

![Asset register](screenshots/assets/01-list.png)

Columns: name, type, serial number, current employee, delivery date, status, return date.

Statuses: Available, Assigned, Returned, Missing, Damaged, Under Maintenance.

Row actions: View, Edit, Return Asset, Mark as Damaged. Filters: status, type.

![Add an asset](screenshots/assets/02-add.png)

Create fields: name (required), type (required), serial number, status, purchase date, value, notes. The same module can assign an asset to an employee and record a return. Onboarding and offboarding use these same records.

| ID | Requirement |
|---|---|
| AST-01 | HR shall add, view, edit, and search company assets. |
| AST-02 | An asset shall be in exactly one status at a time. |
| AST-03 | Assign shall set the current employee and the delivery date, and the status shall become Assigned. |
| AST-04 | Return shall clear the current employee, set the return date, and the status shall become Returned, then Available once it is checked back in. |
| AST-05 | Mark as Damaged shall set Damaged and shall be available as an asset deduction during offboarding. |
| AST-06 | Missing and Under Maintenance shall be explicit statuses, not notes. |
| AST-07 | An employee’s Assets tab and an onboarding assign action shall read and write this register. |

## 15. Documents

![Document library](screenshots/documents/01-list.png)

Columns: name, employee, type, upload date, expiry date, status.

Statuses: Valid, Rejected, Expired.

Types shown: PDF, DOCX, JPG, PNG.

Row actions: View, Download, Replace, Delete. Filters: status, document type. Header: Upload Document.

The overview’s Expiring Documents count comes from this library.

| ID | Requirement |
|---|---|
| DOC-01 | A document shall belong to an employee and shall have a type, an upload date, and an optional expiry date. |
| DOC-02 | Status shall become Expired when the expiry date has passed. |
| DOC-03 | HR shall view, download, replace, and delete a file. Replace shall keep the history of the previous file. |
| DOC-04 | Rejected shall mean the file was reviewed and not accepted. |
| DOC-05 | Documents uploaded during hiring, onboarding, or add-employee shall appear in this library. |

## 16. HR letters

![Letter templates](screenshots/letters/01-templates.png)

Templates have a name, type, language, last update, and status (Active or inactive).

Types drawn: Offer Letter, Employment Certificates, Salary Certificates, Confirmation Letter, Warning Letter, Custom Letter.

Row actions: Create, Edit, Duplicate, Deactivate. The menu’s Create opens a letter from that template. Languages include English and Arabic.

![Create a letter](screenshots/letters/02-generate.png)

A letter needs a letter type, an employee, a template, and a language. Notes are optional. HR can generate a PDF, preview, and send.

| ID | Requirement |
|---|---|
| LET-01 | HR shall create, edit, duplicate, and deactivate templates. |
| LET-02 | A template shall have one type and one language. |
| LET-03 | Creating a letter shall merge the template with the chosen employee. |
| LET-04 | Preview shall show the merged letter before it is sent. |
| LET-05 | Send shall deliver the letter and keep a copy on the employee’s Letters tab. |
| LET-06 | Generate as PDF shall store the file in Documents as well as on the letter record. |
| LET-07 | An inactive template shall not be offered for new letters. |

## 17. Disciplinary actions

![Disciplinary cases](screenshots/disciplinary/01-list.png)

Columns: employee, violation type, severity, action taken, date, status.

Violation examples: absenteeism, repeated tardiness, unprofessional conduct.

Severity: Low, Medium, High.

Actions taken: written warning, verbal warning, official investigation.

Status: Pending Approval, Applied.

Row actions: View, Edit, Approve, Reject, Request info, Apply, Add Note. Filters: status, severity. Header: Log Incident.

![Log an incident](screenshots/disciplinary/03-log-incident.png)

Required: employee, violation type, incident date, severity, description. Optional: witnesses and attachments (PDF or DOCX, max 20 MB).

| ID | Requirement |
|---|---|
| DIS-01 | HR shall log an incident against an employee with the required fields above. |
| DIS-02 | A new incident shall start as Pending Approval. |
| DIS-03 | Approve, Reject, and Request info shall be a review step. Apply shall record the action as Applied. |
| DIS-04 | A case shall remain on the employee’s Disciplinary tab. |
| DIS-05 | Add Note shall append to the case and shall not change the status by itself. |
| DIS-06 | v2: a case shall hold a written investigation: the employee's statement, the defence, and the investigator. A penalty shall not be applied before the employee has been heard. |
| DIS-07 | v2: the investigation shall start within the legal window after the violation is discovered (EG-07). The case shall show a countdown. |
| DIS-08 | v2: penalties shall be chosen from the company's penalty regulation, which lists each violation and its maximum penalty. A user may apply less than the maximum, never more. |
| DIS-09 | v2: a pay deduction shall be blocked when it would pass the legal cap per violation or per month (EG-08). |
| DIS-10 | v2: dismissal shall not be an Apply action. It shall open an offboarding case of type Termination (OFF-09). |

## 18. Suspension

Suspension is its own list, linked from discipline and from the employee status Suspended.

![Suspend an employee](screenshots/disciplinary/02-suspend.png)

Required: employee, start date, end date, suspend type (Paid is the drawn choice). Access can be restricted. A reason and supporting documents are captured. The user can save a draft or confirm.

| ID | Requirement |
|---|---|
| SUS-01 | Confirming a suspension shall set the employee status to Suspended for the start-to-end window. |
| SUS-02 | End date shall be on or after the start date. |
| SUS-03 | Paid or unpaid shall be stored and shall feed payroll for that window. |
| SUS-04 | Restricted access shall limit the employee to the permissions defined for a suspended person. |
| SUS-05 | When the end date passes, the status shall return to Active unless another case says otherwise. |

## 19. Tasks

![Tasks](screenshots/tasks/01-list.png)

Columns: task name, type, owner, assignee, due date, status.

Types drawn: Onboarding, Offboarding.

Statuses: Completed, Overdue, Cancelled, In Progress, Pending.

Row actions: View, Edit, mark Completed, Delete. Filters: status, task type.

The overview gauge and the employee open-task list use these records. Onboarding and offboarding tasks are the same records, tagged with their type.

| ID | Requirement |
|---|---|
| TSK-01 | A task shall have a name, a type, an owner, an assignee, and a due date. |
| TSK-02 | Status shall move among Pending, In Progress, Completed, and Cancelled. Overdue shall be set when the due date passes and the task is not completed or cancelled. |
| TSK-03 | Tasks created inside an onboarding or offboarding journey shall appear here and on that journey. |
| TSK-04 | Completing a task shall update the journey progress and the overview completion gauge. |

## 20. Departments and hierarchy

The sidebar label is Departments. The screen is an organization chart.

![Department hierarchy](screenshots/hierarchy/01-departments.png)

Each node is a person with a title, a department, and a count of direct reports. HR can filter by department and location, zoom the chart, add a department, and edit a department.

On a person: View Profile, View Direct Reports, Change Manager, and add a report under them.

| ID | Requirement |
|---|---|
| DEP-01 | HR shall create and edit departments. |
| DEP-02 | Every employee shall have at most one direct manager. |
| DEP-03 | Change Manager shall move the person under a new manager and shall redraw the chart. |
| DEP-04 | View Profile shall open the employee profile. View Direct Reports shall focus that person’s reports. |
| DEP-05 | The manager shown on the employee directory shall be this same relationship. |

## 21. Grades and salaries

The sidebar label is Salary scale. The screen is Grades.

![Salary grades](screenshots/grades/01-list.png)

Columns: grade name, job title, minimum salary, maximum salary, allowances, employee count.

Example: G-01, UX Manager, 30,000–35,000 SAR, housing allowance. The currency in the design is sample data. The currency shall come from settings (SYS-14); EGP for the reference customer.

Allowances drawn: Housing, Transport, or none.

Row actions: View, Edit, Delete. Filters: job title, allowances. Header: Add New Grade. A grade has more than one view state in the file, for the different allowance layouts.

| ID | Requirement |
|---|---|
| GRD-01 | A grade shall have a name, a job title, a minimum salary, a maximum salary, and zero or more allowances. |
| GRD-02 | Minimum shall not exceed maximum. |
| GRD-03 | The salary step of Add Employee shall offer these grades, and the entered salary shall fall inside the grade range. |
| GRD-04 | Employee count shall be the number of employees currently on that grade. |
| GRD-05 | Deleting a grade that still has employees shall be blocked until they are moved. |
| GRD-06 | v2: a grade minimum shall not be below the legal minimum wage in force (EG-11). |

## 22. Egyptian labour compliance

The reference customer is in Egypt. The rules below come from Labour Law No. 14 of 2025, which has applied since 1 September 2025 and replaced Law No. 12 of 2003, and from related decisions on wages and social insurance. They are the first legal configuration. Each number shall be a setting with an effective date (SYS-14), because the values change every year.

| ID | Rule | Where the system applies it |
|---|---|---|
| EG-01 | Working time is at most 8 hours a day or 48 hours a week, not counting meal and rest breaks. Breaks total at least one hour, and nobody works more than 5 hours in a row. | Shift templates and rosters shall warn when a shift breaks these limits (ATT-06). |
| EG-02 | Overtime is paid at the hourly wage plus a premium, higher at night than by day. Published summaries give +25% by day and +70% by night. One report gives 35%. The exact rates shall be confirmed against the law text (open point 13). | Payroll overtime lines (PAY-04). |
| EG-03 | Work on the weekly rest day earns the day's pay and a replacement day off in the following week. | Attendance creates a replacement-day credit (ATT-07). |
| EG-04 | Annual leave: 15 days in the first year, 21 days from the second year, 30 days after 10 years with the employer or from age 50, and 45 days for people with disabilities. Hazardous or remote work adds 7 days. | Leave accrual (LV-02). |
| EG-05 | Unused annual leave shall be settled or paid at least every 3 years, and paid on exit. | Leave settlement alert (LV-06) and offboarding settlement (OFF-08). |
| EG-06 | Maternity leave is 4 months, up to three times during service. | Leave types (LV-01). |
| EG-07 | Discipline needs a written investigation, the employee's statement, and a chance to defend. The investigation starts within 7 days of discovering the violation. | Disciplinary cases (DIS-06, DIS-07). |
| EG-08 | A pay deduction for a penalty is at most 5 days of basic pay per violation, and at most 5 days of basic pay in total in one month. | Disciplinary and fines (DIS-09, FIN-04). |
| EG-09 | Dismissal for gross misconduct is decided by the specialised labour court, not by the employer alone. | Offboarding (OFF-09, DIS-10). |
| EG-10 | An employer with 10 or more workers must have a work regulation, including a penalty table. | The system stores the regulation and its penalty table (DIS-08). |
| EG-11 | The private-sector minimum wage becomes EGP 8,500 a month from 1 January 2027. Temporary and part-time work has an hourly minimum of EGP 34 net. The minimum annual increase is 3%. | Grades (GRD-06), payroll checks (PAY-07), contracts (CON-03). |
| EG-12 | Social insurance under Law No. 148 of 2019 is paid on the actual wage, between a minimum and a maximum insured wage. From 1 January 2026 they are EGP 2,700 and EGP 16,700. A new hire is registered within two weeks. | Payroll (PAY-05) and onboarding task (ONB-09). |

| ID | Requirement |
|---|---|
| EG-R1 | Every value in the table above shall be a setting with a start date, so a change in the law is a configuration change, not a release. |
| EG-R2 | Where the system blocks an action because of a legal rule, it shall say which rule. |
| EG-R3 | A compliance page shall list open warnings: shifts over the limit, leave balances near the 3-year settlement, investigations near the 7-day window, deductions near the monthly cap, and salaries below the minimum wage. |

## 23. Leave

Not drawn in v1. This is the module employees use most.

| ID | Requirement |
|---|---|
| LV-01 | Leave types shall be configurable. The Egypt set: annual, casual, sick, maternity, exam, unpaid, and a one-day leave for a newborn child. |
| LV-02 | Annual leave shall accrue by service length and age, as EG-04 sets, and shall add the extra days for hazardous work where the job is marked so. |
| LV-03 | An employee shall request leave from the mobile app. The request shall go through the approval chain (SYS-11) and shall show the balance before and after. |
| LV-04 | A branch manager shall see who else in the branch is off on the same days before approving, so a shift is not left empty. |
| LV-05 | Approved leave shall update attendance and payroll. Unpaid leave shall reduce pay. |
| LV-06 | The system shall warn HR before an employee's annual balance reaches the 3-year settlement point (EG-05). |
| LV-07 | HR shall see a leave calendar by branch and department. |

## 24. Attendance and shifts

Today attendance is only a profile tab. For a car rental business it is a core module: airport branches run 24/7, and drivers start from the garage.

| ID | Requirement |
|---|---|
| ATT-01 | Each work location (branch, garage, airport counter) shall have a geofence: a point and a radius. |
| ATT-02 | An employee shall clock in and out from the mobile app. The system shall accept the punch only inside the geofence of the location of their shift. A driver cannot clock in from home. |
| ATT-03 | A punch shall take a selfie, so one person cannot clock in for another. The app shall detect fake GPS where the phone allows it. |
| ATT-04 | Office staff may use a fingerprint device instead. Both sources shall feed the same attendance record. |
| ATT-05 | HR shall define shift templates (morning, evening, night, split) and build a weekly roster per branch. |
| ATT-06 | The roster shall warn when a shift breaks the working-time limits (EG-01) and when a branch has fewer people than its minimum for a shift. |
| ATT-07 | Work on the weekly rest day shall create a replacement day off (EG-03). |
| ATT-08 | Employees shall request a shift swap with a colleague from the app. The branch manager approves. |
| ATT-09 | The system shall compute late arrival, early leave, absence, overtime by day, and overtime by night, and send them to payroll. |
| ATT-10 | A missed punch shall be corrected through a request with a reason, not by editing the record. |

## 25. Payroll

v1 has grade, salary, and final settlement, but no monthly payroll.

| ID | Requirement |
|---|---|
| PAY-01 | Payroll shall run monthly per company, with a draft, a review, and an approval before it is locked. |
| PAY-02 | A payslip shall show basic pay, allowances, overtime, commission, and every deduction with its reason. |
| PAY-03 | Inputs shall come from the modules, not from a spreadsheet: attendance, leave, suspension, loans, fines, and commissions. |
| PAY-04 | Overtime shall use the day and night rates in settings (EG-02). |
| PAY-05 | Social insurance shall use the insured-wage minimum and maximum in force (EG-12). Income tax shall follow the brackets in settings. |
| PAY-06 | Counter agents' commission on extra insurance, upgrades, and add-ons shall be imported per period and shall enter pay automatically. The commission rules shall be set per role. |
| PAY-07 | Payroll shall flag any employee whose pay is below the minimum wage in force (EG-11). |
| PAY-08 | Payroll shall export a bank transfer file and the social-insurance and tax reports. |
| PAY-09 | Employees shall see their payslips in the app. |

## 26. Contracts and probation

| ID | Requirement |
|---|---|
| CON-01 | Each employee shall have a contract record: type (open-ended, fixed-term, part-time, seasonal, temporary), start date, end date, probation end, and the signed file. |
| CON-02 | The system shall alert HR and the manager before a fixed-term contract ends and before probation ends, so a decision is made in time. |
| CON-03 | Part-time and temporary contracts shall be paid by the hour and checked against the hourly minimum (EG-11). |
| CON-04 | HR shall hire seasonal staff in bulk: one job, one contract template, many people, one onboarding template. Peak seasons for the reference customer are summer and holidays. |
| CON-05 | A renewal shall create a new contract version and keep the previous one. |

## 27. Employee self-service and requests

The Employee role exists in v1 but has no screens. Field and branch staff need a mobile app in Arabic.

| ID | Requirement |
|---|---|
| ESS-01 | The mobile app shall cover: clock in and out, roster, leave request and balance, payslips, loan request, letter request, and personal data change. |
| ESS-02 | Every request shall show its status and who it is waiting on. |
| ESS-03 | A letter request (salary certificate, employment certificate) shall use the HR Letters templates. |
| ESS-04 | A change to personal data shall need HR approval before it applies. |
| ESS-05 | The app shall work in Arabic by default, with English as an option. |

## 28. Loans and advances

| ID | Requirement |
|---|---|
| LOAN-01 | An employee shall request a salary advance or a loan with an amount and a number of instalments. |
| LOAN-02 | The request shall go through the approval chain, and finance shall be the last step. |
| LOAN-03 | Company policy shall set the maximum amount, the maximum number of instalments, and how many open loans one person may hold. |
| LOAN-04 | Instalments shall be deducted in payroll. The balance shall be visible to the employee and to HR. |
| LOAN-05 | An open balance shall appear in the offboarding settlement (OFF-08). |

## 29. Performance

| ID | Requirement |
|---|---|
| PRF-01 | HR shall set review cycles (annual, mid-year, end of probation) with a form per role. |
| PRF-02 | Forms shall include measures that fit the job, such as customer rating and on-time pickups for drivers, or add-on sales for counter agents. |
| PRF-03 | The manager rates, the employee may comment, and HR closes the cycle. |
| PRF-04 | The result shall feed the annual increase and the end-of-probation decision (CON-02). |

## 30. Training and certifications

| ID | Requirement |
|---|---|
| TRN-01 | HR shall keep a catalogue of courses: induction, customer service, defensive driving, first aid. |
| TRN-02 | A course may be required for a role. Onboarding shall add required courses to the journey. |
| TRN-03 | A completed course shall store the date, the certificate, and an expiry date where the certificate expires. |
| TRN-04 | The system shall alert before a required certificate expires. |

## 31. Driver compliance

A driver with an expired licence, or no valid drug-test certificate, is a legal and insurance risk for the company and for its customers.

| ID | Requirement |
|---|---|
| DRV-01 | A driver's record shall hold the licence number, the licence type (private or professional, and the professional grade: third, second, or first), the issue date, and the expiry date. |
| DRV-02 | Egypt requires a drug test and a medical examination to issue or renew a driving licence. The system shall store the drug-test certificate and the medical certificate with their dates. |
| DRV-03 | The system shall store a criminal record certificate at hiring and shall ask for a new one on a cycle set by the company. |
| DRV-04 | The system shall alert the driver, the manager, and HR before any of these documents expires. |
| DRV-05 | When the licence or a required certificate has expired, the driver's status shall show Not cleared to drive, and the roster shall not allow driving shifts for that person. |
| DRV-06 | The company may run random internal drug tests. The system shall pick names at random, record the result, and open a disciplinary case on a positive result. |
| DRV-07 | Driver documents shall live in the Documents library (section 15) with their own types, so expiry counts on Overview include them. |

## 32. Traffic fines and damage

Fines and damage are often deducted from drivers by hand, with no record and no limit. That is a legal risk under EG-08.

| ID | Requirement |
|---|---|
| FIN-01 | HR shall record a traffic fine or a damage incident against an employee with the date, the amount, the evidence, and the vehicle plate as free text. |
| FIN-02 | The employee shall be told and shall be able to respond in the app before any deduction. |
| FIN-03 | A decision shall be one of: company pays, employee pays in full, or employee pays a share. |
| FIN-04 | A deduction shall be split into monthly instalments that respect the monthly cap (EG-08), together with any disciplinary deductions in the same month. |
| FIN-05 | Repeated fines shall be visible on the employee's profile and may open a disciplinary case. |
| FIN-06 | Open amounts shall appear in the offboarding settlement (OFF-08). |

## 33. Branches, reports, and workforce analytics

| ID | Requirement |
|---|---|
| BR-01 | A branch shall be an organisation unit beside the department: name, type (city, airport, garage), address, geofence, and branch manager. |
| BR-02 | Every employee shall belong to one branch and one department. Filters on every list shall include branch. |
| BR-03 | A branch manager shall approve the requests of the people in that branch (SYS-ROLE-07). |
| RPT-01 | The reports named in the menu (saved, scheduled, user reports) shall be built: headcount, attendance, overtime, leave, payroll cost, loans, fines, and expiries, each by branch and department. |
| RPT-02 | A turnover report shall show leavers by month, branch, role, and exit reason, with the turnover rate. |
| RPT-03 | The turnover report shall estimate the cost of turnover from the hiring and training cost of each leaver. Published industry figures put the cost of replacing a car rental employee at about 1.5 times their annual pay. The factor shall be a setting. |
| RPT-04 | An owner dashboard shall show, across all branches: headcount, attendance today, open shifts, staff cost this month, expiring driver documents, and turnover. |
| RPT-05 | A user shall save a report and schedule it by email. |

### 33.1 AI summaries

Owners and managers should not need to read many charts to know what matters. Every main screen opens with one AI sentence that says what is unusual today and what to do about it. Charts stay available, one click away.

| ID | Requirement |
|---|---|
| AIS-01 | Overview, Employees, Attendance and shifts, Leave, Payroll, Driver compliance, Fines, and the employee profile shall open with a one-line AI summary. |
| AIS-02 | The employee mobile app shall show a one-line summary on Home and on the payslip, written for that employee. |
| AIS-03 | A summary shall be built only from records the user is allowed to see (SYS-ROLE-05), and shall link to the numbers behind it. |
| AIS-04 | A summary may suggest an action and link to it. It shall never approve, change, or send anything by itself. |
| AIS-05 | The Overview summary shall list the actions it refers to as shortcuts (for example: fix a roster gap, review leave). |
| AIS-06 | Summaries shall be available in Arabic and English and shall refresh at least every morning and after payroll or roster changes. |
| AIS-07 | An administrator shall be able to turn AI summaries off for the whole company. |

### 33.2 Automation, gamification, scheduled reports, and email

This part turns routine HR work into rules that run by themselves, and good work into points that matter to employees. The full backlog, with details, acceptance notes and risks for each story, is kept in the [backlog sheet](https://claude.ai/artifact/8dmRtZbzATqSC19oEBjtyv). Point values and rewards there are starting proposals.

Ground rules for gamification:

- Legal leave, sick leave, maternity leave and official missions never cost points or break a streak.
- Arriving more than 15 minutes early earns no more than arriving on time, so nobody is pushed into unpaid time before a shift (EG-01).
- There are no negative points. Penalties follow the legal disciplinary process (EG-07, EG-08); HR may only reverse points obtained by cheating, with a written reason.
- An extra leave day bought with points is on top of the legal annual leave, never instead of it (EG-04).
- A cash reward is paid through payroll as a bonus line and is taxable.
- Points are one published input to promotion, never the only one.

| ID | Story | Area | Priority | Phase |
|---|---|---|---|---|
| GAM-01 | Points ledger for every employee | Gamification engine | Must | MVP |
| GAM-02 | HR sets points rules without code | Gamification engine | Must | MVP |
| GAM-03 | Points wallet in the employee app | Gamification engine | Must | MVP |
| GAM-04 | Monthly points budget for each manager | Gamification engine | Must | MVP |
| GAM-05 | Leave and sickness never cost points | Gamification engine | Must | MVP |
| GAM-06 | Anti-gaming checks | Gamification engine | Must | MVP |
| GAM-07 | Gamification on or off per company | Gamification engine | Must | MVP |
| GAM-08 | Levels by lifetime points | Gamification engine | Should | Phase 2 |
| GAM-09 | Badges for milestones | Gamification engine | Should | Phase 2 |
| GAM-10 | Branch leaderboard, top 10 only | Gamification engine | Could | Phase 2 |
| GAM-11 | Branch against branch challenges | Gamification engine | Could | Later |
| GAM-12 | Points expiry and yearly statement | Gamification engine | Should | Phase 2 |
| PTS-01 | Points for arriving on time | Earning rules | Must | MVP |
| PTS-02 | Points for each year with the company | Earning rules | Must | MVP |
| PTS-03 | Manager gives kudos for good work | Earning rules | Must | MVP |
| PTS-04 | Peer kudos | Earning rules | Should | Phase 2 |
| PTS-05 | Points for high customer rating | Earning rules | Should | Phase 2 |
| PTS-06 | Points for clean driving | Earning rules | Must | MVP |
| PTS-07 | Points for renewing papers early | Earning rules | Must | MVP |
| PTS-08 | Points for covering an open shift | Earning rules | Should | Phase 2 |
| PTS-09 | Points for finishing training | Earning rules | Should | Phase 2 |
| PTS-10 | Points for a successful referral | Earning rules | Should | Phase 2 |
| PTS-11 | Points for being an onboarding buddy | Earning rules | Could | Phase 2 |
| PTS-12 | Points for reporting a vehicle defect | Earning rules | Could | Phase 2 |
| PTS-13 | Points for an adopted idea | Earning rules | Could | Later |
| RWD-01 | Rewards catalogue | Rewards | Must | MVP |
| RWD-02 | Redeem points with approval | Rewards | Must | MVP |
| RWD-03 | Extra leave day for points | Rewards | Must | MVP |
| RWD-04 | Cash bonus for points through payroll | Rewards | Should | Phase 2 |
| RWD-05 | Points count toward promotion | Rewards | Should | Phase 2 |
| RWD-06 | First pick of shifts and days off | Rewards | Could | Phase 2 |
| RWD-07 | Vouchers and gifts | Rewards | Could | Later |
| RWD-08 | Recognition wall | Rewards | Could | Phase 2 |
| AUT-01 | Workflow builder | Automation | Must | MVP |
| AUT-02 | Run history and audit | Automation | Must | MVP |
| AUT-03 | Driver papers expiry chain | Automation | Must | MVP |
| AUT-04 | Probation ending | Automation | Must | MVP |
| AUT-05 | Fixed-term contract ending | Automation | Must | MVP |
| AUT-06 | From hire to first day | Automation | Must | MVP |
| AUT-07 | Resignation to exit | Automation | Must | MVP |
| AUT-08 | No-show alert | Automation | Must | MVP |
| AUT-09 | Lateness pattern nudge | Automation | Should | Phase 2 |
| AUT-10 | Offer open shifts automatically | Automation | Should | Phase 2 |
| AUT-11 | Leave settlement warning | Automation | Should | Phase 2 |
| AUT-12 | Investigation deadline reminders | Automation | Must | MVP |
| AUT-13 | Payroll cut-off reminders | Automation | Must | MVP |
| AUT-14 | Minimum wage change check | Automation | Should | Phase 2 |
| AUT-15 | Letter requests handled end to end | Automation | Should | Phase 2 |
| AUT-16 | Birthdays and work anniversaries | Automation | Could | Phase 2 |
| REP-01 | Report scheduler | Scheduled reports | Must | MVP |
| REP-02 | Monthly pack for the owner | Scheduled reports | Must | MVP |
| REP-03 | Weekly report for branch managers | Scheduled reports | Should | MVP |
| REP-04 | Monthly compliance report | Scheduled reports | Must | MVP |
| REP-05 | Annual reports | Scheduled reports | Should | Phase 2 |
| REP-06 | Read reminders and sign-off | Scheduled reports | Should | Phase 2 |
| REP-07 | Statutory dates calendar | Scheduled reports | Must | MVP |
| MAIL-01 | Connect the HR mailbox | Email | Must | Phase 2 |
| MAIL-02 | AI finds emails that need action | Email | Must | Phase 2 |
| MAIL-03 | Turn an email into a task with a reminder | Email | Must | Phase 2 |
| MAIL-04 | Daily action-needed digest | Email | Should | Phase 2 |
| MAIL-05 | Escalate overdue email tasks | Email | Should | Phase 2 |
| MAIL-06 | AI drafts replies, people send them | Email | Must | Phase 2 |
| MAIL-07 | Email privacy and retention | Email | Must | Phase 2 |
| FND-01 | Notification channels | Foundation | Must | MVP |
| FND-02 | Calendar sync for reminders | Foundation | Could | Later |

Totals: 31 stories in MVP, 30 in Phase 2, 4 later.

The employee app gets a points wallet (`docs/design/mobile/en/06-points.png`, `docs/design/mobile/ar/06-points.png`): balance, level, a one-line AI tip, rewards to spend on, and this month's points with the reason for each.

## 34. Records the modules share

| Record | Owned by | Also used by |
|---|---|---|
| Job and application | Jobs | Candidates, Interviews, AI Screening, hiring decision |
| Candidate | Candidates | Jobs, Interviews, AI Screening |
| Employee | Employees | Every module after hire |
| Department and manager | Hierarchy | Employees, onboarding, offboarding, filters |
| Grade | Grades | Employee salary, settlement |
| Document | Documents | Overview expiry, onboarding, letters, incidents |
| Asset | Assets | Onboarding, offboarding settlement, employee profile |
| Letter | HR Letters | Employee profile, Documents |
| Task | Tasks | Overview, employee profile, onboarding, offboarding |
| Interview | Interviews | Jobs, candidate file |
| Role | Roles | What each user is allowed to do |
| Branch | Branches | Employees, attendance geofence, roster, approvals, every filter |
| Leave request and balance | Leave | Attendance, payroll, roster, settlement |
| Attendance record and shift | Attendance | Payroll, overview, reports |
| Payroll run and payslip | Payroll | Employee app, reports, settlement |
| Contract | Contracts | Employees, onboarding, alerts |
| Loan | Loans | Payroll, settlement |
| Fine or damage case | Fines | Payroll, discipline, settlement |
| Driver document | Driver compliance (stored in Documents) | Roster, overview expiry, onboarding |
| Course and certificate | Training | Onboarding, performance, driver compliance |
| Legal setting | Settings (section 22) | Leave, attendance, payroll, discipline, grades |

## 35. Acceptance of the whole system

The system is fit for the business model when HR can:

1. See headcount, expiring documents, new joiners, and open work on Overview.
2. Publish a job, collect candidates, interview them, score them, and hire, reject, or hold them.
3. Turn a hire into an employee without retyping the application.
4. Run onboarding to Active, and offboarding through clearance and a calculated settlement.
5. Keep documents, assets, letters, tasks, grades, and the org chart on the same employee.
6. Log a disciplinary case and suspend a person for a dated window.
7. Limit each role to the permissions and the data scope that were granted.

Added in v2:

8. An employee clocks in from the mobile app only inside the geofence of their shift location.
9. A branch runs a 24/7 roster that respects the working-time limits and shows open shifts.
10. An employee requests leave, a loan, a shift swap, or a letter from the app, and sees it approved.
11. Payroll runs from attendance, leave, loans, fines, and commissions with no spreadsheet in between.
12. A driver whose licence or drug-test certificate has expired cannot be rostered to drive.
13. A fine or a penalty deduction cannot pass the legal monthly cap.
14. The owner sees headcount, attendance, staff cost, expiries, and turnover for every branch on one page.
15. Each main screen and the employee app open with a one-line AI summary that links to its numbers and changes nothing by itself.

## 36. Screenshot index

| Module | Files |
|---|---|
| Overview | `screenshots/overview/01-dashboard.png` |
| Jobs | `jobs/screenshots/` |
| Candidates | `screenshots/candidates/01-list.png` |
| Application | `screenshots/application/01-details.png`, `02-hiring-decision.png` |
| Interviews | `screenshots/interviews/01-list.png`, `02-feedback.png` |
| AI Screening | `screenshots/ai-screening/01-select-job.png`, `02-results.png` |
| Employees | `screenshots/employees/01-list.png`, `02-profile.png`, `03-add.png` |
| Onboarding | `screenshots/onboarding/01-list.png`, `02-journey.png` |
| Offboarding | `screenshots/offboarding/01-list.png`, `02-settlement.png` |
| Assets | `screenshots/assets/01-list.png`, `02-add.png` |
| Documents | `screenshots/documents/01-list.png` |
| Letters | `screenshots/letters/01-templates.png`, `02-generate.png` |
| Disciplinary | `screenshots/disciplinary/01-list.png`, `02-suspend.png`, `03-log-incident.png` |
| Tasks | `screenshots/tasks/01-list.png` |
| Hierarchy | `screenshots/hierarchy/01-departments.png` |
| Grades | `screenshots/grades/01-list.png` |
| Roles | `screenshots/roles/01-list.png`, `02-add-role.png` |

Further frames exist in Figma for the same modules (empty states, no-result states, template editors, clearance, assign and return asset, the other employee tabs, and the top-3 comparison). They follow the requirements in the matching section.

## 37. Open points

1. Saved reports, scheduled reports, user reports, and users are in the menu and have no screens.
2. Make Decision is spelled "Mack Decision" on the application header.
3. Several page subtitles are still placeholder Latin text.
4. The offboarding case still shows the Onboarding breadcrumb and highlights Onboarding in the sidebar.
5. Employee ID on the sample profile is an email address. Confirm the real identifier.
6. List footers say "Num of Ruselt". The label shall be "Number of results".
7. Asset type "Labtop", task status "Pencing", and onboarding "Mising documents" are spelling errors.
8. Confirm dialogs for delete, deactivate, and cancel are required and are not drawn.
9. The handoff from Hire to Add Employee is implied by the lifecycle and is not drawn as its own screen.
10. Payroll is a profile tab and a permission area. There is no payroll module beyond grade, salary on the employee, and final settlement.
11. Attendance is a profile tab. There is no attendance product screen beyond that tab.
12. Jobs open points in the Jobs chapter still apply, including the meaning of Pushed and the stage labeled Applied.

Added in v2:

13. Overtime rates: published summaries of Law No. 14 of 2025 disagree (25% by day and 70% by night, against 35% in one report). Confirm against the law text and its executive regulation before building PAY-04.
14. Casual leave days, sick-leave pay rules, probation length, and notice periods under the new law are not set in this document. Confirm them with a labour lawyer and enter them as settings.
15. Income-tax brackets and social-insurance contribution rates are settings and are not written here. Confirm the current values before go-live.
16. Points 10, 11, and 1 above are answered by sections 25, 24, and 33. They still need design.
17. The modules in sections 23 to 33 have no Figma screens yet. Mobile app screens are needed for ESS-01.
18. Fake-GPS detection (ATT-03) depends on what each phone platform allows. Confirm what can be detected.
19. Commission data (PAY-06) comes from the rental or point-of-sale system. Agree the import format with the customer.
