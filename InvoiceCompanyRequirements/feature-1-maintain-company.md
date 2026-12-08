# Feature: Maintain Company

**Feature ID:** 1

**Branch pattern:** `feature/feature-1-maintain-company`

**Status:** Draft

**Created:** 2026-12-07

**Input:** Maintain company information 

**Depends On:** None

---

## User Stories

### US-1.1: Create Company Information

**As a** Company Admin

**I want to** create the company's initial information

**So that** the system reflects the company's baseline information


### US-1.2: Update Information

**As a** Company Admin

**I want to** update information about the company

**So that** the company's information remains accurate and up to date

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain information for one company.
- **FR-002:** System MUST allow an authorized admin to create and update information about the company.
- **FR-003:** Company MUST include: CompanyID, CompanyName, Address, Website, PhoneNumber, Email, BusinessHours.
- **FR-004:** System MUST save information about the company.
- **FR-005:** System MUST display company information.
- **FR-006:** System MUST validate company information before allowing it to be saved, including valid email addresses and website URLs.
- **FR-007:** System MUST only allow authorized users to maintain company information.
- **FR-008:** System MUST display error messages if required input fields are invalid or empty.

---

## Key Entities

- **Invoice Company:** Sell services by the hour to build software.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Company | CompanyID | Integer | Primary Key, Unique Identifier, Required |
| Company | CompanyName | String | Required |
| Company | Address | String | Required |
| Company | PhoneNumber | String | Required |
| Company | Email | String | Required, Valid Email Format |
| Company | Website | String | Optional, Valid URL Format |
| Company | BusinessHours | String | Required |

### Associations

- **Company → Invoice:** One company can generate multiple invoices. Each invoice uses the company's information as the sender's information.

---

## Gherkin Acceptance Criteria

### US-1.1: Create Company

#### Scenario: Create company information (happy path)

- **Given** no company has been initialized in the system
- **And** the user is an authorized Company Admin
- **When** the Admin enters the company information
- **And** submits the information
- **Then** the system validates the information
- **And** the system saves the company information
- **And** the system displays the company information

#### Scenario: Create company with invalid information (failure / edge)

- **Given** no company has been initialized in the system
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid company information
- **And** submits the information
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

### US-1.2: Update Company Information

#### Scenario: Update Company Information (happy path)

- **Given** some company information is outdated or needs to be changed 
- **And** the user is an authorized Company Admin
- **When** the Admin changes existing company information
- **And** submits the changes
- **Then** the system validates the information
- **And** the system saves the company information
- **And** the system displays the updated company information

#### Scenario: Update Company Information with Invalid Information (failure / edge)

- **Given** some company information is outdated or needs to be changed 
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid information for existing company information 
- **And** submits the changes
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again


---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authenticated Company Admins can view company information. |
| **Write scope** | Only authenticated Company Admins can update company information. |
| **Create scope** | Only authenticated Company Admins can create the initial company record. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create or update company information. |
| **UI scope** | Company Admins can view and maintain CompanyID, CompanyName, Address, PhoneNumber, Email, Website, and BusinessHours. |
| **Implementation** | Authorization must be enforced by the backend/API. Users must authenticate using their credentials and have the Company Admin role before being allowed to create or update company information. The system must maintain only one company record. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/company` | Yes | Retrieve company information. |
| `POST` | `/api/company` | Yes | Create the initial company record. |
| `PUT` | `/api/company` | Yes | Update existing company information. |

**Request Body:**

```json
{
  "companyName": "Eagle Software Company",
  "address": "123 Main Street, Oklahoma City, OK",
  "phoneNumber": "405-454-4219",
  "email": "contact@eaglesoftware.com",
  "website": "https://www.eaglesoftware.com",
  "businessHours": "Monday-Friday, 8 AM - 5 PM"
}
```

**Response:**

```json
{
  "companyID": 1,
  "companyName": "Eagle Software Company",
  "address": "123 Main Street, Oklahoma City, OK",
  "phoneNumber": "405-454-4219",
  "email": "contact@eaglesoftware.com",
  "website": "https://www.eaglesoftware.com",
  "businessHours": "Monday-Friday, 8 AM - 5 PM"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or company information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized to access or maintain company information. |
| 409 | A company record already exists when attempting to create another one. |


## Screen Requirements

### Company Information — Route: `/company`

- **Purpose:** Allows an authorized Company Admin to view, create, and update company information.
- **Display:** Display the company's name, mailing address, phone number, email, website, and business hours.
- **Primary actions:** **Create Company** when no company record exists; **Edit** to modify existing company information; **Save Changes** to submit updates.
- **Input fields:**
  - Company Name (required)
  - Address (required)
  - Phone Number (required)
  - Email (required)
  - Website (optional)
  - Business Hours (required)
- **Dialogs:** Display a confirmation dialog before saving changes.
- **Empty state:** "No company information has been configured. Select Create Company to enter the company's information."
- **Loading state:** Display a loading indicator while company information is being retrieved or saved.
- **Error state:** Display an error message when required information is missing, email or website formats are invalid, or the information cannot be saved.

## Definition of Done

- [ ] Company Admin can create the initial company record.
- [ ] Company Admin can view company information.
- [ ] Company Admin can update existing company information.
- [ ] The system prevents multiple company records from being created.
- [ ] All required company fields are validated before saving.
- [ ] Email addresses must use a valid email format.
- [ ] Website URLs must use a valid URL format when provided.
- [ ] Invalid information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Unauthorized users cannot create or update company information.
- [ ] Company information is successfully retrieved through the API.
- [ ] API endpoints are implemented and tested.
- [ ] Company Information screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing employee information.
- Managing client information.
- Managing project information.
- Managing invoice information and invoice lines.
- Generating, editing, or sending invoices.
- Managing company user accounts and authentication credentials.
- Managing multiple companies or supporting multiple company profiles.
- Maintaining company financial records or accounting information.
