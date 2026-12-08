# Feature: Operate Generate Invoice

**Feature ID:** 11

**Branch pattern:** `feature/feature-11-operate-generate-invoice`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Generate Invoices given data from the Company Admin, employees, and project

**Depends On:** feature-1, feature-2, feature-3, feature-4, feature-5, feature-6, feature-7, feature-8, feature-9, feature-10

---

## User Stories

### US-11.1: Generate an Invoice

**As a** Company Admin

**I want to** automatically generate an invoice using existing client, project, and approved time-entry information

**So that** I can save time instead of manually gathering and entering the billing information.

### US-11.2: Update a Generated Invoice

**As a** Company Admin

**I want to** update a generated invoice

**So that** I can correct or adjust the invoice information to ensure its accuracy.

### US-11.3: Remove an Outdated Invoice

**As a** Company Admin

**I want to** remove an outdated or unused generated draft invoice

**So that** the company only retains invoices it intends to use.

### US-11.4: Confirm an Invoice

**As a** Company Admin

**I want to** review and confirm a generated invoice before sending it to a client

**So that** I can verify its accuracy before billing the client.

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain invoice and invoice line information.
- **FR-002:** System MUST allow authorized users to generate, view, and update invoices.
- **FR-003:** Invoice MUST include: InvoiceID, ClientID, ClientNumber, Date, Term, ProjectID, Status, InvoiceTotal.
- **FR-004:** Invoice Line MUST include: InvoiceLineID, InvoiceID, Type, Rate, Date, Description, Hours, LineTotal.
- **FR-005:** System MUST associate each invoice with one existing client.
- **FR-006:** System MUST associate each invoice with one existing project.
- **FR-007:** System MUST ensure the invoice client matches the client associated with the selected project.
- **FR-008:** System MUST retrieve company information for use as the sender's information on generated invoices.
- **FR-009:** System MUST retrieve client information for use on generated invoices.
- **FR-010:** System MUST retrieve approved project time entries that have not already been invoiced.
- **FR-011:** System MUST use project time entries to generate invoice lines.
- **FR-012:** System MUST allow multiple project time entries with compatible billing rates and invoice line types to be grouped into one invoice line.
- **FR-013:** System MUST associate each invoice line with one existing invoice.
- **FR-014:** System MUST use the Rate stored on each ProjectTime record when generating invoice lines to preserve the rate that applied when the time entry was created.
- **FR-015:** System MUST calculate LineTotal by multiplying Rate by Hours, where applicable.
- **FR-016:** System MUST allow Hours to be optional depending on the invoice line type.
- **FR-017:** System MUST calculate InvoiceTotal using the associated invoice lines.
- **FR-018:** System MUST update InvoiceTotal when invoice lines are added, updated, or removed.
- **FR-019:** System MUST associate invoiced project time entries with their corresponding InvoiceLineID.
- **FR-020:** System MUST prevent project time entries from being included in multiple invoices.
- **FR-021:** System MUST allow authorized users to add, update, and remove invoice lines.
- **FR-022:** System MUST allow authorized users to edit generated invoices.
- **FR-023:** System MUST allow authorized users to update invoice status.
- **FR-024:** System MUST display invoice information and its associated invoice lines.
- **FR-025:** System MUST validate invoice and invoice line information before allowing it to be saved.
- **FR-026:** System MUST only allow authorized users to generate and maintain invoices.
- **FR-027:** System MUST display error messages if required input fields are invalid or empty.
- **FR-028:** System MUST save invoice and invoice line information.
- **FR-029:** System MUST preserve generated invoice records and their associated invoice lines.
---

## Key Entities

- **Invoice:** Stores the generated invoice information, including InvoiceID, ClientID, ClientNumber, ProjectID, Date, Term, Status, and InvoiceTotal. The generated invoice is initially saved as a Draft.
- **InvoiceLine:** Stores individual billing items on an invoice, including InvoiceLineID, InvoiceID, Type, Rate, Date, Description, Hours, and LineTotal.
- **Company:** Provides the company's business information, such as CompanyName, Address, Phone, Email, and WebsiteURL, to populate the sender information on generated invoices.
- **Client:** Provides the client's billing information, including ClientNumber, Name, Address, Phone, Email, and BillingTerms.
- **Project:** Identifies the project being billed and its associated client.
- **ProjectTime:** Provides approved, uninvoiced employee time entries used to generate invoice lines.
- **ProjectRate:** Provides the applicable project-specific billing rate associated with employee time entries.

---

