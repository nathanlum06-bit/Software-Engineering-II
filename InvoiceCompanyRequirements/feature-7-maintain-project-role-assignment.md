# Feature: Maintain Project Role Assignment

**Feature ID:** 7

**Branch pattern:** `feature/feature-7-maintain-project-role-assignment`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain Project Role Assignment

**Depends On:** feature-1, feature-2, feature-3, feature-4, feature-5, feature-6

---

## User Stories

### US-7.1: Assign a Role to an Employee

**As a** Company Admin

**I want to** assign an employee to a role on a project

**So that** employees have clearly defined responsibilities for the projects they work on.

### US-7.2: Update a Role Assignment

**As a** Company Admin

**I want to** update an employee's project role assignment

**So that** the company can adjust employee responsibilities as project needs change.

### US-7.3: Deactivate a Role Assignment

**As a** Company Admin

**I want to** deactivate an employee's project role assignment

**So that** the company can distinguish active assignments from inactive assignments while preserving historical records.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain project role assignment information.
- **FR-002:** System MUST allow an authorized admin to assign employees to project-specific roles.
- **FR-003:** Project Role Assignment MUST include: ProjectRateID, EmployeeID.
- **FR-004:** System MUST associate each assignment with an existing project rate and employee.
- **FR-005:** System MUST only allow active employees to receive new project role assignments.
- **FR-006:** System MUST prevent duplicate assignments of the same employee to the same project rate.
- **FR-007:** System MUST allow authorized users to view employees assigned to a project or role.
- **FR-008:** System MUST allow authorized admins to deactivate existing project role assignments.
- **FR-009:** System MUST prevent changes to the EmployeeID or ProjectRateID of an assignment that has associated time entries.
- **FR-010:** System MUST save project role assignment information.
- **FR-011:** System MUST display project role assignment information.
- **FR-012:** System MUST validate project role assignment information before allowing it to be saved.
- **FR-013:** System MUST only allow authorized users to maintain project role assignments.
- **FR-014:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **ProjectRoleAssignment:** Represents an employee's assignment to a specific role on a project. Stores the employee and project rate associated with the assignment, along with its active/inactive status.
- **Employee:** Represents the employee assigned to a project role.
- **ProjectRate:** Represents the project-specific rate that identifies the project and role associated with the employee's assignment.
- **Project:** Represents the project associated with the assignment through ProjectRate.
- **Role:** Represents the type of work the employee is assigned to perform, identified through ProjectRate.
- **ProjectTime:** Represents time records associated with a project role assignment. Historical time records must remain preserved if an assignment is updated or deactivated.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectRoleAssignment | ProjectRoleAssignmentID | Integer | Primary Key, Unique, Required |
| ProjectRoleAssignment | ProjectRateID | Integer | Foreign Key → ProjectRate.ProjectRateID, Required |
| ProjectRoleAssignment | EmployeeID | Integer | Foreign Key → Employee.EmployeeID, Required |
| ProjectRoleAssignment | IsActive | Boolean | Required, Default: true |

**Additional Constraint:** Only one Active assignment may exist for the same ProjectRateID and EmployeeID combination. Inactive assignments must be preserved and do not prevent a new assignment from being created.

### Associations

- **Employee → ProjectRoleAssignment:** One employee can have multiple project role assignments. Each assignment belongs to one employee.

- **ProjectRate → ProjectRoleAssignment:** One project rate can have multiple employee assignments. Each assignment belongs to one project rate.

- **ProjectRoleAssignment → ProjectTime:** One project role assignment can have multiple time entries. Each time entry belongs to one project role assignment.

---

## Gherkin Acceptance Criteria

### US-7.1: Assign a Role to an Employee

#### Scenario: Successfully assign an employee to a project role (happy path)

