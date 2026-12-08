# Feature: Maintain Project Time

**Feature ID:** 8

**Branch pattern:** `feature/feature-8-maintain-project-time`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain Project Time 

**Depends On:** feature-1, feature-2, feature-3, feature-4, feature-5, feature-6, feature-7

---

## User Stories

### US-8.1: Create Time Entry

**As an** Employee

**I want to** create a time entry for an assigned project role

**So that** the time I spend working on a project is recorded for compensation.

### US-8.2: Update Time Entry

**As an** Employee

**I want to** update an existing time entry

**So that** the recorded time and work description remain accurate.

### US-8.3: Delete Inaccurate Time Entry

**As an** Employee

**I want to** delete an inaccurate time entry

**So that** incorrect time is not included in the approval or invoicing process.

### US-8.4: Approve Time Entry

**As a** Company Admin

**I want to** review and approve submitted time entries

**So that** only approved time is available for invoicing.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain project time information.
- **FR-002:** System MUST allow employees to create and manage time entries for projects to which they are assigned.
- **FR-003:** - **FR-003:** Project Time MUST include: ProjectTimeID, Date, Rate, Hours, InvoiceLineID, ProjectRoleAssignmentID, Status, and optional RejectionReason.
- **FR-004:** System MUST associate each time entry with an existing project.
- **FR-005:** System MUST associate each time entry with an existing Project Role Assignment.
- **FR-006:** System MUST require Hours to be greater than zero.
- **FR-007:** System MUST allow employees to save time entries as drafts.
- **FR-008:** System MUST require employees to submit time entries for approval.
- **FR-009:** System MUST allow authorized users to review, approve, or reject submitted time entries.
- **FR-010:** System MUST allow rejected time entries to be corrected and resubmitted by active employees.
- **FR-011:** System MUST prevent inactive employees from submitting or editing time entries.
- **FR-012:** System MUST prevent time entries from being included in more than one invoice.
- **FR-013:** System MUST associate invoiced time entries with their corresponding InvoiceLineID.
- **FR-014:** System MUST save project time information.
- **FR-015:** System MUST display project time information.
- **FR-016:** System MUST validate project time information before allowing it to be saved.
- **FR-017:** System MUST only allow authorized users and the associated active employee to maintain time entries.
- **FR-018:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **ProjectTime:** Represents the time an employee records for work performed on a project. Includes ProjectTimeID, ProjectRoleAssignmentID, Date, Hours, Status, and optional InvoiceLineID. Each time entry retains the rate that was active when it was created.

- **ProjectRoleAssignment:** Identifies the employee and project-specific role associated with a time entry. Each time entry must reference an existing project role assignment.

- **Employee:** Represents the employee who records the time. Only active employees can create, edit, or submit time entries.

- **Project:** Represents the project for which time is recorded. Each time entry is associated with a project through its ProjectRoleAssignment.

- **InvoiceLine:** Represents an invoice line associated with one or more time entries. A time entry may be associated with at most one invoice line.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectTime | ProjectTimeID | Integer | Primary Key, Unique, Required |
| ProjectTime | Date | Date | Required |
| ProjectTime | Rate | Decimal(10,2) | Required, Non-negative; stores the rate at the time the entry is created |
| ProjectTime | Hours | Decimal(6,2) | Required, Must be greater than zero |
| ProjectTime | InvoiceLineID | Integer | Foreign Key → InvoiceLine.InvoiceLineID, Optional |
| ProjectTime | ProjectRoleAssignmentID | Integer | Foreign Key → ProjectRoleAssignment.ProjectRoleAssignmentID, Required |
| ProjectTime | Status | String | Required; Draft, Submitted, Approved, or Rejected |
| ProjectTime | RejectionReason | String | Optional; populated when a time entry is rejected |


### Associations

- **ProjectRoleAssignment → ProjectTime:** One Project Role Assignment can have many time entries. Each time entry must belong to exactly one Project Role Assignment.

