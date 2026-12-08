# Feature: Maintain Project

**Feature ID:** 5

**Branch pattern:** `feature/feature-5-maintain-project`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain Project Information

**Depends On:** feature-1, feature-2, feature-3, feature-4

---

### US-5.1: Create a Project

**As a** Company Admin

**I want to** create a new project for a client

**So that** the company can organize and manage software development work for its clients.

### US-5.2: Update Project Information

**As a** Company Admin

**I want to** update existing project information

**So that** the company can keep project details accurate and ensure employees have the information they need to complete their work.

### US-5.3: Deactivate a Project

**As a** Company Admin

**I want to** deactivate projects that are no longer being actively worked on

**So that** the company can distinguish active projects from inactive projects while preserving historical project records.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain project information.
- **FR-002:** System MUST allow an authorized admin to create and update information about projects.
- **FR-003:** Project MUST include: ProjectID, ProjectName, ClientID, StartDate, EstimatedEndDate, InitialBudget, RevisedBudget, Status.
- **FR-004:** System MUST associate each project with an existing client.
- **FR-005:** System MUST support the following project statuses: Not Started, In Progress, Finished, On Hold.
- **FR-006:** System MUST ensure EstimatedEndDate is not earlier than StartDate.
- **FR-007:** System MUST prevent InitialBudget and RevisedBudget from being negative.
- **FR-008:** System MUST save information about projects.
- **FR-009:** System MUST display project information.
- **FR-010:** System MUST allow authorized users to view project-specific rates, employee assignments, time entries, and invoices associated with a project.
- **FR-011:** System MUST preserve project records associated with existing time entries and invoices.
- **FR-012:** System MUST validate project information before allowing it to be saved.
- **FR-013:** System MUST only allow authorized users to maintain project information.
- **FR-014:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **Project:** Represents a software development project managed by the company for a client. Includes ProjectID, ProjectName, ClientID, StartDate, EstimatedEndDate, InitialBudget, RevisedBudget, Status, and Active/Inactive designation.

- **Client:** Represents the customer receiving software development services. A client can have multiple projects, but each project belongs to one client. Projects must be associated with an existing Active client.

- **Company:** Represents the software development company that manages projects and maintains project information. One company can manage multiple projects.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Project | ProjectID | Integer | Primary Key, Unique, Required |
| Project | ProjectName | String | Required |
| Project | ClientID | Integer | Foreign Key → Client.ClientID, Required |
| Project | StartDate | Date | Required |
| Project | EstimatedEndDate | Date | Required |
| Project | InitialBudget | Decimal(10,2) | Required, Non-negative |
| Project | RevisedBudget | Decimal(10,2) | Optional, Non-negative |
| Project | Status | String | Required |
| Project | IsActive | Boolean | Required, defaults to true |

### Associations

- **Company → Project:** One company can manage multiple projects. Each project is managed by the company.

- **Client → Project:** One client can have multiple projects, but each project belongs to one client. Project references Client through ClientID.

- **Project → ProjectRate:** One project can have multiple project-specific rates. Each ProjectRate belongs to one project. ProjectRate management is handled separately.

- **Project → ProjectRoleAssignment:** One project can have multiple employee role assignments. Each assignment belongs to one project. Employee assignments are managed separately.

- **Project → ProjectTime:** One project can have multiple time entries. Each time entry is associated with a project through its project role assignment.

- **Project → Invoice:** One project can be associated with multiple invoices. Each invoice belongs to one project. Invoice management is handled separately.
---

## Gherkin Acceptance Criteria

### US-5.1: Create a Project

#### Scenario: Successfully create a new project (happy path)

- **Given** an authenticated Company Admin is viewing the Project Management screen
- **And** an Active client exists in the system
- **When** the Company Admin enters the required project information
- **And** the Company Admin selects the client associated with the project
- **And** the Company Admin submits the new project
- **Then** the system validates the project information
- **And** the system assigns a unique ProjectID
- **And** the system sets the project status to Not Started by default
- **And** the system sets the project Active/Inactive designation to Active by default
- **And** the system saves the new project
- **And** the new project is displayed in the project list