- **Given** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **And** an Active employee exists in the system
- **And** an Active project rate exists in the system
- **When** the Company Admin selects the employee
- **And** the Company Admin selects the project rate associated with the desired project and role
- **And** the Company Admin submits the new role assignment
- **Then** the system validates the assignment information
- **And** the system assigns a unique ProjectRoleAssignmentID
- **And** the system associates the employee with the selected project rate
- **And** the system sets the role assignment designation to Active by default
- **And** the system saves the new role assignment
- **And** the new role assignment is displayed in the assignment list

#### Scenario: Create a role assignment with invalid information (failure / edge)

- **Given** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **When** the Company Admin leaves a required field empty or selects an invalid employee or project rate
- **And** the Company Admin submits the new role assignment
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid role assignment is not saved
- **And** the Company Admin can correct the information and try again

#### Scenario: Assign an inactive employee or project rate (failure / edge)

- **Given** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **And** an Inactive employee or project rate exists in the system
- **When** the Company Admin attempts to create a role assignment using the inactive employee or project rate
- **Then** the system prevents the inactive employee or project rate from being selected
- **And** the system does not create the role assignment

#### Scenario: Create a duplicate role assignment (failure / edge)

- **Given** an Active role assignment already exists for an employee and project rate
- **And** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **When** the Company Admin attempts to assign the same employee to the same project rate again
- **Then** the system displays an error explaining that the assignment already exists
- **And** the duplicate role assignment is not saved

### US-7.2: Update a Role Assignment

#### Scenario: Successfully update a role assignment without historical time entries (happy path)

- **Given** an existing Active role assignment has no associated time entries
- **And** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **When** the Company Admin selects the role assignment for editing
- **And** the Company Admin changes the employee or associated project rate
- **And** the Company Admin submits the changes
- **Then** the system validates the updated assignment information
- **And** the system saves the updated role assignment
- **And** the updated role assignment is displayed in the assignment list

#### Scenario: Prevent updating a role assignment with historical time entries (failure / edge)

- **Given** an existing Active role assignment has associated time entries
- **And** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **When** the Company Admin attempts to change the employee or associated project rate
- **Then** the system prevents the assignment from being updated
- **And** the system displays an error explaining that assignments with existing time entries cannot be changed
- **And** the original role assignment and historical time entries remain unchanged
- **And** the Company Admin can deactivate the existing assignment and create a new one instead

#### Scenario: Update a role assignment with invalid information (failure / edge)

- **Given** an existing Active role assignment has no associated time entries
- **And** an authenticated Company Admin is editing the role assignment
- **When** the Company Admin removes required information or selects an invalid employee or project rate
- **And** the Company Admin submits the changes
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid changes are not saved
- **And** the original role assignment remains unchanged

### US-7.3: Deactivate a Role Assignment

#### Scenario: Successfully deactivate an existing role assignment (happy path)

- **Given** an existing Active role assignment is available in the system
- **And** the role assignment may be associated with historical time records
- **And** an authenticated Company Admin is viewing the Project Role Assignment Management screen
- **When** the Company Admin selects the role assignment for deactivation
- **And** the Company Admin confirms the deactivation
- **Then** the system changes the role assignment designation to Inactive
- **And** the inactive role assignment is no longer available for new time entries
- **And** existing historical time records are preserved
- **And** the inactive role assignment remains available for administrative viewing

#### Scenario: Cancel role assignment deactivation (failure / edge)

