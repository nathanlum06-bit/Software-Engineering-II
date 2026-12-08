# Feature: Maintain Client

**Feature ID:** 4

**Branch pattern:** `feature/feature-4-maintain-client`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain Client / Customer Information

**Depends On:** Feature 1

**Related:** [Related features]

---

## User Stories

### US-4.1: Create Client Information

**As a** Company Admin

**I want to** add a client's information

**So that** the company can maintain client records and build software for them.

### US-4.2: Update Client Information

**As a** Company Admin

**I want to** update existing client information

**So that** the company can keep accurate records about its clients.

### US-4.3: Deactivate an Inactive Client

**As a** Company Admin

**I want to** deactivate clients we no longer provide services to

**So that** the company can distinguish current clients from former clients while preserving historical records.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain client information.
- **FR-002:** System MUST allow an authorized admin to create and update information about clients.
- **FR-003:** Client MUST include: ClientID, ClientNumber, Name, Address, Phone, Email, BillingTerms.
- **FR-004:** System MUST require ClientNumber to be unique.
- **FR-005:** System MUST save information about clients.
- **FR-006:** System MUST display client information.
- **FR-007:** System MUST allow authorized users to view client information and associated projects.
- **FR-008:** System MUST make client information available for use on generated invoices.
- **FR-009:** System MUST preserve client records associated with existing projects and invoices.
- **FR-010:** System MUST validate client information before allowing it to be saved, including valid email addresses.
- **FR-011:** System MUST only allow authorized users to maintain client information.
- **FR-012:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **Client:** Represents a customer that receives software development services from the company. 
- **Company:** The company that provides software development services and maintains client records.
- **Project:** Represents a software development project associated with a client. Each project belongs to one client, and a client can have multiple projects.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Client | ClientID | Integer | Primary Key, Unique, Required |
| Client | ClientNumber | String | Required, Unique |
| Client | Name | String | Required |
| Client | Address | String | Required |
| Client | Phone | String | Required |
| Client | Email | String | Required, Valid email format |
| Client | BillingTerms | String | Required |
| Client | Status | String | Required, Active or Inactive; defaults to Active |

### Associations

- **Company:** The company maintains client records. One company can have multiple clients.
- **Client:** Represents a customer receiving software development services. A client can have multiple projects, but each project belongs to one client.
- **Project:** Each project is associated with one client through ClientID. Projects remain associated with their client even if the client becomes Inactive.

---

## Gherkin Acceptance Criteria

### US-4.1: Create Client Information

#### Scenario: Successfully create a new client (happy path)

- **Given** an authenticated Company Admin is viewing the Client Management screen
- **And** the client information has not yet been entered
- **When** the Company Admin enters the required client information
- **And** the Company Admin submits the new client
- **Then** the system validates the client information
- **And** the system assigns a unique ClientID
- **And** the system sets the client Status to Active by default
- **And** the system saves the new client
- **And** the new client is displayed in the client list

#### Scenario: Create a client with invalid information (failure / edge)

- **Given** an authenticated Company Admin is viewing the Client Management screen
- **When** the Company Admin leaves a required field empty or enters invalid information
- **And** the Company Admin submits the new client
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid client is not saved
- **And** the Company Admin can correct the information and try again

### US-4.2: Update Client Information

#### Scenario: Successfully update an existing client (happy path)

- **Given** an existing Active client is available in the system
- **And** an authenticated Company Admin is viewing the Client Management screen
- **When** the Company Admin selects the client for editing
- **And** the Company Admin changes the client's information
- **And** the Company Admin submits the changes
- **Then** the system validates the updated information
- **And** the system saves the updated client information
- **And** the updated client is displayed in the client list
- **And** existing projects and historical invoices associated with the client remain unchanged

#### Scenario: Update a client with invalid information (failure / edge)

- **Given** an existing client is available in the system
- **And** an authenticated Company Admin is editing the client
- **When** the Company Admin removes a required field or enters invalid information
- **And** the Company Admin submits the changes
- **Then** the system displays an error message explaining the invalid information
- **And** the invalid changes are not saved
- **And** the original client information remains unchanged

### US-4.3: Deactivate a Client

#### Scenario: Successfully deactivate an existing client (happy path)

- **Given** an existing Active client is available in the system
- **And** the client may be associated with existing projects or historical invoices
- **And** an authenticated Company Admin is viewing the Client Management screen
- **When** the Company Admin selects the client for deactivation
- **And** the Company Admin confirms the deactivation
- **Then** the system changes the client's Status to Inactive
- **And** the client is no longer available for new projects
- **And** existing projects and historical invoices associated with the client are preserved
- **And** the inactive client remains available for administrative viewing