#### Scenario: Create a project with invalid information (failure / edge)

- **Given** an authenticated Company Admin is viewing the Project Management screen
- **When** the Company Admin leaves a required field empty or enters invalid information
- **And** the Company Admin submits the new project
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid project is not saved
- **And** the Company Admin can correct the information and try again

#### Scenario: Create a project for an inactive client (failure / edge)

- **Given** an authenticated Company Admin is viewing the Project Management screen
- **And** an Inactive client exists in the system
- **When** the Company Admin attempts to create a project for that client
- **Then** the system prevents the inactive client from being selected
- **And** the system does not create the project

### US-5.2: Update Project Information

#### Scenario: Successfully update an existing project (happy path)

- **Given** an existing Active project is available in the system
- **And** an authenticated Company Admin is viewing the Project Management screen
- **When** the Company Admin selects the project for editing
- **And** the Company Admin changes the project's information
- **And** the Company Admin submits the changes
- **Then** the system validates the updated information
- **And** the system saves the updated project information
- **And** the updated project is displayed in the project list
- **And** existing project records and historical time entries remain unchanged

#### Scenario: Update a project with invalid information (failure / edge)

- **Given** an existing project is available in the system
- **And** an authenticated Company Admin is editing the project
- **When** the Company Admin removes a required field or enters invalid information
- **And** the Company Admin submits the changes
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid changes are not saved
- **And** the original project information remains unchanged

### US-5.3: Deactivate a Project

#### Scenario: Successfully deactivate an existing project (happy path)

- **Given** an existing Active project is available in the system
- **And** the project may be associated with employee assignments or historical time entries
- **And** an authenticated Company Admin is viewing the Project Management screen
- **When** the Company Admin selects the project for deactivation
- **And** the Company Admin confirms the deactivation
- **Then** the system changes the project's Active/Inactive designation to Inactive
- **And** the project is no longer available for new work assignments
- **And** existing project assignments and historical time entries are preserved
- **And** the inactive project remains available for administrative viewing

#### Scenario: Cancel project deactivation (failure / edge)

