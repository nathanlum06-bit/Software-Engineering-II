# Feature: Maintain Invoice

**Feature ID:** 9

**Branch pattern:** `feature/feature-9-maintain-invoice`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain Invoice 

**Depends On:** feature-1, feature-2, feature-3, feature-4, feature-5, feature-6, feature-7, feature-8

---

## User Stories

### US-9.1: Create an Invoice

**As a** Company Admin

**I want to** create a new invoice for a client and project

**So that** the company can charge clients for completed work.

### US-9.2: Update an Invoice

**As a** Company Admin

**I want to** update an existing invoice

**So that** invoice information remains accurate before it is finalized.

### US-9.3: Remove an Outdated Invoice

**As a** Company Admin

**I want to** remove outdated or unused draft invoices

**So that** the company only retains invoices it intends to use.

### US-9.4: Confirm an Invoice

**As a** Company Admin

**I want to** review and confirm an invoice before sending it to a client

**So that** I can verify its accuracy before billing the client.


---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain invoice information.
- **FR-002:** System MUST allow authorized users to create, view, and update invoices.
- **FR-003:** Invoice MUST include: InvoiceID, ClientID, ClientNumber, Date, Term, ProjectID, Status, InvoiceTotal.
- **FR-004:** Invoice Line MUST include: InvoiceLineID, InvoiceID, Type, Rate, Date, Description, Hours, LineTotal.
- **FR-005:** System MUST associate each invoice with exactly one existing project and one existing client.
- **FR-006:** System MUST ensure the invoice client matches the client associated with the selected project.
- **FR-007:** System MUST retrieve the associated client information when displaying invoice records.
- **FR-008:** System MUST associate each invoice line with an existing invoice.
- **FR-009:** System MUST calculate LineTotal by multiplying Rate by Hours
- **FR-010:** System MUST calculate InvoiceTotal using the associated invoice lines.
- **FR-011:** System MUST prevent project time entries from being included in multiple invoices.
- **FR-012:** System MUST associate invoiced project time entries with their corresponding InvoiceLineID.
- **FR-013:** System MUST update InvoiceTotal when invoice lines are added, updated, or removed.
- **FR-014:** System MUST allow authorized users to confirm Draft invoices. Confirmed invoices cannot be returned to Draft status.
- **FR-015:** System MUST save invoice and invoice line information.
- **FR-016:** System MUST display invoice information and associated invoice lines.
- **FR-017:** System MUST validate invoice and invoice line information before allowing it to be saved.
- **FR-018:** System MUST only allow authorized users to maintain invoice information.
- **FR-019:** System MUST display error messages if required input fields are invalid or empty.
- **FR-020:** System MUST preserve invoice records and their associated invoice lines.

---

## Key Entities

- **Invoice:** Represents a bill issued by the company to a client for work completed on a specific project. Attributes include InvoiceID, ClientID, ClientNumber, Date, Term, ProjectID, Status, and InvoiceTotal.

- **InvoiceLine:** Represents an individual charge included on an invoice. Attributes include InvoiceLineID, InvoiceID, Type, Rate, Date, Description, Hours, and LineTotal. 

- **Client:** Represents the customer receiving the invoice. The invoice references the ClientID and retains the ClientNumber associated with the client.

- **Project:** Represents the project for which the client is being billed. Each invoice is associated with exactly one project.

- **ProjectTime:** Represents approved employee time entries that have not already been invoiced. Eligible project time entries can be associated with invoice lines through InvoiceLineID.

---

## Initial Data Model

## Invoice

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Invoice | InvoiceID | Integer | Primary Key, Unique, Required |
| Invoice | ClientID | Integer | Foreign Key → Client.ClientID, Required |
| Invoice | ClientNumber | String | Required |
| Invoice | Date | Date | Required |
| Invoice | Term | String | Required |
| Invoice | ProjectID | Integer | Foreign Key → Project.ProjectID, Required |
| Invoice | Status | String | Required |
| Invoice | InvoiceTotal | Decimal(10,2) | Calculated from invoice lines |

## Invoice Line

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| InvoiceLine | InvoiceLineID | Integer | Primary Key, Unique, Required |
| InvoiceLine | InvoiceID | Integer | Foreign Key → Invoice.InvoiceID, Required |
| InvoiceLine | Type | String | Required |
| InvoiceLine | Rate | Decimal(10,2) | Required |
| InvoiceLine | Date | Date | Required |
| InvoiceLine | Description | String | Required |
| InvoiceLine | Hours | Decimal(6,2) | Required |
| InvoiceLine | LineTotal | Decimal(10,2) | Calculated from Rate × Hours, where applicable |


### Associations

- **Client → Invoice:** One-to-many. A client can have multiple invoices, but each invoice belongs to exactly one client through ClientID.