## Initial Data Model

### Invoice (Existing Data)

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

### Invoice Line  (Existing Data)

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| InvoiceLine | InvoiceLineID | Integer | Primary Key, Unique, Required |
| InvoiceLine | InvoiceID | Integer | Foreign Key → Invoice.InvoiceID, Required |
| InvoiceLine | Type | String | Required |
| InvoiceLine | Rate | Decimal(10,2) | Required |
| InvoiceLine | Date | Date | Required |
| InvoiceLine | Description | String | Required |
| InvoiceLine | Hours | Decimal(6,2) | Optional, Depending on line type |
| InvoiceLine | LineTotal | Decimal(10,2) | Calculated from Rate × Hours, where applicable |

###  Existing Data Used

#### Company

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Company | CompanyID | Integer | Primary Key |
| Company | CompanyName | String | Required |
| Company | Address | String | Required, Invoice mailing address |
| Company | PhoneNumber | String | Required |
| Company | Email | String | Required |
| Company | Website | String | Optional |
| Company | BusinessHours | String | Required |

#### Client

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Client | ClientID | Integer | Primary Key |
| Client | ClientNumber | String | Unique, Required |
| Client | Name | String | Required |
| Client | Address | String | Required |
| Client | Phone | String | Required |
| Client | Email | String | Required |
| Client | BillingTerms | String | Required |

#### Project

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Project | ProjectID | Integer | Primary Key |
| Project | ProjectName | String | Required |
| Project | ClientID | Integer | Foreign Key → Client.ClientID |
| Project | Status | String | Required |

#### Project Time

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectTime | ProjectTimeID | Integer | Primary Key |
| ProjectTime | ProjectID | Integer | Foreign Key → Project.ProjectID |
| ProjectTime | Date | Date | Required |
| ProjectTime | Rate | Decimal(10,2) | Required |
| ProjectTime | Hours | Decimal(6,2) | Required |
| ProjectTime | InvoiceLineID | Integer | Foreign Key → InvoiceLine.InvoiceLineID, Optional |
| ProjectTime | ProjectRoleAssignmentID | Integer | References Project Role Assignment |
| ProjectTime | Status | String | Required |

#### Project Rate

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProjectRate | ProjectRateID | Integer | Primary Key |
| ProjectRate | RoleID | Integer | Foreign Key → Role.RoleID |
| ProjectRate | ProjectID | Integer | Foreign Key → Project.ProjectID |
| ProjectRate | Rate | Decimal(10,2) | Required |

### Associations

- **Company → Invoice:** Company information is used to populate the sender's information on generated invoices. One company can provide information for multiple invoices.
- **Client → Invoice:** One client can have multiple invoices. Each invoice belongs to exactly one client.
- **Project → Invoice:** One project can have multiple invoices over time. Each invoice belongs to exactly one project.
- **Invoice → InvoiceLine:** One invoice can contain multiple invoice lines. Each invoice line belongs to exactly one invoice.
- **Project → ProjectTime:** One project can have multiple project time entries through ProjectRate and ProjectRoleAssignment. Each project time entry belongs to one project through its assignment.
- **InvoiceLine → ProjectTime:** One invoice line can contain multiple project time entries. Each project time entry can be associated with zero or one invoice line.
- **ProjectRate → ProjectRoleAssignment:** One project rate can have multiple employee assignments. Each assignment references exactly one project rate.
- **ProjectRoleAssignment → ProjectTime:** One employee assignment can have multiple project time entries. Each project time entry belongs to exactly one assignment.

---

## Gherkin Acceptance Criteria

### US-11.1: Generate an Invoice

#### Scenario: Successfully generate an invoice (happy path)
- **Given** the Company Admin is authenticated
- **And** an active client has an existing project
- **And** the project has approved project time entries that have not been invoiced
- **When** the Company Admin selects the client and project to generate an invoice
- **And** the Company Admin selects the eligible project time entries to include
- **And** the Company Admin generates the invoice
- **Then** the system creates a Draft Invoice in Feature 9
- **And** the system automatically populates the invoice with the selected client and project information
- **And** the system creates invoice lines using the selected approved project time entries
- **And** the system calculates the invoice line totals and invoice total
- **And** the system associates the selected project time entries with their corresponding invoice lines

#### Scenario: Prevent generating an invoice without eligible time entries
- **Given** the Company Admin selects a project with no approved uninvoiced project time entries
- **When** the Company Admin attempts to generate an invoice
- **Then** the system prevents invoice generation
- **And** the system displays an appropriate message indicating that no eligible time entries are available

