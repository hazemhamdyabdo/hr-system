# Business Requirements Document

## HR System

| | |
|---|---|
| Product | HR System |
| Status | Draft, taken from the full Figma file |
| Date | 28 November 2026 |
| Source | [HR System Figma file](https://www.figma.com/design/Gi7MgZjNDWxBJAX9H2gb6L/HR-System--) |
| Product pages | UI design, Employees Module / UI Design |
| Audience | Product, HR operations, and engineering |

This document covers the business model drawn across the file. The Jobs module already has a field-level chapter in [BRD-Jobs.md](jobs/BRD-Jobs.md). This document places Jobs in the whole system and specifies every other designed module.

Screens in `docs/brd/screenshots/` and `docs/brd/jobs/screenshots/` are the visual reference. Names, counts, and dates on those screens are sample data.

Pages that are not part of the business model, and are excluded here: Foundations, Base Components, Application Components, Application Examples, inspiration, Draft, and the component board named Com.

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

Statuses drawn: Active, Onboarding, Offboarding, Suspended.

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

## 13. Offboarding

![Exit cases](screenshots/offboarding/01-list.png)

HR manages exits. Counts: Total, In Progress, Clearance Blocked, Completed.

Columns: employee, department, reason, last day, clearance, settlement, status.

Reasons drawn: Resignation, Contract End, Retirement, Probation Failure, Termination.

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

Example: G-01, UX Manager, 30,000–35,000 SAR, housing allowance.

Allowances drawn: Housing, Transport, or none.

Row actions: View, Edit, Delete. Filters: job title, allowances. Header: Add New Grade. A grade has more than one view state in the file, for the different allowance layouts.

| ID | Requirement |
|---|---|
| GRD-01 | A grade shall have a name, a job title, a minimum salary, a maximum salary, and zero or more allowances. |
| GRD-02 | Minimum shall not exceed maximum. |
| GRD-03 | The salary step of Add Employee shall offer these grades, and the entered salary shall fall inside the grade range. |
| GRD-04 | Employee count shall be the number of employees currently on that grade. |
| GRD-05 | Deleting a grade that still has employees shall be blocked until they are moved. |

## 22. Records the modules share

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

## 23. Acceptance of the whole system

The system is fit for the business model when HR can:

1. See headcount, expiring documents, new joiners, and open work on Overview.
2. Publish a job, collect candidates, interview them, score them, and hire, reject, or hold them.
3. Turn a hire into an employee without retyping the application.
4. Run onboarding to Active, and offboarding through clearance and a calculated settlement.
5. Keep documents, assets, letters, tasks, grades, and the org chart on the same employee.
6. Log a disciplinary case and suspend a person for a dated window.
7. Limit each of the six roles to the permissions that were granted.

## 24. Screenshot index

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

## 25. Open points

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
