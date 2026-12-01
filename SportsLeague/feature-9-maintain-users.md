# Feature: Maintain Users

**Feature ID:** 9
**Branch pattern:** `feature-9-maintain-users`  
**Status:** Draft  
**Created:** 2026-10-20  
**Input:** The owner needs to create, view, update, and delete user accounts for managers, referees, and viewers.
**Related:** feature-1-maintain-sport, feature-2-maintain-league, feature-3-maintain-season, feature-4-maintain-team, feature-5-maintain-game, feature-6-maintain-player, feature-7-maintain-stats
---

## User Stories

### US-9.1: Create User

**As an** owner  
**I want to** create a manager or referee account  
**So that** managers and referees can access the system with the appropriate permissions.

**As a** user  
**I want to** create a user account  
**So that** my information and preferences can be saved for future visits.

### US-9.2: View User

**As an** owner  
**I want to** view information about a user  
**So that** I can review the user's account and contact information.

### US-9.3: Update User

**As a** user  
**I want to** update my own account information  
**So that** my account information and preferences remain accurate and up to date.

**As an** owner  
**I want to** update a user's account information and permissions  
**So that** I can maintain user account details and access privileges when necessary.

### US-9.4: Delete User

**As an** owner  
**I want to** delete a manager or referee account  
**So that** the account can no longer access the system.

**As a** user  
**I want to** delete my own account  
**So that** my account and associated personal information can be removed from the system. 

## Functional Requirements

- **FR-001:** The system MUST allow an authorized owner to create a user account.
- **FR-002:** The system MUST assign a unique UserID to each user account.
- **FR-003:** The system MUST store each user's first name, last name, role, email address, password, and date created.
- **FR-004:** The system MUST require a first name, last name, role, email address, and password when creating a user account.
- **FR-005:** The system MUST require each user's email address to be unique.
- **FR-006:** The system MUST store passwords and MUST NOT be null.
- **FR-007:** The system MAY store a user's phone number.
- **FR-008:** The system MUST allow users to create their own General User accounts.
- **FR-009:** The system MUST allow an authorized owner to view user account information.
- **FR-010:** The system MUST allow users to view their own account information.
- **FR-011:** The system MUST allow users to update their own account information, including their name, phone number, and preferences where supported.
- **FR-012:** The system MUST allow an authorized owner to update user account information and roles.
- **FR-013:** The system MUST allow users to change their passwords securely.
- **FR-014:** The system MUST allow an authorized owner to delete a user account.
- **FR-015:** The system MUST allow users to request deletion of their own accounts.
- **FR-016:** The system MUST create a Referee record associated with an existing User account when the user's role is Referee.
- **FR-017:** Each Referee record MUST reference a unique UserID.
- **FR-018:** The system MAY store a referee's certification level.
- **FR-019:** The system MUST create a TeamManager record associated with an existing User account when the user's role is Manager.
- **FR-020:** Each TeamManager record MUST reference a unique UserID.
- **FR-021:** The system MUST ensure that only authorized owners can assign or change privileged roles for Referees and Managers.
- **FR-022:** The system MUST allow publicly available website information to be viewed without requiring a user account or authentication.

---

## Key Entities

- **User:** Represents an individual with an account in the system. Stores the user's personal information, login credentials, role, and account status.
- **Referee:** Represents a referee who is associated with a User account and is authorized to officiate or monitor games. May include information such as certification level.
- **Manager:** Represents a team manager who is associated with a User account and is authorized to manage team-related information and record player game statistics.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| User | UserID | INT | Primary Key, NOT NULL, UNIQUE |
| User | FirstName | VARCHAR(50) | NOT NULL |
| User | LastName | VARCHAR(50) | NOT NULL |
| User | Role | VARCHAR(30) | NOT NULL, e.g., Referee, Manager, General User |
| User | Email | VARCHAR(255) | NOT NULL, UNIQUE |
| User | Password| VARCHAR(255) | NOT NULL, |
| User | PhoneNumber | VARCHAR(20) | Optional |
| User | DateCreated | DATETIME | NOT NULL |
| Referee | RefereeID | INT | Primary Key, NOT NULL, UNIQUE |
| Referee | UserID | INT | Foreign Key references User(UserID), NOT NULL, UNIQUE |
| Referee | CertifiedLevel | VARCHAR(50) | Optional |
| TeamManager | ManagerID | INT | Primary Key, NOT NULL, UNIQUE |
| TeamManager | UserID | INT | Foreign Key references User(UserID), NOT NULL, UNIQUE |

## Assumptions