#### Scenario: Prevent including time entries that have already been invoiced
- **Given** the Company Admin selects a project containing approved project time entries
- **And** one or more selected time entries are already associated with an invoice line
- **When** the Company Admin attempts to generate an invoice using those time entries
- **Then** the system prevents the previously invoiced time entries from being included
- **And** the system preserves their existing invoice associations

#### Scenario: Prevent generating an invoice for an inactive client
- **Given** the Company Admin selects an inactive client
- **When** the Company Admin attempts to generate an invoice
- **Then** the system prevents invoice generation
- **And** the system displays an appropriate error message

#### Scenario: Prevent generating an invoice for a project belonging to another client
- **Given** the Company Admin selects a client and a project that belongs to a different client
- **When** the Company Admin attempts to generate an invoice
- **Then** the system prevents invoice generation
- **And** the system displays an appropriate error message

### US-11.2: Update a Generated Invoice

#### Scenario: Successfully update a generated draft invoice (happy path)
- **Given** the Company Admin has generated a Draft Invoice
- **When** the Company Admin updates the invoice information or invoice lines
- **And** the Company Admin saves the changes
- **Then** the system updates the existing Draft Invoice
- **And** the system recalculates the affected invoice line totals and invoice total
- **And** the system preserves the invoice's Draft status

#### Scenario: Prevent updating an invoice with invalid information
- **Given** the Company Admin has generated a Draft Invoice
- **When** the Company Admin enters invalid invoice information
- **And** attempts to save the changes
- **Then** the system prevents the update
- **And** the system displays appropriate validation errors
- **And** the existing invoice information remains unchanged

#### Scenario: Prevent updating a confirmed invoice
- **Given** the Company Admin has a Confirmed Invoice
- **When** the Company Admin attempts to update the invoice
- **Then** the system prevents the update
- **And** the confirmed invoice information remains unchanged

### US-11.3: Remove an Outdated Invoice

#### Scenario: Successfully remove a generated draft invoice (happy path)
- **Given** the Company Admin has an outdated or unused Draft Invoice
- **When** the Company Admin chooses to remove the invoice
- **And** confirms the removal
- **Then** the system deletes the Draft Invoice and its associated invoice lines
- **And** the system releases any associated project time entries by clearing their InvoiceLineID
- **And** the released project time entries become available for future invoicing

#### Scenario: Cancel removal of a generated draft invoice
- **Given** the Company Admin has a Draft Invoice
- **When** the Company Admin chooses to remove the invoice
- **And** cancels the removal
- **Then** the system preserves the invoice and its associated invoice lines
- **And** the associated project time entries remain linked to their invoice lines

#### Scenario: Prevent removing a confirmed invoice
- **Given** the Company Admin has a Confirmed Invoice
- **When** the Company Admin attempts to remove the invoice
- **Then** the system prevents the removal
- **And** the confirmed invoice and its associated records remain unchanged

### US-11.4: Confirm an Invoice

#### Scenario: Successfully confirm a generated invoice (happy path)
- **Given** the Company Admin has a valid Draft Invoice
- **And** the invoice contains at least one invoice line
- **When** the Company Admin reviews and confirms the invoice
- **Then** the system changes the invoice status to Confirmed
- **And** the system prevents further modifications to the invoice and its invoice lines
- **And** the system preserves the confirmed invoice and its associated project time entries

#### Scenario: Prevent confirming an invoice without invoice lines
- **Given** the Company Admin has a Draft Invoice without any invoice lines
- **When** the Company Admin attempts to confirm the invoice
- **Then** the system prevents confirmation
- **And** the system displays an appropriate error message

#### Scenario: Prevent confirming an invoice with invalid information
- **Given** the Company Admin has a Draft Invoice containing invalid or incomplete information
- **When** the Company Admin attempts to confirm the invoice
- **Then** the system prevents confirmation
- **And** the system displays appropriate validation errors
- **And** the invoice remains in Draft status

