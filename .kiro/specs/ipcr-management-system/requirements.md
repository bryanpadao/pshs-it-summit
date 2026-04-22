# Requirements Document - IPCR Management System

## Introduction

The IPCR (Individual Performance Commitment and Review) Management System is a web-based application that digitizes the performance evaluation process for Philippine Science High School – Zamboanga Regional Campus (PSHS-ZRC). The system manages the complete IPCR lifecycle from commitment creation through final evaluation, supporting 90 employees across multiple organizational levels with role-based access control and automated score calculation.

## Glossary

- **IPCR_System**: The web-based Individual Performance Commitment and Review Management System
- **Employee**: A PSHS-ZRC staff member who creates performance commitments and receives evaluations
- **Supervisor**: A user who approves employee commitments and provides performance ratings
- **Committee_Chair**: A user who provides committee-level performance ratings
- **Director**: A user who provides final authoritative performance ratings
- **Admin**: A user with system administration privileges
- **Rater**: Any user assigned to evaluate an employee's performance (Supervisor, Committee_Chair, or Director)
- **IPCR_Record**: A single performance evaluation record for one employee in one period
- **Commitment_Phase**: The period when employees set performance targets
- **Review_Phase**: The period when raters evaluate employee performance
- **Evaluation_Period**: A defined timeframe for performance evaluation (e.g., semester, year)
- **Strategic_Function**: Performance targets related to high-level organizational goals (30% weight)
- **Core_Function**: Performance targets related to primary job responsibilities (40% weight)
- **Support_Function**: Performance targets related to administrative and support activities (30% weight)
- **Final_Score**: The weighted average of all ratings across the three functions
- **Google_Sheets_Database**: The Google Sheets workbook serving as the system's data store
- **Workflow_Status**: The current state of an IPCR record in the approval workflow
- **Audit_Log**: A record of all critical system operations for accountability

## Requirements

### Requirement 1: User Authentication and Authorization

**User Story:** As a PSHS-ZRC employee, I want to securely access the IPCR system using my Google account, so that my data is protected and I can only access information I'm authorized to see.

#### Acceptance Criteria

1. WHEN a user accesses the IPCR_System, THE IPCR_System SHALL authenticate the user via Google OAuth 2.0
2. WHEN a user is authenticated, THE IPCR_System SHALL retrieve the user's roles from the Google_Sheets_Database
3. WHEN a user attempts to access a resource, THE IPCR_System SHALL verify the user has the required permission for that resource
4. WHEN an Employee attempts to access an IPCR_Record, THE IPCR_System SHALL allow access only if the record belongs to that Employee
5. WHEN a Supervisor attempts to access an IPCR_Record, THE IPCR_System SHALL allow access only if the record belongs to a direct report of that Supervisor
6. WHEN a Rater attempts to access an IPCR_Record, THE IPCR_System SHALL allow access only if the Rater is assigned to that record
7. WHEN a Director attempts to access an IPCR_Record, THE IPCR_System SHALL allow access only if the record belongs to an Employee in the Director's department
8. WHERE a user has Admin role, THE IPCR_System SHALL allow access to all IPCR_Records

### Requirement 2: IPCR Record Creation and Management

**User Story:** As an Employee, I want to create and manage my IPCR commitments, so that I can document my performance targets for the evaluation period.

#### Acceptance Criteria

1. WHEN an Employee creates an IPCR_Record for an Evaluation_Period, THE IPCR_System SHALL initialize the record with status "Draft"
2. THE IPCR_System SHALL allow only one active IPCR_Record per Employee per Evaluation_Period
3. WHILE an IPCR_Record has status "Draft", THE IPCR_System SHALL allow the Employee to edit commitment data
4. WHEN an Employee adds a performance target, THE IPCR_System SHALL require description, success indicators, and timeline
5. WHEN an Employee finalizes a commitment, THE IPCR_System SHALL validate that all three functions (Strategic, Core, Support) contain at least one target
6. WHEN an Employee finalizes a commitment, THE IPCR_System SHALL update the Workflow_Status to "PendingSupervisor"
7. WHEN an IPCR_Record status is not "Draft", THE IPCR_System SHALL prevent the Employee from editing commitment data
8. WHEN an Employee saves commitment data, THE IPCR_System SHALL record the update timestamp in the Google_Sheets_Database

