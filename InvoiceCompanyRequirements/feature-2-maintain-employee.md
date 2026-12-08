# Feature: Maintain Employee

**Feature ID:** 2

**Branch pattern:** `feature/feature-2-maintain-employee`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain specific information about each employee 

**Depends On:** feature-1

---

## User Stories

### US-2.1: Create New Employee

**As a** Company Admin

**I want to** add new employees

**So that** the company can manage employees who contribute to software development


### US-2.2: Update Employee Records

**As a** Company Admin

**I want to** update information about each employee

**So that** employee records stay accurate and up to date


### US-2.3: Deactivate Former Employees

**As a** Company Admin

**I want to** deactivate employees who no longer work at the company

**So that** inactive employees cannot perform new work while their historical records are preserved

---

### Functional Requirements

- **FR-001:** System MUST maintain employee information.
- **FR-002:** System MUST allow an authorized admin to create, update, and deactivate employee records.
- **FR-003:** Employee MUST include: EmployeeID, Name, Title, Email, Status.
- **FR-004:** System MUST allow employees to have an Active or Inactive status.
- **FR-005:** System MUST save information about employees.
- **FR-006:** System MUST display employee information.
- **FR-007:** System MUST prevent inactive employees from submitting new time entries.
- **FR-008:** System MUST prevent inactive employees from editing historical time entries.
- **FR-009:** System MUST preserve historical employee records associated with project role assignments and time entries.
- **FR-010:** System MUST validate employee information before allowing it to be saved, including valid email addresses.
- **FR-011:** System MUST only allow authorized users to maintain employee information.
- **FR-012:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **Company:** The company that provides hourly software development services.
- **Employee:** Someone who works at the Company and can work multiple roles.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Employee | EmployeeID | Integer | Primary Key, Unique, Required |
| Employee | Name | String | Required |
| Employee | Title | String | Required |
| Employee | Email | String | Required, Valid email format |
| Employee | Status | String | Required, Active or Inactive |

### Associations

- **Company → Employees:** The Invoice Company can have many employees
---

### US-2.1: Create New Employee

**As a** Company Admin

**I want to** add new employees

**So that** the company can manage employees who contribute to software development


### US-2.2: Update Employee Records

**As a** Company Admin

**I want to** update information about each employee

**So that** employee records stay accurate and up to date


### US-2.3: Deactivate Former Employees

**As a** Company Admin

**I want to** deactivate employees who no longer work at the company

**So that** inactive employees cannot perform new work while their historical records are preserved

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authenticated Company Admins can view all employee records, including Active and Inactive employees. |
| **Write scope** | Only authenticated Company Admins can update employee information. |
| **Create scope** | Only authenticated Company Admins can create employee records. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or deactivate employees. |
| **UI scope** | Company Admins can view and maintain EmployeeID, Name, Title, Email, and Status. |
| **Implementation** | Authorization must be enforced by the backend/API. Users must authenticate using their credentials and have the Company Admin role before being allowed to maintain employee information. Employee records must be preserved when an employee becomes Inactive. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/employees` | Yes | Retrieve all employee records. |
| `GET` | `/api/employees/{employeeID}` | Yes | Retrieve a specific employee record. |
| `POST` | `/api/employees` | Yes | Create a new employee record. |
| `PUT` | `/api/employees/{employeeID}` | Yes | Update existing employee information or deactivate an employee. |

**Request Body:**

```json
{
  "name": "John Smith",
  "title": "Software Developer",
  "email": "john.smith@example.com",
  "status": "Active"
}
```

**Response:**

```json
{
  "employeeID": 1,
  "name": "John Smith",
  "title": "Software Developer",
  "email": "john.smith@example.com",
  "status": "Active"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or employee information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or maintain employee information. |
| 404 | Employee record does not exist when attempting to retrieve or update it. |


## Screen Requirements

### Employee Management — Route: `/employees`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and deactivate employee records.
- **Display:** Display a table containing EmployeeID, Name, Title, Email, and Status.
- **Primary actions:** **Add Employee** to create a new record; **Edit** to modify an existing employee; **Deactivate** to change an employee's status to Inactive.
- **Input fields:**
  - Name (required)
  - Title (required)
  - Email (required)
  - Status (required, Active or Inactive)
- **Dialogs:** Display a confirmation dialog before deactivating an employee. Display a confirmation dialog before saving employee changes.
- **Empty state:** "No employees have been added. Select Add Employee to create an employee record."
- **Loading state:** Display a loading indicator while employee records are being retrieved or saved.
- **Error state:** Display an error message when required information is missing, email format is invalid, the employee record cannot be saved, or the requested employee does not exist.
- **Additional behavior:** Allow Company Admins to distinguish Active and Inactive employees. Inactive employee records must remain visible and accessible for historical reference.

## Definition of Done

- [ ] Company Admin can create new employee records.
- [ ] Company Admin can view all employee records.
- [ ] Company Admin can view individual employee records.
- [ ] Company Admin can update existing employee information.
- [ ] Company Admin can deactivate active employees.
- [ ] New employees are assigned an Active status by default.
- [ ] Employee status can only be Active or Inactive.
- [ ] Inactive employees cannot submit new project time entries.
- [ ] Inactive employees cannot edit historical project time entries.
- [ ] Historical employee records and project role assignments are preserved when an employee is deactivated.
- [ ] All required employee fields are validated before saving.
- [ ] Email addresses must use a valid email format.
- [ ] Invalid information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Unauthorized users cannot create, update, or deactivate employee records.
- [ ] API endpoints are implemented and tested.
- [ ] Employee Management screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing company information.
- Managing client information.
- Managing project information.
- Managing role information and standard billing rates.
- Assigning employees to project roles.
- Creating, submitting, approving, or editing project time entries.
- Generating and maintaining invoices.
- Managing employee payroll, salaries, or benefits.
- Permanently deleting employee records.
- Managing employee authentication credentials or login accounts.
