# Feature: Maintain Role

**Feature ID:** 3

**Branch pattern:** `feature/feature-3-maintain-role`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain role information.

**Depends On:** Feature-1

---

## User Stories

### US-3.1: Create a Role

**As a** Company Admin

**I want to** create new roles

**So that** the company can define the different types of work employees perform.

### US-3.2: Update Role Information

**As a** Company Admin

**I want to** update existing role information

**So that** role names and standard rates remain accurate.

### US-3.3: Remove an Outdated Role

**As a** Company Admin

**I want to** remove outdated roles from active use

**So that** the company no longer uses roles that are no longer needed while preserving historical records.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain role information.
- **FR-002:** System MUST allow an authorized admin to create, update, and deactivate information about roles.
- **FR-003:** Role MUST include: RoleID, Name, StandardRate, and Status.
- **FR-004:** System MUST allow multiple roles to have the same name.
- **FR-005:** System MUST prevent StandardRate from being negative.
- **FR-006:** System MUST save information about roles.
- **FR-007:** System MUST display role information.
- **FR-008:** System MUST allow roles to be associated with project-specific rates.
- **FR-009:** System MUST preserve role records associated with existing project rates.
- **FR-010:** System MUST validate role information before allowing it to be saved.
- **FR-011:** System MUST only allow authorized users to maintain role information.
- **FR-012:** System MUST display error messages if required input fields are invalid or empty.
- **FR-013:** System MUST prevent inactive roles from being used in new project rate associations.
- **FR-014:** System MUST preserve existing project rates and historical time records associated with deactivated roles.

---

## Key Entities

- **Company:** The company that provides hourly software development services and maintains the available roles.
- **Role:** Defines a type of work performed by employees. Includes RoleID, Name, StandardRate, and Status.
- **ProjectRate:** Associates a Role with a Project and stores the applicable project-specific rate. Each ProjectRate references one Role.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Role | RoleID | Integer | Primary Key, Unique, Required |
| Role | Name | String | Required |
| Role | StandardRate | Decimal(10,2) | Required, Non-negative |
| Role | Status | String | Required, Active or Inactive; defaults to Active |

### Associations

- **Company:** The company that maintains the available roles.
- **Role:** Defines a type of work that employees can perform. A role can be referenced by multiple project-specific rates.
- **ProjectRate:** Associates a Role with a Project and stores the applicable project-specific rate. Each ProjectRate references one Role.

---

## Gherkin Acceptance Criteria

### US-3.1: Create a Role

#### Scenario: Successfully create a new role (happy path)

- **Given** an authenticated Company Admin is viewing the Role Management screen
- **And** the role information has not yet been entered
- **When** the Company Admin enters a role Name and StandardRate
- **And** the Company Admin submits the new role
- **Then** the system validates the role information
- **And** the system assigns a unique RoleID
- **And** the system sets the role Status to Active by default
- **And** the system saves the new role
- **And** the new role is displayed in the role list

#### Scenario: Create a role with invalid information (failure / edge)

- **Given** an authenticated Company Admin is viewing the Role Management screen
- **When** the Company Admin leaves the Name empty or enters a negative StandardRate
- **And** the Company Admin submits the new role
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid role is not saved
- **And** the Company Admin can correct the information and try again

### US-3.2: Update Role Information

#### Scenario: Successfully update an existing role (happy path)

- **Given** an existing Active role is available in the system
- **And** an authenticated Company Admin is viewing the Role Management screen
- **When** the Company Admin selects the role for editing
- **And** the Company Admin changes the role Name or StandardRate
- **And** the Company Admin submits the changes
- **Then** the system validates the updated information
- **And** the system saves the updated role information
- **And** the updated role is displayed in the role list
- **And** existing project-specific rates and historical time records remain unchanged

#### Scenario: Update a role with invalid information (failure / edge)

- **Given** an existing Active role is available in the system
- **And** an authenticated Company Admin is editing the role
- **When** the Company Admin enters a negative StandardRate or removes a required field
- **And** the Company Admin submits the changes
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid changes are not saved
- **And** the original role information remains unchanged

### US-3.3: Remove an Outdated Role

#### Scenario: Successfully remove an outdated role from active use (happy path)

- **Given** an existing Active role is available in the system
- **And** the role may be associated with existing project rates or historical time records
- **When** the Company Admin selects the role for removal from active use
- **And** the Company Admin confirms the removal
- **Then** the system marks the role as Inactive
- **And** the role is no longer available for new project rate associations
- **And** existing project rates and historical time records associated with the role are preserved
- **And** the inactive role remains available for administrative viewing

