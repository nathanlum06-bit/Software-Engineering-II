# Feature: Operate Track Time

**Feature ID:** 10

**Branch pattern:** `feature/feature-10-operate-track-time`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Operate Time Records from Employees 

**Depends On:** feature-1, feature-2, feature-3, feature-4, feature-5, feature-6, feature-7, feature-8, feature-9

---

### US-10.1: Start Time Tracking

**As an** Employee

**I want to** start a timer for an assigned project

**So that** I can track the time I spend working on the project.

### US-10.2: Stop Time Tracking

**As an** Employee

**I want to** stop an active timer

**So that** my time spent working on the project can be recorded.

### US-10.3: Pause Time Tracking

**As an** Employee

**I want to** pause an active timer

**So that** time when I am not working is not included in my tracked hours.

### US-10.4: Resume Time Tracking

**As an** Employee

**I want to** resume a paused timer

**So that** I can continue tracking my work time.

### US-10.5: Submit Tracked Time

**As an** Employee

**I want to** submit my completed tracked time

**So that** it can become an official time entry for approval and invoicing.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain timer session information for employees.
- **FR-002:** System MUST allow active employees to start a timer for an assigned project.
- **FR-003:** System MUST associate each timer session with one existing ProjectRoleAssignment.
- **FR-004:** System MUST allow employees to have only one unfinished timer session at a time.
- **FR-005:** System MUST prevent employees from starting timers for inactive project role assignments or inactive projects.
- **FR-006:** System MUST record the timestamp when a timer session starts.
- **FR-007:** System MUST allow employees to pause an active timer.
- **FR-008:** System MUST allow employees to resume a paused timer.
- **FR-009:** System MUST allow employees to stop an active or paused timer.
- **FR-010:** System MUST record the timestamp when a timer session is stopped.
- **FR-011:** System MUST calculate the total tracked duration for each timer session.
- **FR-012:** System MUST exclude paused periods from the total tracked duration.
- **FR-013:** System MUST allow employees to view their own timer sessions and their statuses.
- **FR-014:** System MUST prevent employees from starting timers when their employee account is inactive.
- **FR-015:** System MUST allow employees to review completed timer sessions before submitting them.
- **FR-016:** System MUST prevent employees from submitting timer sessions that have not been stopped.
- **FR-017:** System MUST require the tracked duration to be greater than zero before submission.
- **FR-018:** System MUST create a Draft ProjectTime entry in Feature 8 when an employee submits a completed timer session.
- **FR-019:** System MUST associate the created ProjectTime entry with the same ProjectRoleAssignment as the timer session.
- **FR-020:** System MUST transfer the timer session's tracked date and duration to the created ProjectTime entry.
- **FR-021:** System MUST prevent a timer session from creating more than one ProjectTime entry.
- **FR-022:** System MUST update the timer session status to Submitted after successfully creating its ProjectTime entry.
- **FR-023:** System MUST preserve completed timer session information after submission.
- **FR-024:** System MUST prevent unauthorized users from accessing or modifying another employee's timer sessions.
- **FR-025:** System MUST validate timer session information before allowing operations to be completed.
- **FR-026:** System MUST display appropriate error messages when timer operations are invalid.
- **FR-027:** System MUST preserve timer session information if the employee navigates away from the tracking screen or refreshes the application.

---

## Key Entities

- **TimerSession:** Stores an employee's timer session, including TimerSessionID, ProjectRoleAssignmentID, StartTime, EndTime, TotalDuration, Status, and ProjectTimeID (optional).
- **ProjectRoleAssignment:** Identifies the employee's assigned role and rate for a project. A timer session must reference an existing assignment.
- **Employee:** Identifies the employee operating the timer.
- **Project:** Identifies the project for which the employee is tracking time.
- **ProjectTime:** Stores the official time entry created when an employee submits a completed timer session.

---

## Initial Data Model

## Initial Data Model

