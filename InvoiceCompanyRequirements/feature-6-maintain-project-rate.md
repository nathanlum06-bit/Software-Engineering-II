# Feature: Maintain Project Rate

**Feature ID:** 6

**Branch pattern:** `feature/feature-6-maintain-project-rate`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain Project Rates 

**Depends On:** feature-1, feature-2, feature-3, feature-4, feature-5

---

## User Stories

### US-6.1: Create a Project Rate

**As a** Company Admin

**I want to** create a project-specific rate for a role

**So that** the company can charge clients the appropriate rate for work performed on their projects.

### US-6.2: Update a Project Rate

**As a** Company Admin

**I want to** update an existing project-specific rate

**So that** the company can keep rates accurate for future work performed on the project.

### US-6.3: Deactivate a Project Rate

**As a** Company Admin

**I want to** deactivate a project-specific rate

**So that** the company can prevent the rate from being used for new work while preserving historical records.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain project-specific rate information.
- **FR-002:** System MUST allow an authorized admin to create and update project-specific rates.
- **FR-003:** Project Rate MUST include: ProjectRateID, RoleID, ProjectID, Rate.
- **FR-004:** System MUST associate each project rate with an existing role and project.
- **FR-005:** System MUST allow a project to have multiple rates for different roles.
- **FR-006:** System MUST allow a role to have different rates across different projects.
- **FR-007:** System MUST prevent rates from being negative.
- **FR-008:** System MUST apply updated rates only to new time records created after the rate change.
- **FR-009:** System MUST save project rate information.
- **FR-010:** System MUST display project rate information.
- **FR-011:** System MUST preserve project rate records associated with existing project role assignments.
- **FR-012:** System MUST validate project rate information before allowing it to be saved.
- **FR-013:** System MUST only allow authorized users to maintain project rates.
- **FR-014:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **[Entity Name]:** [Description of the entity and its purpose. Include its primary attributes.]
- **[Related Entity]:** [Description of related entity and its relationship to the primary entity.]

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectRate | ProjectRateID | Integer | Primary Key, Unique, Required |
| ProjectRate | RoleID | Integer | Foreign Key → Role.RoleID, Required |
| ProjectRate | ProjectID | Integer | Foreign Key → Project.ProjectID, Required |
| ProjectRate | Rate | Decimal(10,2) | Required, Non-negative |

### Associations

- **[Entity A] → [Entity B]:** [Describe the relationship, including one-to-one, one-to-many, or many-to-many, and how the entities are connected.]

---

## Gherkin Acceptance Criteria

### US-6.1: Create a Project Rate

#### Scenario: Successfully create a project rate (happy path)

- **Given** an authenticated Company Admin is viewing the Project Rate Management screen
- **And** an Active project exists in the system
- **And** an Active role exists in the system
- **When** the Company Admin selects the project and role
- **And** the Company Admin enters a valid project-specific rate
- **And** the Company Admin submits the new project rate
- **Then** the system validates the project rate information
- **And** the system assigns a unique ProjectRateID
- **And** the system associates the project rate with the selected project and role
- **And** the system sets the project rate designation to Active by default
- **And** the system saves the new project rate
- **And** the new project rate is displayed in the project rate list

#### Scenario: Create a project rate with invalid information (failure / edge)

- **Given** an authenticated Company Admin is viewing the Project Rate Management screen
- **When** the Company Admin leaves a required field empty or enters an invalid rate
- **And** the Company Admin submits the new project rate
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid project rate is not saved
- **And** the Company Admin can correct the information and try again

#### Scenario: Create a project rate for an inactive project or role (failure / edge)

- **Given** an authenticated Company Admin is viewing the Project Rate Management screen
- **And** an Inactive project or role exists in the system
- **When** the Company Admin attempts to create a project rate using the inactive project or role
- **Then** the system prevents the inactive project or role from being selected
- **And** the system does not create the project rate

### US-6.2: Update a Project Rate

#### Scenario: Successfully update an existing project rate (happy path)

- **Given** an existing Active project rate is available in the system
- **And** an authenticated Company Admin is viewing the Project Rate Management screen
- **When** the Company Admin selects the project rate for editing
- **And** the Company Admin changes the project-specific rate
- **And** the Company Admin submits the changes
- **Then** the system validates the updated rate
- **And** the system saves the updated project rate
- **And** the updated project rate is displayed in the project rate list
- **And** historical time records retain the rate that was originally recorded

#### Scenario: Update a project rate with invalid information (failure / edge)

- **Given** an existing Active project rate is available in the system
- **And** an authenticated Company Admin is editing the project rate
- **When** the Company Admin enters an invalid rate or removes a required field
- **And** the Company Admin submits the changes
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid changes are not saved
- **And** the original project rate remains unchanged

### US-6.3: Deactivate a Project Rate

#### Scenario: Successfully deactivate an existing project rate (happy path)

- **Given** an existing Active project rate is available in the system
- **And** the project rate may be associated with existing employee assignments or historical time records
- **And** an authenticated Company Admin is viewing the Project Rate Management screen
- **When** the Company Admin selects the project rate for deactivation
- **And** the Company Admin confirms the deactivation
- **Then** the system changes the project rate designation to Inactive
- **And** the inactive project rate is no longer available for new employee assignments
- **And** existing employee assignments and historical time records are preserved
- **And** historical time records retain their originally recorded rates
- **And** the inactive project rate remains available for administrative viewing