### Requirement 3: Commitment Approval Workflow

**User Story:** As a Supervisor, I want to review and approve employee commitments, so that I can ensure performance targets are appropriate and aligned with organizational goals.

#### Acceptance Criteria

1. WHEN a Supervisor accesses the review queue, THE IPCR_System SHALL display all IPCR_Records with status "PendingSupervisor" for the Supervisor's direct reports
2. WHEN a Supervisor approves a commitment, THE IPCR_System SHALL update the Workflow_Status to "Approved"
3. WHEN a Supervisor approves a commitment, THE IPCR_System SHALL assign Raters based on the Employee's organizational structure
4. WHEN a Supervisor rejects a commitment, THE IPCR_System SHALL update the Workflow_Status to "Rejected"
5. WHEN a Supervisor rejects a commitment, THE IPCR_System SHALL require a rejection reason
6. WHEN a commitment is rejected, THE IPCR_System SHALL allow the Employee to edit and resubmit the commitment
7. WHEN a Supervisor approves or rejects a commitment, THE IPCR_System SHALL log the action to the Audit_Log

### Requirement 4: Rater Assignment

**User Story:** As the system, I want to automatically assign appropriate raters to each IPCR record, so that employees receive evaluations from the correct organizational levels.

#### Acceptance Criteria

1. WHEN an IPCR_Record is approved, THE IPCR_System SHALL assign the Employee's direct Supervisor as a Rater
2. WHEN an IPCR_Record is approved, THE IPCR_System SHALL determine if a Committee_Chair should be assigned based on organizational structure
3. WHEN an IPCR_Record is approved, THE IPCR_System SHALL assign the appropriate Director as a Rater
4. WHEN Raters are assigned, THE IPCR_System SHALL store the rater assignments in the IPCR_Record
5. THE IPCR_System SHALL allow only assigned Raters to submit ratings for an IPCR_Record

### Requirement 5: Rating Submission

**User Story:** As a Rater, I want to submit performance ratings for assigned employees, so that I can evaluate their performance against committed targets.

#### Acceptance Criteria

1. WHEN the Review_Phase begins, THE IPCR_System SHALL update eligible IPCR_Records to status "InReview"
2. WHEN an Employee submits a self-rating, THE IPCR_System SHALL save the rating data to the IPCR_Record
3. WHEN a Supervisor submits a rating, THE IPCR_System SHALL save the rating data to the IPCR_Record
4. WHEN a Committee_Chair submits a rating, THE IPCR_System SHALL save the rating data to the IPCR_Record
5. WHEN a Director submits a rating, THE IPCR_System SHALL save the rating data to the IPCR_Record
6. WHEN a Rater submits a rating, THE IPCR_System SHALL validate that all rating values are between 1 and 5
7. WHEN a Rater submits a rating, THE IPCR_System SHALL require ratings for all performance targets in all three functions
8. WHEN a Rater submits a rating, THE IPCR_System SHALL log the submission to the Audit_Log
9. THE IPCR_System SHALL allow Raters to edit their submitted ratings until the review deadline

### Requirement 6: Score Calculation

**User Story:** As the system, I want to automatically calculate final performance scores, so that employees receive consistent and accurate evaluations based on the weighted function model.

#### Acceptance Criteria

1. WHEN all assigned Raters have submitted ratings, THE IPCR_System SHALL calculate the Final_Score
2. WHEN calculating the Final_Score, THE IPCR_System SHALL compute the Strategic_Function score as the average of all Rater ratings for Strategic targets
3. WHEN calculating the Final_Score, THE IPCR_System SHALL compute the Core_Function score as the average of all Rater ratings for Core targets
4. WHEN calculating the Final_Score, THE IPCR_System SHALL compute the Support_Function score as the average of all Rater ratings for Support targets
5. WHEN calculating the Final_Score, THE IPCR_System SHALL apply weights: Strategic_Function × 0.30 + Core_Function × 0.40 + Support_Function × 0.30
6. WHEN the Final_Score is calculated, THE IPCR_System SHALL store the score in the IPCR_Record
7. WHEN the Final_Score is calculated, THE IPCR_System SHALL update the Workflow_Status to "Completed"
8. THE IPCR_System SHALL round the Final_Score to two decimal places