#### Scenario: Prevent confirming an already confirmed invoice
- **Given** the Company Admin has already confirmed an invoice
- **When** the Company Admin attempts to confirm the same invoice again
- **Then** the system prevents the operation
- **And** the existing confirmed invoice remains unchanged

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Company Admins can view all invoices, invoice lines, company information, client information, project information, and eligible project time entries. |
| **Write scope** | Company Admins can update Draft invoices and their associated invoice lines. Confirmed invoices cannot be modified. |
| **Create scope** | Company Admins can generate Draft invoices using existing client, project, and approved uninvoiced project time information. |
| **Access restrictions** | Only authenticated Company Admins can generate, view, update, remove, or confirm invoices. Employees cannot generate or maintain invoices. |
| **UI scope** | Company Admins can select a client, project, and eligible project time entries; review generated invoice information; and maintain invoice fields and invoice lines while the invoice is in Draft status. |
| **Data restrictions** | The selected project must belong to the selected client. Only approved project time entries that have not already been associated with an invoice line can be included. |
| **Historical data** | Confirmed invoices and their associated invoice lines and project time entries must be preserved. Removing a Draft invoice must release its associated project time entries by clearing their InvoiceLineID. |
| **Implementation** | Authorization must be enforced by the backend/API. The system must validate client/project relationships, project time eligibility, and invoice status before performing operations. Invoice generation and project time association must be completed within a database transaction to prevent partially generated invoices. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/invoices` | Yes | Retrieve existing invoices. |
| `GET` | `/api/invoices/{invoiceID}` | Yes | Retrieve an invoice and its associated invoice lines. |
| `GET` | `/api/projects/{projectID}/eligible-time` | Yes | Retrieve approved project time entries for the selected project that have not already been invoiced. |
| `POST` | `/api/invoices/generate` | Yes | Generate a populated Draft invoice using selected client, project, and project time information. |
| `PUT` | `/api/invoices/{invoiceID}` | Yes | Update an existing Draft invoice. |
| `DELETE` | `/api/invoices/{invoiceID}` | Yes | Remove a Draft invoice, its associated lines, and release its associated project time entries. |
| `POST` | `/api/invoices/{invoiceID}/lines` | Yes | Add an invoice line to a Draft invoice. |
| `PUT` | `/api/invoices/{invoiceID}/lines/{invoiceLineID}` | Yes | Update an existing invoice line. |
| `DELETE` | `/api/invoices/{invoiceID}/lines/{invoiceLineID}` | Yes | Remove an invoice line and release its associated project time entries. |
| `PATCH` | `/api/invoices/{invoiceID}/confirm` | Yes | Confirm a valid Draft invoice and prevent further modifications. |

**Generate Invoice Request Body:**

The Company Admin supplies the selected client, project, and project time entries. The system retrieves the remaining information from existing records.

```json
{
  "clientID": 1,
  "projectID": 1,
  "date": "2026-12-07",
  "term": "Net 30",
  "projectTimeIDs": [101, 102, 103]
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
  "term": "Net 30",
  "status": "Draft",
  "invoiceTotal": 450.00,
  "invoiceLines": [
    {
      "invoiceLineID": 1,
      "invoiceID": 1,
      "type": "Development",
      "rate": 75.00,
      "date": "2026-12-07",
      "description": "Development work",
      "hours": 6.00,
      "lineTotal": 450.00
    }
  ]
}
```

**API Rules:**

- The system must retrieve company and client information from their existing records rather than requiring the Company Admin to enter those details again.
- The system must validate that the selected project belongs to the selected client.
- The system must verify that every selected project time entry belongs to the selected project, is Approved, and has not already been invoiced.
- The system must use the Rate stored on each ProjectTime record as the billing rate. This preserves the rate that applied when the time entry was created.
- The system must create the Invoice and InvoiceLine records and update the associated ProjectTime.InvoiceLineID values in one database transaction.
- The system must calculate invoice line totals and the invoice total on the backend.
- The system must preserve the Draft status after generation.
- Existing invoice maintenance and confirmation operations should follow the rules established in Feature 9.

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or invoice information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to generate or maintain invoices. |
| 404 | The selected client, project, invoice, or project time entry does not exist. |
| 409 | The client and project do not match, the client is inactive, a selected time entry is not eligible, or the invoice cannot be modified because it is Confirmed. |

## Screen Requirements

### Invoice Generation — Route: `/invoices/generate`

- **Purpose:** Allows Company Admins to automatically generate a populated Draft invoice using existing client, project, and approved project time information.
- **Display:** Display available clients, projects associated with the selected client, and eligible approved project time entries for the selected project.
- **Primary actions:** **Generate Invoice** to create a populated Draft invoice; **Cancel** to leave the generation screen without creating an invoice.
- **Input fields:**
  - Client selector.
  - Project selector, filtered by the selected client.
  - Invoice Date.
  - Payment Term.
  - Project Time Entry selector, displaying relevant dates, employee information, hours, and recorded rates.
- **Generation behavior:**
  - Retrieve company and client information automatically.
  - Populate invoice header information using the selected client and project.
  - Create invoice lines from the selected project time entries.
  - Allow compatible project time entries to be grouped into an invoice line.
  - Calculate invoice line totals and the invoice total.
  - Associate selected project time entries with their corresponding invoice lines.
  - Save the generated invoice with Draft status.
- **Dialogs:** Confirmation dialog before generating the invoice.
- **Empty state:** "No approved, uninvoiced project time entries are available for this project."
- **Loading state:** Display a loading indicator while clients, projects, eligible time entries, or generated invoice information are being retrieved or saved.
- **Error state:** Display an appropriate error message when generation fails or selected information is invalid.

### Invoice Details — Route: `/invoices/{invoiceID}`

- **Purpose:** Allows Company Admins to review and maintain generated invoice information before confirming the invoice.
- **Display:** Display company information, client billing information, project information, invoice header details, invoice lines, and calculated invoice totals.
- **Primary actions:** **Save Changes**, **Add Invoice Line**, **Remove Invoice Line**, and **Confirm Invoice** while the invoice is in Draft status.
- **Input fields:**
  - Invoice Date.
  - Payment Term.
  - Invoice Line Type.
  - Invoice Line Rate.
  - Invoice Line Date.
  - Invoice Line Description.
  - Invoice Line Hours, when applicable.
- **Display-only fields:** Invoice ID, Client Number, calculated LineTotal, calculated InvoiceTotal, and associated project time entries.
- **Dialogs:** Confirmation dialog before removing a Draft invoice or confirming an invoice.
- **Status behavior:**
  - Draft invoices can be updated and removed.
  - Confirmed invoices and their invoice lines are read-only.
- **Empty state:** "No invoice lines have been added to this invoice."
- **Loading state:** Display a loading indicator while invoice information is being retrieved or saved.
- **Error state:** Display appropriate validation errors or messages when invoice information cannot be retrieved, updated, removed, or confirmed.

## Definition of Done

- [ ] Company Admins can retrieve existing clients and projects for invoice generation.
- [ ] Company Admins can retrieve approved project time entries that have not already been invoiced.
- [ ] Company Admins can select a client, project, and project time entries to generate an invoice.
- [ ] The system prevents generation for inactive clients.
- [ ] The system validates that the selected project belongs to the selected client.
- [ ] The system prevents unapproved or previously invoiced project time entries from being included.
- [ ] The system automatically retrieves company and client information for generated invoices.
- [ ] The system creates a populated Draft Invoice using the existing Invoice entity from Feature 9.
- [ ] The system creates InvoiceLine records using the selected project time entries.
- [ ] Multiple compatible project time entries can be grouped into one invoice line.
- [ ] Invoice lines use the rate snapshot stored on their associated ProjectTime records.
- [ ] Each selected project time entry is associated with its corresponding InvoiceLineID.
- [ ] A project time entry cannot be associated with more than one invoice line.
- [ ] Invoice line totals and invoice totals are calculated correctly.
- [ ] Company Admins can update generated Draft invoices and their invoice lines.
- [ ] Company Admins can remove generated Draft invoices.
- [ ] Removing a Draft invoice or invoice line releases associated project time entries for future invoicing.
- [ ] Company Admins can confirm valid Draft invoices containing at least one invoice line.
- [ ] Confirmed invoices and their associated invoice lines cannot be modified or removed.
- [ ] Generated invoice records and associated historical project time entries are preserved.
- [ ] Required fields and invoice relationships are validated before saving.
- [ ] Appropriate error messages are displayed for invalid or unauthorized operations.
- [ ] Invoice generation and project time associations are handled transactionally.
- [ ] API endpoints are implemented and tested.
- [ ] Invoice Generation and Invoice Details screens are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing company information.
- Managing employee information and employee status.
- Managing roles and standard rates.
- Managing client information.
- Managing project information and project status.
- Managing project rates.
- Managing employee project role assignments.
- Creating, updating, approving, or rejecting official project time entries.
- Starting, pausing, resuming, or stopping timer sessions.
- Submitting tracked time from Feature 10.
- Managing invoice records and invoice lines independently of the generation workflow beyond the maintenance operations established in Feature 9.
- Generating a formatted invoice document or PDF.
- Sending invoices to clients through email or external services.
- Processing payments or maintaining payment transactions.
- Generating accounts receivable or financial reports.
- Payroll and employee compensation.
- Permanently deleting confirmed invoices or their associated records.