### TimerSession (New Entity)

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| TimerSession | TimerSessionID | Integer | Primary Key, Unique, Required |
| TimerSession | ProjectRoleAssignmentID | Integer | Foreign Key → ProjectRoleAssignment.ProjectRoleAssignmentID, Required |
| TimerSession | StartTime | DateTime | Required |
| TimerSession | EndTime | DateTime | Optional; populated when timer is stopped |
| TimerSession | TotalDurationSeconds | Integer | Required, Default 0, Must be nonnegative |
| TimerSession | CurrentSegmentStartTime | DateTime | Optional; populated while timer is running |
| TimerSession | Status | String | Required; Running, Paused, Stopped, Submitted |
| TimerSession | ProjectTimeID | Integer | Foreign Key → ProjectTime.ProjectTimeID, Optional, Unique |

### Existing Entities Used

#### ProjectRoleAssignment

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectRoleAssignment | ProjectRoleAssignmentID | Integer | Primary Key |
| ProjectRoleAssignment | ProjectRateID | Integer | Foreign Key → ProjectRate.ProjectRateID |
| ProjectRoleAssignment | EmployeeID | Integer | Foreign Key → Employee.EmployeeID |
| ProjectRoleAssignment | IsActive | Boolean | Required |

#### ProjectTime

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectTime | ProjectTimeID | Integer | Primary Key |
| ProjectTime | ProjectRoleAssignmentID | Integer | Foreign Key → ProjectRoleAssignment.ProjectRoleAssignmentID, Required |
| ProjectTime | Date | Date | Required |
| ProjectTime | Rate | Decimal(10,2) | Required; snapshot of project rate |
| ProjectTime | Hours | Decimal(6,2) | Required, Must be greater than zero |
| ProjectTime | InvoiceLineID | Integer | Foreign Key → InvoiceLine.InvoiceLineID, Optional |
| ProjectTime | Status | String | Required; Draft, Submitted, Approved, Rejected |

### Associations

- **Employee → ProjectRoleAssignment:** One employee can have multiple project role assignments. Each assignment belongs to one employee.
- **ProjectRoleAssignment → TimerSession:** One project role assignment can have multiple timer sessions. Each timer session belongs to one project role assignment.
- **Project → TimerSession:** One project can have multiple timer sessions through its project role assignments. Each timer session tracks time for one project.
- **TimerSession → ProjectTime:** One timer session can create zero or one project time entry. Each project time entry created through a timer session originates from one timer session.

**ProjectTime** ProjectTime is an existing entity maintained by Feature 8. Feature 10 does not create a second ProjectTime table. The ProjectTimeID on TimerSession links the completed timer session to the official time entry created from it.

---

## Gherkin Acceptance Criteria

### US-10.1: Start Time Tracking

#### Scenario: Successfully start time tracking (happy path)
- **Given** the employee is authenticated and active
- **And** the employee has an active project role assignment
- **And** the employee does not have another active timer
- **When** the employee selects an assigned project and starts the timer
- **Then** the system starts tracking time for that project
- **And** the system records the timer's start timestamp
- **And** the timer displays the elapsed time

#### Scenario: Prevent starting a timer for an inactive assignment
- **Given** the employee has an inactive project role assignment
- **When** the employee attempts to start a timer for that assignment
- **Then** the system prevents the timer from starting
- **And** the system displays an appropriate error message

#### Scenario: Prevent starting multiple timers
- **Given** the employee already has an active timer
- **When** the employee attempts to start another timer
- **Then** the system prevents the second timer from starting
- **And** the existing timer continues tracking time

#### Scenario: Prevent inactive employees from tracking time
- **Given** the employee's account is inactive
- **When** the employee attempts to start a timer
- **Then** the system prevents the timer from starting
- **And** the system displays an appropriate error message

### US-10.2: Stop Time Tracking

#### Scenario: Successfully stop an active timer (happy path)
- **Given** the employee has an active timer
- **When** the employee stops the timer
- **Then** the system stops tracking time
- **And** the system records the timer's stop timestamp
- **And** the system calculates the total tracked duration
- **And** the tracked time is available for review before submission

#### Scenario: Prevent stopping a timer that is not active
- **Given** the employee does not have an active timer
- **When** the employee attempts to stop a timer
- **Then** the system prevents the operation
- **And** the system displays an appropriate error message

#### Scenario: Stop a paused timer
- **Given** the employee has a paused timer
- **When** the employee stops the timer
- **Then** the system stops the timer
- **And** the system preserves the accumulated tracked duration
- **And** the paused duration is excluded from the total tracked time