- The Owner role does not require a separate User account or entity and is authorized to manage system data.
- Viewers, referees, and managers may share some capabilities, but each role has distinct permissions.
- Every manager and referee must have an associated User account, but not every User is a manager or referee.
- A User may have additional roles or permissions only when explicitly authorized by the system.

---

## Gherkin AC

### US-9.1: Create User

#### Scenario: Owner Creates a Manager or Referee Account Successfully (Happy Path)

- **Given** I am an authorized owner
- **When** I select **+ User**
- **And** I enter the required account information
- **And** I assign the role of Manager or Referee
- **And** I confirm the information
- **Then** the system creates a new user account with the assigned role
- **And** the account is saved and displayed in the list of users

#### Scenario: Create a Manager or Referee Account with Missing or Invalid Information (Bad Path)

- **Given** I am an authorized owner
- **When** I attempt to create a Manager or Referee account with missing or invalid information
- **Then** the system displays an error identifying the missing or invalid information
- **And** the system does not create the account
- **And** the system allows me to correct the information before submitting again

#### Scenario: User Creates a General User Account Successfully (Happy Path)

- **Given** I am visiting the website
- **When** I select **Create Account**
- **And** I enter the required account information
- **And** I confirm the information
- **Then** the system creates a new General User account
- **And** my information and preferences can be saved for future visits

#### Scenario: User Attempts to Create an Account with an Existing Email Address (Bad Path)

- **Given** a user account already exists with my email address
- **When** I attempt to create a new account using that email address
- **Then** the system displays an error indicating that the email address is already in use
- **And** the system does not create a duplicate account

### US-9.2: View User

#### Scenario: View User Information Successfully (Happy Path)

- **Given** I am an authorized owner
- **And** a user account exists in the system
- **When** I select a user from the list of users
- **Then** the system displays the user's account information and contact information

#### Scenario: View a User Account That Does Not Exist (Bad Path)

- **Given** I am an authorized owner
- **When** I attempt to view a user account that does not exist
- **Then** the system displays an appropriate message indicating that the user account could not be found
- **And** the system does not display incorrect or unrelated user information

### US-9.3: Update User

#### Scenario: User Updates Their Own Account Successfully (Happy Path)

- **Given** I am logged in to my user account
- **When** I open my account settings
- **And** I update my account information with valid information
- **And** I confirm the changes
- **Then** the system saves the updated account information
- **And** the updated information is displayed in my account

#### Scenario: User Updates Their Account with Invalid Information (Bad Path)

- **Given** I am logged in to my user account
- **When** I open my account settings
- **And** I enter missing or invalid information
- **And** I attempt to save the changes
- **Then** the system displays an error identifying the missing or invalid information
- **And** the system does not save the invalid changes
- **And** the system allows me to correct the information before submitting again

#### Scenario: Owner Updates a User Account Successfully (Happy Path)

- **Given** I am an authorized owner
- **And** a user account exists in the system
- **When** I select the user and click **Edit**
- **And** I update the user's account information or permissions
- **And** I confirm the changes
- **Then** the system saves the updated account information or permissions
- **And** the updated information is displayed in the list of users

#### Scenario: Owner Attempts to Update a User Account with Invalid Information (Bad Path)

- **Given** I am an authorized owner
- **And** a user account exists in the system
- **When** I select the user and click **Edit**
- **And** I enter missing or invalid information
- **And** I attempt to save the changes
- **Then** the system displays an error identifying the missing or invalid information
- **And** the system does not save the invalid changes
- **And** the system allows me to correct the information before submitting again

### US-9.4: Delete User

#### Scenario: Owner Delete a Manager or Referee Account Successfully (Happy Path)

- **Given** I am an authorized owner
- **And** an active Manager or Referee account exists in the system
- **When** I select the account and choose **Delete**
- **And** I confirm the action
- **Then** the system deletes the account
- **And** the account can no longer access features requiring an active account

#### Scenario: Owner Attempts to Delete a Nonexistent Account (Bad Path)

- **Given** I am an authorized owner
- **When** I attempt to delete a Manager or Referee account that does not exist
- **Then** the system displays an appropriate message indicating that the account could not be found
- **And** the system does not delete any other account

#### Scenario: User Deletes Their Own Account Successfully (Happy Path)

- **Given** I am logged in to my user account
- **When** I open my account settings and select **Delete Account**
- **And** I confirm the deletion
- **Then** the system processes the account deletion request
- **And** the system removes the account and associated personal information that is eligible for deletion
- **And** the system retains any records that must be preserved under applicable data-retention requirements

#### Scenario: User Cancels Their Account Deletion (Alternative Path)

- **Given** I am logged in to my user account
- **When** I select **Delete Account**
- **And** I cancel the deletion before confirming
- **Then** the system does not delete my account
- **And** my account remains active