- **Project → Invoice:** One-to-many. A project can have multiple invoices, but each invoice belongs to exactly one project through ProjectID.

- **Invoice → InvoiceLine:** One-to-many. An invoice can contain multiple invoice lines, but each invoice line belongs to exactly one invoice through InvoiceID.

- **InvoiceLine → ProjectTime:** One-to-many. An invoice line can be associated with multiple project time entries, but each project time entry can be associated with zero or one invoice line through InvoiceLineID.

- **Project → ProjectTime:** One-to-many through ProjectRoleAssignment and ProjectRate. A project can have multiple time entries, and each time entry belongs to one project through its assignment.

---

### US-9.1: Create an Invoice

#### Scenario: Successfully create an invoice (happy path)

- **Given** the Company Admin is authenticated
- **And** an active client and a project belonging to that client exist
- **When** the Company Admin enters the required invoice information
- **And** submits the invoice
- **Then** the system creates the invoice
- **And** associates it with the selected client and project
- **And** assigns it a Draft status

#### Scenario: Create an invoice with invalid information (failure / edge)

- **Given** the Company Admin is creating an invoice
- **And** required invoice information is missing or invalid
- **When** the Company Admin submits the invoice
- **Then** the system displays validation errors
- **And** the invalid invoice is not saved
- **And** the system provides a way to correct the information

### US-9.2: Update an Invoice

#### Scenario: Successfully update a draft invoice (happy path)

- **Given** a Draft invoice exists
- **And** the Company Admin is authorized to update it
- **When** the Company Admin modifies the invoice information
- **And** saves the changes
- **Then** the system updates the invoice
- **And** displays the updated invoice information

#### Scenario: Update an invoice with invalid information (failure / edge)

- **Given** a Draft invoice exists
- **And** the Company Admin is updating the invoice
- **When** the Company Admin enters missing or invalid information
- **And** saves the changes
- **Then** the system displays validation errors
- **And** the invalid changes are not saved
- **And** the system provides a way to correct the information

#### Scenario: Attempt to update a confirmed invoice (failure / edge)

- **Given** a Confirmed invoice exists
- **And** the Company Admin is viewing the invoice
- **When** the Company Admin attempts to modify the invoice
- **And** submits the changes
- **Then** the system prevents the update
- **And** the existing invoice information remains unchanged
- **And** the system explains that confirmed invoices cannot be edited

### US-9.3: Remove an Outdated Invoice

#### Scenario: Successfully remove a draft invoice (happy path)

- **Given** a Draft invoice exists
- **And** the Company Admin is viewing the invoice
- **When** the Company Admin chooses to remove the invoice
- **And** confirms the removal
- **Then** the system deletes the draft invoice
- **And** the invoice no longer appears in the invoice list

#### Scenario: Cancel removal of a draft invoice (failure / edge)

- **Given** a Draft invoice exists
- **And** the Company Admin has selected the removal option
- **When** the system requests confirmation
- **And** the Company Admin cancels the removal
- **Then** the system cancels the deletion
- **And** the invoice remains unchanged

#### Scenario: Attempt to remove a confirmed invoice (failure / edge)

- **Given** a Confirmed invoice exists
- **And** the Company Admin is viewing the invoice
- **When** the Company Admin attempts to remove the invoice
- **And** confirms the removal
- **Then** the system prevents the deletion
- **And** the invoice remains unchanged
- **And** the system explains that only Draft invoices can be removed

### US-9.4: Confirm an Invoice

#### Scenario: Successfully confirm a draft invoice (happy path)

- **Given** a Draft invoice exists
- **And** the invoice contains valid information and at least one invoice line
- **When** the Company Admin reviews the invoice
- **And** confirms the invoice
- **Then** the system changes the invoice status to Confirmed
- **And** prevents further editing of the invoice
- **And** preserves the invoice lines and calculated total

#### Scenario: Confirm an invoice without invoice lines (failure / edge)

- **Given** a Draft invoice exists
- **And** the invoice does not contain any invoice lines
- **When** the Company Admin attempts to confirm the invoice
- **And** submits the confirmation
- **Then** the system prevents confirmation
- **And** the invoice remains in Draft status
- **And** the system explains that at least one invoice line is required

#### Scenario: Confirm an invoice with invalid information (failure / edge)

- **Given** a Draft invoice exists
- **And** the invoice contains missing or invalid information
- **When** the Company Admin attempts to confirm the invoice
- **And** submits the confirmation
- **Then** the system displays validation errors
- **And** the invoice remains in Draft status
- **And** the system provides a way to correct the information

### US-9.5: Associate Project Time Entries with an Invoice Line

#### Scenario: Successfully associate eligible project time entries (happy path)