### US-10.3: Pause Time Tracking

#### Scenario: Successfully pause an active timer (happy path)
- **Given** the employee has an active timer
- **When** the employee pauses the timer
- **Then** the system pauses time tracking
- **And** the system records the pause timestamp
- **And** the system preserves the accumulated tracked duration

#### Scenario: Prevent pausing a timer that is not active
- **Given** the employee does not have an active timer
- **When** the employee attempts to pause time tracking
- **Then** the system prevents the operation
- **And** the system displays an appropriate error message

### US-10.4: Resume Time Tracking

#### Scenario: Successfully resume a paused timer (happy path)
- **Given** the employee has a paused timer
- **When** the employee resumes time tracking
- **Then** the system resumes the timer
- **And** the system records the resume timestamp
- **And** the system continues accumulating tracked time from the previous duration

#### Scenario: Prevent resuming a timer that is not paused
- **Given** the employee does not have a paused timer
- **When** the employee attempts to resume time tracking
- **Then** the system prevents the operation
- **And** the system displays an appropriate error message

### US-10.5: Submit Tracked Time

#### Scenario: Successfully submit tracked time (happy path)
- **Given** the employee has a completed timer
- **And** the tracked duration is greater than zero
- **And** the employee reviews the tracked time
- **When** the employee submits the tracked time
- **Then** the system creates a Draft ProjectTime entry in Feature 8
- **And** the entry contains the selected project role assignment and tracked date
- **And** the entry contains the calculated tracked duration
- **And** the entry is available for the employee to submit for approval through Feature 8

#### Scenario: Prevent submitting an active timer
- **Given** the employee has an active timer
- **When** the employee attempts to submit the tracked time
- **Then** the system prevents submission
- **And** the system instructs the employee to stop the timer first

#### Scenario: Prevent submitting a timer with zero tracked duration
- **Given** the employee has a completed timer
- **And** the tracked duration is zero
- **When** the employee attempts to submit the tracked time
- **Then** the system prevents submission
- **And** the system displays an appropriate error message

#### Scenario: Prevent submitting the same tracked time more than once
- **Given** the employee has already submitted a completed timer
- **When** the employee attempts to submit the same tracked time again
- **Then** the system prevents creating a duplicate ProjectTime entry
- **And** the existing ProjectTime entry remains unchanged