#### Scenario: Cancel client deactivation (failure / edge)

- **Given** an existing Active client is available in the system
- **And** an authenticated Company Admin has selected the client for deactivation
- **When** the Company Admin cancels the deactivation
- **Then** the system cancels the deactivation operation
- **And** the client remains Active
- **And** the client remains available for new projects

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authenticated Company Admins can view all client records, including Active and Inactive clients. |
| **Write scope** | Only authenticated Company Admins can update existing client information. |
| **Create scope** | Only authenticated Company Admins can create client records. |
| **Deactivation scope** | Only authenticated Company Admins can deactivate Active clients. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or deactivate client records. |
| **UI scope** | Company Admins can view and maintain ClientID, ClientNumber, Name, Address, Phone, Email, BillingTerms, and Status. |
| **Implementation** | Authorization must be enforced by the backend/API. Users must authenticate using their credentials and have the Company Admin role before being allowed to maintain client information. Client records associated with existing projects and invoices must be preserved when a client becomes Inactive. Inactive clients cannot be used for new projects. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/clients` | Yes | Retrieve all client records, including Active and Inactive clients. |
| `GET` | `/api/clients/{clientID}` | Yes | Retrieve a specific client record. |
| `POST` | `/api/clients` | Yes | Create a new client record. |
| `PUT` | `/api/clients/{clientID}` | Yes | Update existing client information. |
| `PATCH` | `/api/clients/{clientID}/deactivate` | Yes | Mark an existing client as Inactive. |

**Create / Update Request Body:**

```json
{
  "clientNumber": "C001",
  "name": "ABC Software Solutions",
  "address": "123 Main Street, Oklahoma City, OK",
  "phone": "405-555-0123",
  "email": "contact@abcsoftware.com",
  "billingTerms": "Net 30"
}
```

**Response:**

```json
{
  "clientID": 1,
  "clientNumber": "C001",
  "name": "ABC Software Solutions",
  "address": "123 Main Street, Oklahoma City, OK",
  "phone": "405-555-0123",
  "email": "contact@abcsoftware.com",
  "billingTerms": "Net 30",
  "status": "Active"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or client information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to create, update, or deactivate client information. |
| 404 | Client record does not exist when attempting to retrieve, update, or deactivate it. |
| 409 | ClientNumber already exists or a conflicting system condition prevents the requested operation. |

## Screen Requirements

### Client Management — Route: `/clients`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and deactivate client records.
- **Display:** Display a table containing ClientID, ClientNumber, Name, Phone, Email, BillingTerms, and Status.
- **Primary actions:** **Add Client** to create a new record; **Edit** to modify an existing Active client; **Deactivate** to change an Active client's status to Inactive.
**Input fields:**
    - ClientNumber (required, unique)
    - Name (required)
    - Address (required)
    - Phone (required)
    - Email (required, valid email format)
    - BillingTerms (required)
- **Dialogs:** Display a confirmation dialog before deactivating a client. Display a confirmation dialog before saving client changes.
- **Empty state:** "No clients have been added. Select Add Client to create a client record."
- **Loading state:** Display a loading indicator while client records are being retrieved or saved.
- **Error state:** Display an error message when required information is missing, the email format is invalid, the ClientNumber is already in use, or the client record cannot be saved or deactivated.

## Definition of Done

- [ ] Company Admin can create new client records.
- [ ] Company Admin can view all Active and Inactive client records.
- [ ] Company Admin can view individual client records.
- [ ] Company Admin can update existing Active client information.
- [ ] Company Admin can deactivate Active clients.
- [ ] New clients default to Active status.
- [ ] ClientNumbers must be unique.
- [ ] Client status can only be Active or Inactive.
- [ ] Required client fields are validated before saving.
- [ ] Email addresses must use a valid email format.
- [ ] Invalid information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Inactive clients cannot be selected for new projects.
- [ ] Existing projects associated with inactive clients are preserved.
- [ ] Historical invoices associated with inactive clients are preserved.
- [ ] Client information is available for use when generating invoices.
- [ ] Unauthorized users cannot create, update, or deactivate client records.
- [ ] API endpoints are implemented and tested.
- [ ] Client Management screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing company information.
- Managing employee information.
- Managing role information and standard billing rates.
- Creating or maintaining projects.
- Assigning employees to project roles.
- Creating or maintaining project-specific billing rates.
- Creating, submitting, approving, or editing project time entries.
- Generating and maintaining invoices.
- Managing employee payroll, salaries, or benefits.
- Managing client authentication credentials or login accounts.
- Permanently deleting clients associated with existing projects or invoices.
- Reactivating previously deactivated clients.