- **Given** a Draft invoice exists
- **And** the invoice contains an invoice line
- **And** approved project time entries exist for the invoice's project
- **And** the project time entries have not already been invoiced
- **When** the Company Admin selects the eligible project time entries
- **And** associates them with the invoice line
- **Then** the system associates the selected project time entries with the invoice line
- **And** updates each project time entry's InvoiceLineID
- **And** includes the associated time entries in the invoice line's calculated total

#### Scenario: Attempt to associate project time entries that have already been invoiced (failure / edge)

- **Given** a Draft invoice exists
- **And** an invoice line exists
- **And** a project time entry is already associated with another invoice line
- **When** the Company Admin attempts to associate that project time entry with the invoice line
- **Then** the system prevents the association
- **And** the existing invoice line association remains unchanged
- **And** the system explains that the project time entry has already been invoiced

#### Scenario: Release project time entries when an invoice line is removed (happy path)

- **Given** a Draft invoice exists
- **And** an invoice line is associated with project time entries
- **When** the Company Admin removes the invoice line
- **And** confirms the removal
- **Then** the system removes the invoice line
- **And** clears the InvoiceLineID from its associated project time entries
- **And** makes those project time entries available for invoicing again

#### Scenario: Release project time entries when a Draft invoice is deleted (happy path)

- **Given** a Draft invoice exists
- **And** its invoice lines are associated with project time entries
- **When** the Company Admin deletes the Draft invoice
- **And** confirms the deletion
- **Then** the system deletes the invoice and its associated invoice lines
- **And** clears the InvoiceLineID from the associated project time entries
- **And** makes those project time entries available for invoicing again

#### Scenario: Eligibility failure (bad path)

- **Given** a Draft invoice exists
- **And** an invoice line exists
- **And** a project time entry has not been approved
- **When** the Company Admin attempts to associate that time entry with the invoice line
- **Then** the system prevents the association
- **And** the project time entry remains unassociated with an invoice line
- **And** the system explains that only approved project time entries can be invoiced