- **ProjectTime → InvoiceLine:** One Invoice Line can contain many time entries. Each time entry can belong to zero or one Invoice Line. The InvoiceLineID is optional until the time entry is invoiced.

- **Employee → ProjectTime:** One Employee can have many time entries through their Project Role Assignments. Each time entry is recorded by one Employee, identified through its ProjectRoleAssignment.

- **Project → ProjectTime:** One Project can have many time entries through its Project Rates and Project Role Assignments. Each time entry belongs to one Project through that relationship.

---

## Gherkin Acceptance Criteria

### US-8.1: Create Time Entry

#### Scenario: Successfully create a time entry (happy path)

- **Given** an authenticated active Employee
- **And** the Employee has an active Project Role Assignment
- **When** the Employee enters a valid Date and Hours
- **And** saves the time entry
- **Then** the system creates a new ProjectTime record
- **And** associates it with the Employee's Project Role Assignment
- **And** stores the rate associated with the assignment at the time of creation
- **And** sets the time entry Status to Draft
- **And** displays the newly created time entry.

#### Scenario: Create a time entry with invalid information (failure / edge)

- **Given** an authenticated active Employee
- **When** the Employee enters missing or invalid required information
- **And** attempts to save the time entry
- **Then** the system displays an appropriate validation error
- **And** does not save the invalid time entry
- **And** allows the Employee to correct the information.

#### Scenario: Prevent time entry creation for inactive assignments

- **Given** an authenticated active Employee
- **And** the Employee has an inactive Project Role Assignment
- **When** the Employee attempts to create a time entry using that assignment
- **Then** the system rejects the request
- **And** does not create the time entry.

#### Scenario: Prevent inactive employees from creating time entries

- **Given** an Employee with an Inactive status
- **When** the Employee attempts to create a time entry
- **Then** the system rejects the request
- **And** does not create the time entry.

### US-8.2: Update Time Entry

#### Scenario: Successfully update a draft time entry (happy path)

- **Given** an authenticated active Employee
- **And** the Employee has an existing Draft time entry
- **When** the Employee updates the Date or Hours
- **And** saves the changes
- **Then** the system validates the updated information
- **And** saves the changes to the existing time entry
- **And** displays the updated time entry.

#### Scenario: Prevent editing a submitted time entry

- **Given** an authenticated active Employee
- **And** the Employee has submitted a time entry for approval
- **When** the Employee attempts to update the time entry
- **Then** the system rejects the update
- **And** preserves the submitted time entry without changes.

#### Scenario: Update a rejected time entry

- **Given** an authenticated active Employee
- **And** the Employee has a rejected time entry
- **When** the Employee corrects the Date or Hours
- **And** saves the changes
- **Then** the system saves the updated information
- **And** allows the Employee to resubmit the time entry for approval.

#### Scenario: Prevent inactive employees from editing time entries

- **Given** an Employee with an Inactive status
- **And** the Employee has an existing time entry
- **When** the Employee attempts to update the time entry
- **Then** the system rejects the update
- **And** preserves the existing time entry without changes.

### US-8.3: Delete Inaccurate Time Entry

#### Scenario: Successfully delete a draft time entry (happy path)

- **Given** an authenticated active Employee
- **And** the Employee has an existing Draft time entry
- **When** the Employee selects the delete action
- **And** confirms the deletion
- **Then** the system deletes the time entry
- **And** the deleted time entry is no longer available for approval or invoicing.

#### Scenario: Prevent deletion of a submitted time entry

- **Given** an authenticated active Employee
- **And** the Employee has submitted a time entry for approval
- **When** the Employee attempts to delete the time entry
- **Then** the system rejects the deletion
- **And** preserves the submitted time entry.

#### Scenario: Prevent deletion of an approved or invoiced time entry

- **Given** an authenticated active Employee
- **And** the Employee has an approved or invoiced time entry
- **When** the Employee attempts to delete the time entry
- **Then** the system rejects the deletion
- **And** preserves the time entry and its associated historical records.

### US-8.4: Approve Time Entry

#### Scenario: Successfully approve a submitted time entry (happy path)