#### Scenario: Cancel removal of an outdated role (failure / edge)

- **Given** an existing Active role is available in the system
- **And** an authenticated Company Admin has selected the role for removal
- **When** the Company Admin cancels the removal
- **Then** the system cancels the removal operation
- **And** the role remains Active
- **And** the role remains available for use

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authenticated Company Admins can view all Active and Inactive role records. |
| **Write scope** | Only authenticated Company Admins can update Active role information. |
| **Create scope** | Only authenticated Company Admins can create role records. |
| **Deactivation scope** | Only authenticated Company Admins can deactivate Active roles. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or deactivate roles. |
| **UI scope** | Company Admins can view and maintain RoleID, Name, StandardRate, and Status. |
| **Implementation** | Authorization must be enforced by the backend/API. Users must authenticate using their credentials and have the Company Admin role before being allowed to maintain role information. Role records associated with existing project rates must be preserved. Deactivated roles cannot be used in new project rate associations. |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/roles` | Yes | Retrieve all role records, including Active and Inactive roles. |
| `GET` | `/api/roles/{roleID}` | Yes | Retrieve a specific role record. |
| `POST` | `/api/roles` | Yes | Create a new role. |
| `PUT` | `/api/roles/{roleID}` | Yes | Update existing role information. |
| `PATCH` | `/api/roles/{roleID}/deactivate` | Yes | Mark an existing role as Inactive. |

**Create / Update Request Body:**

```json
{
  "name": "Software Developer",
  "standardRate": 85.00
}
```

**Response:**

```json
{
  "roleID": 1,
  "name": "Software Developer",
  "standardRate": 85.00,
  "status": "Active"
}
```

| Status Code | Condition |
|---|---|
| 400 | Required information is missing, StandardRate is negative, or an invalid Status is provided.|
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to create, update, or deactivate role information.|
| 404 | Role record does not exist when attempting to retrieve, update, or deactivate it. |
| 409 | Role cannot be deactivated because of a conflicting system condition.


## Screen Requirements

### Role Management — Route: /roles

- **Purpose:** Allows an authorized Company Admin to view, create, update, and deactivate role records.
- **Display:** Display a table containing RoleID, Name, StandardRate, and Status.
- **Primary actions:** Add Role to create a new role; Edit to modify an existing Active role; Deactivate to remove an Active role from use.
- **Input fields:**
  - Name (required)
  - StandardRate (required, non-negative)
- **Dialogs:** Display a confirmation dialog before saving role changes or deactivating a role.
- **Empty state:** "No roles have been created. Select Add Role to create a role."
- **Loading state:** Display a loading indicator while role records are being retrieved or saved.
- **Error state:** Display an error message when required information is missing, StandardRate is negative, or the role record cannot be saved or deactivated.
- **Additional behavior:**
  - Allow multiple roles to have the same name.
  - Display both Active and Inactive roles.
  - Preserve role records associated with existing project rates.
  - Prevent Inactive roles from being used in new project rate associations.
  - Inactive roles cannot be edited or reactivated through this feature.

## Definition of Done
- [ ] Company Admin can create new roles.
- [ ] Company Admin can view all Active and Inactive role records.
- [ ] Company Admin can view individual role records.
- [ ] Company Admin can update existing Active role information.
- [ ] Company Admin can deactivate Active roles.
- [ ] Role names do not have to be unique.
- [ ] StandardRate must be non-negative.
- [ ] New roles default to Active status.
- [ ] All required role information is validated before saving.
- [ ] Invalid information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Roles associated with existing project rates are preserved.
- [ ] Deactivated roles cannot be used in new project rate associations.
- [ ] Historical time records associated with deactivated roles remain unchanged.
- [ ] Unauthorized users cannot create, update, or deactivate role records.
- [ ] API endpoints are implemented and tested.
- [ ] Role Management screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope
- Managing company information.
- Managing employee information.
- Managing client information.
- Creating or maintaining projects.
- Assigning employees to roles on projects.
- Creating or maintaining project-specific billing rates.
- Creating, submitting, approving, or editing project time entries.
- Generating and maintaining invoices.
- Managing employee payroll, salaries, or benefits.
- Managing employee authentication credentials or login accounts.
- Permanently deleting roles associated with existing project rates.
- Reactivating previously deactivated roles.