### Requirement 7: Evaluation Period Management

**User Story:** As an Admin, I want to create and manage evaluation periods, so that the system operates on the correct academic calendar.

#### Acceptance Criteria

1. WHEN an Admin creates an Evaluation_Period, THE IPCR_System SHALL require period name, start date, end date, commitment deadline, and review deadline
2. WHEN an Admin creates an Evaluation_Period, THE IPCR_System SHALL validate that the commitment deadline is before the review deadline
3. WHEN an Admin creates an Evaluation_Period, THE IPCR_System SHALL validate that the start date is before the end date
4. WHEN an Admin creates an Evaluation_Period, THE IPCR_System SHALL set the period status to "Active"
5. WHEN an Admin closes an Evaluation_Period, THE IPCR_System SHALL update the period status to "Closed"
6. WHEN an Evaluation_Period is closed, THE IPCR_System SHALL prevent creation of new IPCR_Records for that period
7. THE IPCR_System SHALL allow only one Evaluation_Period with status "Active" at any time

### Requirement 8: User and Role Management

**User Story:** As an Admin, I want to manage user accounts and role assignments, so that employees have appropriate access to system features.

#### Acceptance Criteria

1. WHEN an Admin creates a user account, THE IPCR_System SHALL require userId (email), name, position, department, and supervisorId
2. WHEN an Admin assigns roles to a user, THE IPCR_System SHALL validate that the roles exist in the Roles sheet
3. WHEN an Admin updates a user's supervisor, THE IPCR_System SHALL update the supervisorId in the Google_Sheets_Database
4. WHEN an Admin deactivates a user account, THE IPCR_System SHALL set the isActive flag to false
5. WHEN a user account is deactivated, THE IPCR_System SHALL prevent the user from logging in
6. WHEN an Admin updates user data, THE IPCR_System SHALL log the change to the Audit_Log

### Requirement 9: Audit Logging

**User Story:** As an Admin, I want to review audit logs of system operations, so that I can ensure accountability and troubleshoot issues.

#### Acceptance Criteria

1. WHEN a user creates an IPCR_Record, THE IPCR_System SHALL log the action to the Audit_Log
2. WHEN a user updates an IPCR_Record, THE IPCR_System SHALL log the action to the Audit_Log
3. WHEN a Supervisor approves or rejects a commitment, THE IPCR_System SHALL log the action to the Audit_Log
4. WHEN a Rater submits a rating, THE IPCR_System SHALL log the action to the Audit_Log
5. WHEN an Admin modifies user data or roles, THE IPCR_System SHALL log the action to the Audit_Log
6. WHEN an Admin creates or closes an Evaluation_Period, THE IPCR_System SHALL log the action to the Audit_Log
7. WHEN logging an action, THE IPCR_System SHALL record timestamp, userId, action type, affected recordId, and operation details
8. WHEN an Admin queries the Audit_Log, THE IPCR_System SHALL support filtering by date range, user, and action type

### Requirement 10: Data Validation and Integrity

**User Story:** As the system, I want to validate all user inputs, so that data integrity is maintained and errors are prevented.

#### Acceptance Criteria

1. WHEN a user submits form data, THE IPCR_System SHALL validate all required fields are present
2. WHEN a user submits a rating value, THE IPCR_System SHALL validate the value is an integer between 1 and 5
3. WHEN a user submits date data, THE IPCR_System SHALL validate the date format is correct
4. IF validation fails, THEN THE IPCR_System SHALL display a descriptive error message to the user
5. IF validation fails, THEN THE IPCR_System SHALL prevent the data from being saved to the Google_Sheets_Database
6. WHEN saving data to the Google_Sheets_Database, THE IPCR_System SHALL sanitize all user inputs to prevent injection attacks
7. WHEN a user attempts an invalid workflow transition, THE IPCR_System SHALL reject the operation and display an error message