- **Given** an authenticated Company Admin
- **And** an Employee has submitted a valid time entry
- **When** the Company Admin reviews the time entry
- **And** approves it
- **Then** the system changes the time entry Status to Approved
- **And** prevents the Employee from editing or deleting the approved time entry
- **And** makes the approved time entry available for invoicing.

#### Scenario: Reject a submitted time entry

- **Given** an authenticated Company Admin
- **And** an Employee has submitted a time entry
- **When** the Company Admin reviews the time entry
- **And** rejects it
- **Then** the system changes the time entry Status to Rejected
- **And** records the rejection reason
- **And** allows the Employee to correct and resubmit the time entry.

#### Scenario: Prevent approval of a draft time entry

- **Given** an authenticated Company Admin
- **And** an Employee has an existing Draft time entry
- **When** the Company Admin attempts to approve the time entry
- **Then** the system rejects the approval
- **And** leaves the time entry Status as Draft.

#### Scenario: Prevent unauthorized approval

- **Given** an authenticated user who is not a Company Admin
- **And** an Employee has submitted a time entry
- **When** the user attempts to approve or reject the time entry
- **Then** the system denies the action
- **And** leaves the time entry Status unchanged.

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Employees can view their own time entries. Company Admins can view all project time entries across the company. |
| **Write scope** | Active Employees can update their own Draft or Rejected time entries. Company Admins can approve or reject submitted time entries. |
| **Create scope** | Active Employees can create time entries for their own active Project Role Assignments. |
| **Access restrictions** | Employees cannot view or modify another employee's time entries. Employees cannot modify Submitted, Approved, or Invoiced time entries. Only Company Admins can approve or reject submitted time entries. |
| **Submission restrictions** | Only active Employees can submit time entries. Inactive Employees cannot create, edit, or submit time entries. |
| **Assignment restrictions** | Employees can only create time entries using their own active Project Role Assignments. Inactive assignments cannot be used for new time entries. |
| **Historical records** | Approved and invoiced time entries must be preserved. Changes to project rates must not modify the rate stored on existing time entries. |
| **Implementation** | Authorization and ownership checks MUST be enforced by the backend/API. Users must authenticate before accessing or maintaining project time information. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/project-time` | Yes | Retrieve time entries. Employees receive only their own entries; Company Admins can retrieve all entries. |
| `GET` | `/api/project-time/{projectTimeID}` | Yes | Retrieve an individual time entry if the user is authorized to access it. |
| `POST` | `/api/project-time` | Yes | Create a new Draft time entry. |
| `PUT` | `/api/project-time/{projectTimeID}` | Yes | Update an existing Draft or Rejected time entry. |
| `DELETE` | `/api/project-time/{projectTimeID}` | Yes | Delete an existing Draft time entry. |
| `POST` | `/api/project-time/{projectTimeID}/submit` | Yes | Submit a time entry for Company Admin approval. |
| `PATCH` | `/api/project-time/{projectTimeID}/approve` | Yes | Approve a submitted time entry. Company Admin only. |
| `PATCH` | `/api/project-time/{projectTimeID}/reject` | Yes | Reject a submitted time entry. Company Admin only. |

**Create Request Body:**

```json
{
  "projectRoleAssignmentID": 1,
  "date": "2026-12-07",
  "hours": 8.00
}
```

**Response:**

```json
{
  "projectTimeID": 1,
  "projectRoleAssignmentID": 1,
  "date": "2026-12-07",
  "rate": 75.00,
  "hours": 8.00,
  "invoiceLineID": null,
  "status": "Draft"
}
```

**Update Request Body:**
{
  "date": "2026-12-08",
  "hours": 7.50
}

**Reject Request Body:**
{
  "rejectionReason": "Incorrect number of hours recorded."
}

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or time entry information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or maintain the requested time entry.|
| 404 | The requested time entry or Project Role Assignment does not exist. |
| 409 | The time entry cannot be modified, deleted, submitted, approved, or rejected because of its current status or an inactive employee or assignment. |

## Screen Requirements

### Employee Time Entries — Route: `/project-time`

- **Purpose:** Allows active Employees to view, create, update, delete, and submit their own project time entries.
- **Display:** ProjectTimeID, Project Name, Role Name, Date, Hours, Rate, and Status.
- **Primary actions:** **Create Time Entry** to create a new Draft entry; **Save** to create or update an entry; **Edit** to update Draft or Rejected entries; **Delete** to delete Draft entries; **Submit** to submit entries for approval; **View** to view entry details.
- **Input fields:**
  - Project Role Assignment: Dropdown containing the Employee's active project role assignments.
  - Date: Date the work was performed.
  - Hours: Number of hours worked; must be greater than zero.
- **Dialogs:** Confirmation dialog before deleting or submitting a time entry.
- **Editing restrictions:** Employees can only edit Draft or Rejected entries. Submitted, Approved, and Invoiced entries cannot be edited or deleted by Employees.
- **Empty state:** "No time entries found. Create a time entry to begin recording project work."
- **Loading state:** Display a loading indicator while time entries are being retrieved or saved.
- **Error state:** Display an error message when information is invalid or an operation cannot be completed.

### Admin Time Entry Review — Route: `/project-time/review`

- **Purpose:** Allows Company Admins to view, review, approve, and reject employee-submitted time entries.
- **Display:** ProjectTimeID, Employee Name, Project Name, Role Name, Date, Hours, Rate, and Status.
- **Primary actions:** **View** to review a time entry; **Approve** to approve a submitted time entry; **Reject** to reject a submitted time entry.
- **Input fields:** Rejection Reason when rejecting a time entry.
- **Dialogs:** Confirmation dialog before approving or rejecting a time entry.
- **Empty state:** "No submitted time entries are waiting for approval."
- **Loading state:** Display a loading indicator while time entries are being retrieved or updated.
- **Error state:** Display an error message when an approval or rejection cannot be completed.

## Definition of Done

- [ ] Active Employees can create Draft time entries for their own active Project Role Assignments.
- [ ] Active Employees can view their own time entries.
- [ ] Active Employees can update their own Draft and Rejected time entries.
- [ ] Active Employees can delete their own Draft time entries.
- [ ] Active Employees can submit time entries for approval.
- [ ] Inactive Employees cannot create, edit, or submit time entries.
- [ ] Employees cannot access or modify another Employee's time entries.
- [ ] Time entries must reference an existing Project Role Assignment.
- [ ] Time entries cannot be created using inactive Project Role Assignments.
- [ ] Required fields are validated before saving.
- [ ] Hours must be greater than zero.
- [ ] The rate associated with the Project Role Assignment is stored when the time entry is created.
- [ ] Changes to project-specific rates do not modify existing time entry rates.
- [ ] Company Admins can view submitted time entries across the company.
- [ ] Company Admins can approve or reject submitted time entries.
- [ ] Rejected time entries include a rejection reason.
- [ ] Active Employees can correct and resubmit rejected time entries.
- [ ] Employees cannot edit or delete submitted, approved, or invoiced time entries.
- [ ] Approved time entries are available for invoicing.
- [ ] A time entry can be associated with no more than one InvoiceLine.
- [ ] Invoiced time entries retain their historical information.
- [ ] Appropriate error messages are displayed for invalid operations.
- [ ] Unauthorized users cannot perform restricted operations.
- [ ] Employee Time Entries screen is implemented.
- [ ] Admin Time Entry Review screen is implemented.
- [ ] API endpoints are implemented and tested.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing Company information.
- Managing Employee information and employment status.
- Managing Roles and standard rates.
- Managing Client information.
- Managing Project information and project status.
- Managing Project Rates.
- Managing Project Role Assignments.
- Creating, updating, or maintaining invoices and Invoice Lines.
- Generating, editing, or sending invoices.
- Payroll processing and employee compensation payments.
- Employee authentication account creation and management.
- Permanent deletion of approved or invoiced time entries.
- Editing or deleting approved time entries.