- **Given** an existing Active role assignment is available in the system
- **And** an authenticated Company Admin has selected the role assignment for deactivation
- **When** the Company Admin cancels the deactivation
- **Then** the system cancels the deactivation operation
- **And** the role assignment remains Active
- **And** the role assignment remains available for new time entries

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Company Admins can view all active and inactive project role assignments. |
| **Write scope** | Company Admins can update existing active project role assignments. |
| **Create scope** | Company Admins can create project role assignments for active employees and active project rates. |
| **Deactivation scope** | Company Admins can deactivate active project role assignments. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or deactivate project role assignments. |
| **UI scope** | Company Admins can view and maintain ProjectRoleAssignmentID, EmployeeID, ProjectRateID, employee name, project name, role name, and assignment status. |
| **Implementation** | Authorization must be enforced by the backend/API. Only active employees and active project rates can be used for new assignments. Inactive assignments must not be available for new time entries. Existing historical time records must be preserved when assignments are updated or deactivated. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/project-role-assignments` | Yes | Retrieve all project role assignments. |
| `GET` | `/api/project-role-assignments/{assignmentID}` | Yes | Retrieve a specific project role assignment. |
| `POST` | `/api/project-role-assignments` | Yes | Create a new project role assignment. |
| `PUT` | `/api/project-role-assignments/{assignmentID}` | Yes | Update an existing project role assignment. |
| `PATCH` | `/api/project-role-assignments/{assignmentID}/deactivate` | Yes | Deactivate an existing project role assignment. |

**Request Body (Create):**

```json
{
  "employeeID": 1,
  "projectRateID": 1
}
```

**Response:**

```json
{
  "projectRoleAssignmentID": 1,
  "employeeID": 1,
  "projectRateID": 1,
  "isActive": true
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or assignment information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or maintain project role assignments. |
| 404 | The requested assignment, employee, or project rate does not exist. |
| 409 | A duplicate assignment exists, or an inactive employee or project rate is used for a new assignment. |

## Screen Requirements

### Project Role Assignment Management — Route: `/project-role-assignments`

- **Purpose:** Allows authorized Company Admins to view, create, update, and deactivate employee project role assignments.
- **Display:** ProjectRoleAssignmentID, Employee Name, Project Name, Role Name, Rate, and Assignment Status (Active/Inactive).
- **Primary actions:** **Add Assignment**, **Edit**, and **Deactivate**.
- **Input fields:**
  - EmployeeID — Dropdown containing active employees.
  - ProjectRateID — Dropdown containing active project rates, displaying the associated project, role, and rate.
- **Dialogs:** Confirmation dialog before deactivating an assignment.
- **Empty state:** Display a message when no project role assignments exist.
- **Loading state:** Display a loading indicator while assignments are being retrieved or saved.
- **Error state:** Display an error message when assignment information is invalid or cannot be saved.
- **Validation:** Prevent duplicate assignments of the same employee to the same project rate.
- **Assignment status:** Display both active and inactive assignments. Inactive assignments cannot be used for new time entries.
- **Historical records:** Preserve existing time records associated with an assignment when it is updated or deactivated.
- **Editing restrictions:** Assignments with existing time entries cannot have their EmployeeID or ProjectRateID changed. The Company Admin must deactivate the existing assignment and create a new one instead.

## Definition of Done

- [ ] Company Admins can create project role assignments.
- [ ] Company Admins can view all active and inactive project role assignments.
- [ ] Company Admins can view individual project role assignments.
- [ ] Company Admins can update existing active project role assignments.
- [ ] Company Admins can deactivate active project role assignments.
- [ ] New assignments can only use active employees and active project rates.
- [ ] Duplicate assignments of the same employee and project rate are prevented.
- [ ] Required fields are validated before saving.
- [ ] Invalid assignment information is not saved.
- [ ] Inactive assignments cannot be used for new time entries.
- [ ] Existing historical time records are preserved when assignments are updated or deactivated.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Unauthorized users cannot perform restricted operations.
- [ ] API endpoints are implemented and tested.
- [ ] Project Role Assignment Management screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.
- [ ] Assignments with existing time entries cannot have their EmployeeID or ProjectRateID changed.
- [ ] Assignments without existing time entries can be updated.
- [ ] Deactivating an assignment preserves its historical time entries.

## Out of Scope

- Managing company information.
- Managing employee information.
- Managing role information and standard rates.
- Managing client information.
- Managing project information.
- Managing project-specific rates.
- Creating, editing, submitting, or approving time entries.
- Generating, maintaining, or editing invoices.
- Managing payroll.
- Employee authentication and account management.
- Permanently deleting project role assignments.
- Reactivating inactive project role assignments.