- **Given** an existing Active project is available in the system
- **And** an authenticated Company Admin has selected the project for deactivation
- **When** the Company Admin cancels the deactivation
- **Then** the system cancels the deactivation operation
- **And** the project remains Active
- **And** the project remains available for new work assignments

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authenticated Company Admins can view all project records, including Active and Inactive projects. |
| **Write scope** | Only authenticated Company Admins can update existing project information. |
| **Create scope** | Only authenticated Company Admins can create project records. |
| **Deactivation scope** | Only authenticated Company Admins can deactivate Active projects. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or deactivate project records. |
| **UI scope** | Company Admins can view and maintain ProjectID, ProjectName, ClientID, StartDate, EstimatedEndDate, InitialBudget, RevisedBudget, Status, and IsActive. |
| **Implementation** | Authorization must be enforced by the backend/API. Projects must be associated with an existing Active client when created. Deactivated projects cannot be used for new employee assignments. Existing project assignments, time entries, and invoices must be preserved when a project becomes Inactive. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/projects` | Yes | Retrieve all project records, including Active and Inactive projects. |
| `GET` | `/api/projects/{projectID}` | Yes | Retrieve a specific project record. |
| `POST` | `/api/projects` | Yes | Create a new project record. |
| `PUT` | `/api/projects/{projectID}` | Yes | Update existing project information. |
| `PATCH` | `/api/projects/{projectID}/deactivate` | Yes | Mark an existing project as Inactive. |

**Create / Update Request Body:**

```json
{
  "projectName": "Client Website Development",
  "clientID": 1,
  "startDate": "2026-12-07",
  "estimatedEndDate": "2027-06-30",
  "initialBudget": 25000.00,
  "revisedBudget": 30000.00,
  "status": "Not Started"
}
```

**Response:**

```json
{
  "projectID": 1,
  "projectName": "Client Website Development",
  "clientID": 1,
  "startDate": "2026-12-07",
  "estimatedEndDate": "2027-06-30",
  "initialBudget": 25000.00,
  "revisedBudget": 30000.00,
  "status": "Not Started",
  "isActive": true
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing, dates are invalid, budgets are negative, or the project status is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to create, update, or deactivate project information. |
| 404 | Project or associated client record does not exist. |
| 409 | The associated client is Inactive or a conflicting system condition prevents the requested operation. |

## Screen Requirements

### View: Project Management — Route: `/projects`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and deactivate project records.
- **Display:** Display a table containing ProjectID, ProjectName, ClientName, StartDate, EstimatedEndDate, InitialBudget, RevisedBudget, Status, and Active/Inactive designation.
- **Primary actions:** **Add Project** to create a new project; **Edit** to modify an existing Active project; **Deactivate** to change an Active project's designation to Inactive.
- **Input fields:**
  - ProjectName (required)
  - ClientID (required, selected from existing Active clients)
  - StartDate (required)
  - EstimatedEndDate (required, cannot be earlier than StartDate)
  - InitialBudget (required, non-negative)
  - RevisedBudget (optional, non-negative)
  - Status (required; Not Started, In Progress, Finished, or On Hold)
- **Dialogs:** Display a confirmation dialog before deactivating a project. Display a confirmation dialog before saving project changes.
- **Empty state:** "No projects have been added. Select Add Project to create a project."
- **Loading state:** Display a loading indicator while project records are being retrieved or saved.
- **Error state:** Display an error message when required information is missing, dates are invalid, budgets are negative, the selected client is Inactive, or the project cannot be saved or deactivated.
- **Additional behavior:**
  - Display both Active and Inactive projects.
  - Allow administrators to filter projects by client, project status, and Active/Inactive designation.
  - Prevent Inactive clients from being selected when creating a new project.
  - Prevent Inactive projects from being used for new employee assignments.
  - Preserve existing project assignments, time entries, and invoices when a project becomes Inactive.
  - Inactive projects cannot be edited or reactivated through this feature.

## Definition of Done

- [ ] Company Admin can create new project records.
- [ ] Company Admin can view all Active and Inactive project records.
- [ ] Company Admin can view individual project records.
- [ ] Company Admin can update existing Active project information.
- [ ] Company Admin can deactivate Active projects.
- [ ] New projects default to Not Started status.
- [ ] New projects default to Active designation.
- [ ] Each project must be associated with an existing Active client.
- [ ] Project status can only be Not Started, In Progress, Finished, or On Hold.
- [ ] EstimatedEndDate cannot be earlier than StartDate.
- [ ] InitialBudget and RevisedBudget cannot be negative.
- [ ] Required project fields are validated before saving.
- [ ] Invalid project information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Inactive projects cannot be used for new employee assignments.
- [ ] Existing project assignments are preserved when a project becomes Inactive.
- [ ] Historical time entries associated with inactive projects are preserved.
- [ ] Existing invoices associated with inactive projects are preserved.
- [ ] Unauthorized users cannot create, update, or deactivate project records.
- [ ] API endpoints are implemented and tested.
- [ ] Project Management screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing company information.
- Managing employee information.
- Managing role information and standard billing rates.
- Managing client information.
- Creating or maintaining project-specific rates.
- Assigning employees to project roles.
- Creating, submitting, approving, or editing project time entries.
- Generating, maintaining, or editing invoices.
- Managing employee payroll, salaries, or benefits.
- Managing client authentication credentials or login accounts.
- Permanently deleting projects associated with existing records.
- Reactivating previously deactivated projects.