#### Scenario: Preserve tracked time after submission
- **Given** the employee has successfully submitted tracked time
- **When** the employee views the completed timer
- **Then** the system displays the submitted status
- **And** the system preserves the original tracked duration

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Employees can view their own timer sessions and their tracking statuses. |
| **Write scope** | Employees can start, pause, resume, and stop their own timer sessions. |
| **Create scope** | Active employees can create timer sessions for their active project role assignments. |
| **Access restrictions** | Employees cannot access or modify timer sessions belonging to other employees. Inactive employees cannot start new timer sessions. |
| **UI scope** | Employees can view their current timer, assigned projects, completed timer sessions, tracked durations, and submission statuses. |
| **Implementation** | Authorization and ownership checks MUST be enforced by the backend/API. The system must identify the employee through their authenticated account rather than accepting an arbitrary EmployeeID from the client. |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/timer-sessions` | Yes | Retrieve the authenticated employee's timer sessions. |
| GET | `/api/timer-sessions/current` | Yes | Retrieve the employee's current unfinished timer session, if one exists. |
| GET | `/api/timer-sessions/{timerSessionID}` | Yes | Retrieve a specific timer session belonging to the employee. |
| POST | `/api/timer-sessions` | Yes | Start a new timer session. |
| PATCH | `/api/timer-sessions/{timerSessionID}/pause` | Yes | Pause an active timer. |
| PATCH | `/api/timer-sessions/{timerSessionID}/resume` | Yes | Resume a paused timer. |
| PATCH | `/api/timer-sessions/{timerSessionID}/stop` | Yes | Stop an active or paused timer. |
| POST | `/api/timer-sessions/{timerSessionID}/submit` | Yes | Create a Draft ProjectTime entry from a completed timer session. |

**Start Timer Request Body:**

```json
{
  "projectRoleAssignmentID": 1
}
```

**Start Timer Response:**

```json
{
  "timerSessionID": 1,
  "projectRoleAssignmentID": 1,
  "startTime": "2026-12-07T09:00:00",
  "endTime": null,
  "totalDurationSeconds": 0,
  "status": "Running",
  "projectTimeID": null
}
```

**Submit Timer Response:**

```json
{
  "timerSessionID": 1,
  "projectTimeID": 25,
  "totalDurationSeconds": 3600,
  "status": "Submitted",
  "projectTimeStatus": "Draft"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or the timer operation is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or modify the timer session. |
| 404 | The requested timer session or project role assignment does not exist. |
| 409 | An employee already has an unfinished timer, the timer is in an invalid state, or the session has already been submitted. |

**Additional API Rules:**

- The backend MUST generate StartTime, EndTime, and duration values. Clients must not determine or submit authoritative timer timestamps or durations.
- Timer operations MUST verify the timer session's current status before changing it.
- Submitting a timer session MUST create the ProjectTime entry and update the TimerSession status in one database transaction.
- The ProjectTime rate MUST be determined and snapshotted using Feature 8's existing rules.

---

## Screen Requirements

### Employee Time Tracker — Route: `/time-tracker`

- **Purpose:** Allows employees to track time spent working on their assigned projects.
- **Display:**
  - Current timer status.
  - Selected project and assigned role.
  - Elapsed tracked duration.
  - Start timestamp.
  - Completed timer sessions and their submission statuses.
- **Primary actions:**
  - **Start Timer:** Starts tracking time for a selected assigned project.
  - **Pause Timer:** Pauses an active timer.
  - **Resume Timer:** Resumes a paused timer.
  - **Stop Timer:** Stops an active or paused timer.
  - **Submit Time:** Creates a Draft ProjectTime entry from a completed timer session.
- **Input fields:**
  - Project role assignment selector.
- **Dialogs:**
  - Confirmation before submitting completed tracked time, if required by the application design.
- **Empty state:** "You do not have an active timer. Select an assigned project to start tracking time."
- **Loading state:** Display a loading indicator while timer session information is retrieved or an operation is processed.
- **Error state:** Display an appropriate error message when a timer operation fails or the employee does not have an eligible project assignment.

---

## Definition of Done

- [ ] Active employees can start a timer for an active project role assignment.
- [ ] Employees cannot start multiple unfinished timer sessions.
- [ ] Inactive employees cannot start timer sessions.
- [ ] Employees can pause an active timer.
- [ ] Employees can resume a paused timer.
- [ ] Employees can stop an active or paused timer.
- [ ] The system accurately calculates tracked duration.
- [ ] Paused periods are excluded from tracked duration.
- [ ] Timer sessions and their statuses are preserved.
- [ ] Employees can view their own timer sessions.
- [ ] Employees can review completed timer sessions before submission.
- [ ] Employees cannot submit active or zero-duration timer sessions.
- [ ] Submitting a completed timer creates a Draft ProjectTime entry in Feature 8.
- [ ] The created ProjectTime entry references the correct project role assignment.
- [ ] The created ProjectTime entry receives the tracked date and duration.
- [ ] Each timer session can create no more than one ProjectTime entry.
- [ ] Successfully submitted timer sessions cannot be submitted again.
- [ ] Timer sessions remain preserved after submission.
- [ ] Employees cannot access or modify another employee's timer sessions.
- [ ] Invalid timer operations display appropriate error messages.
- [ ] API endpoints are implemented and tested.
- [ ] Employee Time Tracker screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

---

## Out of Scope

- Managing employee information or employee status.
- Managing projects and project statuses.
- Managing project rates and project role assignments.
- Manually creating, updating, or deleting official project time entries.
- Submitting official project time entries for approval.
- Approving or rejecting project time entries.
- Associating approved project time entries with invoice lines.
- Creating, updating, or deleting invoices and invoice lines.
- Generating formatted invoice documents or PDFs.
- Payroll processing and employee compensation calculations.
- Employee attendance, scheduling, or leave management.
- Editing completed timer sessions after submission.