---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Company Admins can view all invoices and their associated invoice lines. |
| **Write scope** | Only Company Admins can update Draft invoices and their associated invoice lines. |
| **Create scope** | Only Company Admins can create invoices and maintain their invoice lines. |
| **Access restrictions** | Only authenticated Company Admins can create, view, update, delete, or confirm invoices. |
| **UI scope** | Company Admins can view and maintain InvoiceID, ClientID, ClientNumber, Date, Term, ProjectID, Status, InvoiceTotal, and associated invoice line information. |
| **Client and project association** | Each invoice must reference an existing client and project. The selected project must belong to the selected client. |
| **Time entry eligibility** | Only approved project time entries that have not already been invoiced can be associated with invoice lines. |
| **Time entry ownership** | Each project time entry can be associated with no more than one invoice line. |
| **Draft invoice changes** | Project time entries associated with a Draft invoice must be released if their invoice line is removed or the invoice is deleted. This allows them to be invoiced later. |
| **Confirmation** | Confirming an invoice locks its information and preserves its invoice lines and associated project time entries. |
| **History preservation** | Confirmed invoices and their associated invoice lines must be preserved. |
| **Implementation** | Authorization must be enforced by the backend/API. All invoice operations must verify that the authenticated user is a Company Admin. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/invoices` | Yes | Retrieve all invoices. |
| `GET` | `/api/invoices/{invoiceID}` | Yes | Retrieve a specific invoice and its associated invoice lines. |
| `POST` | `/api/invoices` | Yes | Create a new Draft invoice. |
| `PUT` | `/api/invoices/{invoiceID}` | Yes | Update an existing Draft invoice. |
| `DELETE` | `/api/invoices/{invoiceID}` | Yes | Delete a Draft invoice and its associated invoice lines. |
| `GET` | `/api/invoices/{invoiceID}/eligible-time` | Yes | Retrieve approved project time entries that have not been invoiced for the selected project. |
| `POST` | `/api/invoices/{invoiceID}/lines` | Yes | Add an invoice line to a Draft invoice. |
| `POST` | `/api/invoices/{invoiceID}/lines/{invoiceLineID}/time-entries` | Yes | Associate eligible project time entries with an invoice line. | 
| `PUT` | `/api/invoices/{invoiceID}/lines/{invoiceLineID}` | Yes | Update an existing invoice line. |
| `DELETE` | `/api/invoices/{invoiceID}/lines/{invoiceLineID}` | Yes | Remove an invoice line from a Draft invoice and release its associated project time entries. |
| `PATCH` | `/api/invoices/{invoiceID}/confirm` | Yes | Confirm a Draft invoice and prevent further editing. |

**Request Body — Create Invoice:**

```json
{
  "clientID": 1,
  "projectID": 1,
  "date": "2026-12-07",
  "term": "4th Quarter"
}
```

**Response:**

```json
{
  "invoiceID": 1,
  "clientID": 1,
  "clientNumber": "C001",
  "projectID": 1,
  "date": "2026-12-07",
  "term": "4th Quarter",
  "status": "Draft",
  "invoiceTotal": 0.00,
  "invoiceLines": []
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or invoice information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or maintain invoices.|
| 404 | Invoice, invoice line, client, project, or other referenced resource does not exist. |
| 409 | Operation conflicts with the current invoice status, the selected project does not belong to the selected client, or a project time entry has already been invoiced. |


## Screen Requirements

### Invoice List — Route: `/invoices`

- **Purpose:** Allows Company Admins to view and manage existing invoices.
- **Display:** InvoiceID, ClientNumber, Client Name, Project Name, Date, Term, InvoiceTotal, and Status.
- **Primary actions:** **Create Invoice**, **View Invoice**, **Edit Invoice**, **Delete Invoice**, and **Confirm Invoice** when applicable.
- **Input fields:** Client, Project, Date, and Term when creating an invoice.
- **Dialogs:** Confirmation dialog before deleting or confirming an invoice.
- **Empty state:** "No invoices have been created."
- **Loading state:** Display a loading indicator while invoices are being retrieved or saved.
- **Error state:** Display an error message when invoices cannot be retrieved, created, updated, or deleted.

### Invoice Details — Route: `/invoices/{invoiceID}`

- **Purpose:** Allows Company Admins to view and maintain an invoice and its associated invoice lines.
- **Display:** InvoiceID, ClientNumber, Client information, Project information, Date, Term, Status, InvoiceTotal, and associated invoice lines.
- **Primary actions:** **Save Changes**, **Add Invoice Line**, **Remove Invoice Line**, and **Confirm Invoice** when applicable.
- **Input fields:** Client, Project, Date, Term, and invoice line Type, Rate, Date, Description, and Hours when applicable.
- **Dialogs:** Confirmation dialog before removing an invoice line or confirming an invoice.
- **Empty state:** "No invoice lines have been added to this invoice."
- **Loading state:** Display a loading indicator while invoice information and associated lines are being retrieved or saved.
- **Error state:** Display an error message when invoice or invoice line information is invalid or cannot be saved.
- **Status restrictions:** Draft invoices and their lines can be maintained. Confirmed invoices and their lines are read-only.
- **Calculated values:** LineTotal and InvoiceTotal must be calculated by the system rather than manually entered.
- **Time entry selection:** Company Admins can select approved project time entries that have not already been invoiced when creating invoice lines from project time.

## Definition of Done

- [ ] Company Admins can create new Draft invoices.
- [ ] Company Admins can view existing invoices and their associated invoice lines.
- [ ] Company Admins can update Draft invoices.
- [ ] Company Admins can delete Draft invoices and their associated invoice lines.
- [ ] Each invoice references exactly one existing client and one existing project.
- [ ] The selected project must belong to the selected client.
- [ ] New invoices are assigned a Draft status by default.
- [ ] Company Admins can add, update, and remove invoice lines from Draft invoices.
- [ ] Only approved project time entries that have not already been invoiced can be associated with invoice lines.
- [ ] A project time entry cannot be associated with more than one invoice line.
- [ ] Project time entries are released when their associated invoice line is removed or their Draft invoice is deleted.
- [ ] Invoice lines can be created from eligible project time entries.
- [ ] LineTotal is calculated using Rate multiplied by Hours when applicable.
- [ ] InvoiceTotal is calculated from the associated invoice lines.
- [ ] InvoiceTotal is recalculated when invoice lines are added, updated, or removed.
- [ ] An invoice must contain at least one invoice line before it can be confirmed.
- [ ] Company Admins can confirm valid Draft invoices.
- [ ] Confirmed invoices and their associated invoice lines cannot be modified or deleted.
- [ ] Confirmed invoices and their associated project time entries are preserved.
- [ ] Required fields and business rules are validated before saving.
- [ ] Invalid information is not saved.
- [ ] Appropriate error messages are displayed for invalid operations.
- [ ] Unauthorized users cannot perform restricted invoice operations.
- [ ] API endpoints are implemented and tested.
- [ ] Invoice List and Invoice Details screens are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing company information.
- Managing employees and employee status.
- Managing roles and standard rates.
- Managing clients and client information.
- Managing projects and project status.
- Managing project-specific rates.
- Managing employee project role assignments.
- Creating, updating, approving, or deleting project time entries.
- Generating formatted invoice documents or PDFs.
- Sending invoices to clients through email or other communication services.
- Recording client payments or processing transactions.
- Managing accounts receivable or financial reporting.
- Permanent deletion of confirmed invoices.