### Requirement 11: Report Generation

**User Story:** As an Employee, I want to view and download my completed IPCR as a PDF, so that I have a permanent record of my performance evaluation.

#### Acceptance Criteria

1. WHEN an IPCR_Record has status "Completed", THE IPCR_System SHALL allow the Employee to generate a PDF report
2. WHEN generating a PDF report, THE IPCR_System SHALL include employee information, commitment data, all ratings, and the Final_Score
3. WHEN generating a PDF report, THE IPCR_System SHALL format the document according to official IPCR template standards
4. WHEN a PDF report is generated, THE IPCR_System SHALL store the PDF URL in the IPCR_Record
5. WHEN an Employee requests a PDF report, THE IPCR_System SHALL retrieve the stored PDF URL if it exists
6. THE IPCR_System SHALL allow Supervisors and Admins to generate PDF reports for IPCR_Records they have access to

### Requirement 12: User Interface Responsiveness

**User Story:** As a user, I want the system interface to be responsive and user-friendly, so that I can efficiently complete my IPCR tasks.

#### Acceptance Criteria

1. WHEN a user accesses the IPCR_System, THE IPCR_System SHALL display a dashboard with pending actions and recent IPCR_Records
2. WHEN a user navigates between pages, THE IPCR_System SHALL update the interface without full page reload
3. WHEN a user edits commitment data, THE IPCR_System SHALL auto-save changes every 30 seconds
4. WHEN a user submits a form, THE IPCR_System SHALL display a loading indicator during processing
5. WHEN a user's session expires, THE IPCR_System SHALL redirect to the login page
6. THE IPCR_System SHALL display the interface correctly on desktop browsers (Chrome, Firefox, Edge, Safari)
7. THE IPCR_System SHALL provide clear error messages when operations fail

### Requirement 13: Performance and Scalability

**User Story:** As a user, I want the system to respond quickly to my actions, so that I can complete my work efficiently.

#### Acceptance Criteria

1. WHEN a user loads the dashboard, THE IPCR_System SHALL display the page within 3 seconds
2. WHEN a user submits a form, THE IPCR_System SHALL process the request within 5 seconds
3. WHEN calculating a Final_Score, THE IPCR_System SHALL complete the calculation within 2 seconds
4. WHEN generating a PDF report, THE IPCR_System SHALL complete generation within 10 seconds
5. THE IPCR_System SHALL support at least 10 concurrent users without performance degradation
6. WHEN accessing the Google_Sheets_Database, THE IPCR_System SHALL use batch operations to minimize API calls

### Requirement 14: Data Backup and Recovery

**User Story:** As an Admin, I want the system data to be backed up regularly, so that we can recover from data loss incidents.

#### Acceptance Criteria

1. THE IPCR_System SHALL leverage Google Sheets automatic version history for data recovery
2. WHEN an Admin requests a manual backup, THE IPCR_System SHALL export all sheets to CSV format
3. WHEN an Admin requests a manual backup, THE IPCR_System SHALL store the backup files in a designated Google Drive folder
4. THE IPCR_System SHALL retain Google Sheets version history for at least 30 days
5. WHEN data corruption is detected, THE IPCR_System SHALL allow restoration from a previous version

### Requirement 15: System Configuration

**User Story:** As an Admin, I want to configure system settings, so that the system operates according to organizational policies.

#### Acceptance Criteria

1. THE IPCR_System SHALL store function weights (Strategic 30%, Core 40%, Support 30%) in the Functions sheet
2. WHEN an Admin updates function weights, THE IPCR_System SHALL validate that the sum equals 100%
3. WHEN an Admin updates function weights, THE IPCR_System SHALL apply the new weights to future score calculations
4. THE IPCR_System SHALL not recalculate Final_Scores for completed IPCR_Records when weights change
5. THE IPCR_System SHALL allow Admins to define custom rating scales in the system configuration
6. WHEN an Admin updates the rating scale, THE IPCR_System SHALL validate that minimum and maximum values are defined