#### Scenario: Cancel project rate deactivation (failure / edge)

- **Given** an existing Active project rate is available in the system
- **And** an authenticated Company Admin has selected the project rate for deactivation
- **When** the Company Admin cancels the deactivation
- **Then** the system cancels the deactivation operation
- **And** the project rate remains Active
- **And** the project rate remains available for new employee assignments

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authenticated Company Admins can view all project rate records, including Active and Inactive project rates. |
| **Write scope** | Only authenticated Company Admins can update existing Active project rates. |
| **Create scope** | Only authenticated Company Admins can create project rate records. |
| **Deactivation scope** | Only authenticated Company Admins can deactivate Active project rates. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or deactivate project rates. |
| **UI scope** | Company Admins can view and maintain ProjectRateID, ProjectID, RoleID, Rate, and IsActive. |
| **Implementation** | Authorization must be enforced by the backend/API. Project rates must be associated with an existing Active project and an existing Active role when created. Project rates must not have negative rates. Inactive project rates cannot be used for new employee assignments. Updating or deactivating a project rate must preserve existing employee assignments and historical time records. Historical time records must retain their originally recorded rates. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/project-rates` | Yes | Retrieve all project rate records, including Active and Inactive rates. |
| `GET` | `/api/project-rates/{projectRateID}` | Yes | Retrieve a specific project rate record. |
| `POST` | `/api/project-rates` | Yes | Create a new project rate record. |
| `PUT` | `/api/project-rates/{projectRateID}` | Yes | Update an existing project rate. |
| `PATCH` | `/api/project-rates/{projectRateID}/deactivate` | Yes | Mark an existing project rate as Inactive. |

**Create Request Body:**

```json
{
  "projectID": 1,
  "roleID": 1,
  "rate": 85.00
}
```

**Response:**

```json
{
  "projectRateID": 1,
  "projectID": 1,
  "roleID": 1,
  "rate": 85.00,
  "isActive": true
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or the project rate is invalid, including a negative rate. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or maintain project rates. |
| 404 | Project rate, associated project, or associated role does not exist.|
| 409 | Associated project or role is Inactive, or a conflicting condition prevents the requested operation.|


## Screen Requirements

### View: Project Rate Management — Route: `/project-rates`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and deactivate project-specific rates.
- **Display:** Display a table containing ProjectRateID, ProjectName, RoleName, Rate, and Active/Inactive designation.
- **Primary actions:** **Add Project Rate** to create a new project rate; **Edit** to modify an existing Active project rate; **Deactivate** to change an Active project rate's designation to Inactive.
- **Input fields:**
  - ProjectID (required, selected from existing Active projects)
  - RoleID (required, selected from existing Active roles)
  - Rate (required, non-negative)
- **Dialogs:** Display a confirmation dialog before deactivating a project rate. Display a confirmation dialog before saving changes, if required by the application design.
- **Empty state:** "No project rates have been added. Select Add Project Rate to create a project rate."
- **Loading state:** Display a loading indicator while project rate records are being retrieved or saved.
- **Error state:** Display an error message when required information is missing, the rate is negative, the selected project or role is Inactive, or the project rate cannot be saved or deactivated.
- **Additional behavior:**
  - Display both Active and Inactive project rates.
  - Allow administrators to filter project rates by project, role, and Active/Inactive designation.
  - Prevent Inactive projects and roles from being selected when creating a project rate.
  - Prevent Inactive project rates from being used for new employee assignments.
  - Preserve existing employee assignments and historical time records when a project rate is updated or deactivated.
  - Historical time records must retain their originally recorded rates.
  - Inactive project rates cannot be edited or reactivated through this feature.

## Definition of Done

- [ ] Company Admin can create new project rate records.
- [ ] Company Admin can view all Active and Inactive project rate records.
- [ ] Company Admin can view individual project rate records.
- [ ] Company Admin can update existing Active project rates.
- [ ] Company Admin can deactivate Active project rates.
- [ ] Each project rate must be associated with an existing Active project.
- [ ] Each project rate must be associated with an existing Active role.
- [ ] Project rates cannot have negative values.
- [ ] Required project rate fields are validated before saving.
- [ ] Invalid project rate information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Inactive projects and roles cannot be selected when creating new project rates.
- [ ] Inactive project rates cannot be used for new employee assignments.
- [ ] Existing employee assignments are preserved when a project rate is updated or deactivated.
- [ ] Historical time records retain their originally recorded rates.
- [ ] Inactive project rates remain available for administrative viewing.
- [ ] Unauthorized users cannot create, update, or deactivate project rates.
- [ ] API endpoints are implemented and tested.
- [ ] Project Rate Management screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing company information.
- Managing employee information.
- Managing role information and standard rates.
- Managing client information.
- Managing project information.
- Assigning employees to project roles.
- Creating, submitting, approving, or editing project time entries.
- Generating, maintaining, or editing invoices.
- Managing employee payroll, salaries, or benefits.
- Managing client authentication credentials or login accounts.
- Permanently deleting project rates associated with existing records.
- Reactivating previously deactivated project rates.