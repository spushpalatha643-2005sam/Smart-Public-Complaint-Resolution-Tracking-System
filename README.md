# Smart-Public-Complaint-Resolution-Tracking-System

# Smart Public Complaint Resolution, Department Allocation, Service-Level Monitoring and Citizen Feedback Management System

## 1. Project Title

Smart Public Complaint Resolution, Department Allocation, Service-Level Monitoring and Citizen Feedback Management System Using Salesforce Platform.

## 2. Problem Statement

Public service organisations are responsible for maintaining essential civic services such as roads, drainage systems, water supply, sanitation and street lighting. In this proposed project, the organisation operates across multiple districts and municipalities in India and receives complaints from citizens regarding different public service issues.

Currently, complaints are assumed to be managed through phone calls, paper registers, spreadsheets and emails. This approach creates several operational problems. Complaint records may be lost or duplicated, making it difficult to maintain accurate information. Complaints may be assigned to the wrong department, resulting in unnecessary delays. Department officers and managers cannot easily identify pending or overdue complaints because there is no centralised tracking mechanism. Resolution deadlines are not consistently monitored, and escalations often depend on manual follow-ups. Citizens also have limited visibility into the progress of their complaints and cannot consistently provide feedback after resolution. Management lacks reliable reports to evaluate department performance, complaint trends and service efficiency.

## 3. Proposed Business Solution

The Public Service Organisation needs a Salesforce Platform solution that gives it:

1. **Centralised Complaint Management:** A common system to register, store, validate and manage citizen complaints without losing or duplicating records.

2. **Department and Officer Allocation:** Automatic department allocation based on complaint category, with officer assignment and workload visibility.

3. **Complaint Tracking and Resolution:** A structured process for officers to investigate complaints, update progress, record resolution details and maintain complaint history.

4. **SLA Monitoring and Escalation:** Automated deadline calculation, overdue monitoring, notifications and escalation to managers when complaints are not resolved within the defined time.

5. **Citizen Feedback Management:** A way to record citizen satisfaction ratings and comments after complaints are resolved.

6. **Management Reporting and Executive Dashboard:** Reports and dashboards showing complaint volumes, department performance, overdue cases, resolution times and citizen satisfaction.

## 4. Personas

| Persona | What they do in the system | Who plays it in a Developer Edition org |
|---|---|---|
| Citizen | Submits complaints, provides details and checks complaint progress. | Contact records and simulated citizen submissions |
| Department Officer | Views assigned complaints, investigates issues and updates resolution status. | Test User B |
| Department Manager | Reviews department complaints and approves actions within their approval limit. | Test User A |
| Regional Senior Manager | Monitors multiple departments across a region and handles higher-level escalations. | Test User A using a different role and permission set |
| Read-Only Reviewer | Reviews complaint records, reports and audit information without modifying records. | System Administrator using a restricted test persona or a configured read-only test user |
| Executive Approver | Reviews and approves requests that exceed the department manager's approval limit. | Test User A using an executive role and permission set |

**Developer Edition user strategy:**

- System Administrator: Builds and configures the application.
- Test User A: Salesforce licence; represents different management and approval personas by switching roles and permission sets.
- Test User B: Salesforce Platform licence; represents a specialist officer.
- Test User C: Salesforce Platform licence; represents another specialist or reviewer.

Citizens will initially be represented by Contact records and simulated submissions. A public citizen portal will be considered only if the available org features and licences support it.

## 5. Before Sprint 1 — Setup

Before implementation, complete the following configuration:

1. Check available Salesforce licences through Setup → Company Information → User Licences.
2. Create Test Users A, B and C using the available licences.
3. Enable State and Country/Territory Picklists.
4. Configure the required organisation settings and time zone.
5. Create the required roles, profiles and permission sets.
6. Verify access to the Salesforce features required for the project, including Flows, Approval Processes, Apex, Lightning Web Components and reports.
7. Set up Salesforce CLI and a Git repository for source control and deployment.

## 6. Data Model

### Custom Objects

The solution contains seven custom objects:

1. Complaint__c — Stores citizen complaints and their current status.
2. Department__c — Stores department details and responsibilities.
3. Service_Area__c — Stores district, municipality and service-area information.
4. Complaint_Assignment__c — Junction object connecting complaints and departments, maintaining assignment history.
5. SLA_Policy__c — Stores resolution time limits and escalation rules.
6. Complaint_Update__c — Stores investigation notes and progress updates.
7. Citizen_Feedback__c — Stores citizen ratings and feedback after resolution.

### Standard Objects

1. Account — Represents the public service organisation or participating administrative organisation.
2. Contact — Represents citizens who submit complaints.

### Relationships

- Complaint__c → Contact: Lookup relationship.
- Complaint__c → Service_Area__c: Lookup relationship.
- Complaint__c → User: Lookup relationship for the assigned officer.
- Complaint__c → SLA_Policy__c: Lookup relationship.
- Department__c → Account: Lookup relationship.
- Complaint_Assignment__c → Complaint__c: Master-detail relationship.
- Complaint_Assignment__c → Department__c: Master-detail relationship.
- Complaint_Update__c → Complaint__c: Master-detail relationship.
- Citizen_Feedback__c → Complaint__c: Master-detail relationship.

Complaint_Assignment__c is the junction object because it connects Complaint__c and Department__c. It also allows the system to maintain multiple assignment records and assignment history.

**Data Model Summary:**

- Custom objects: 7
- Standard objects: 2
- Master-detail relationships: 4
- Lookup relationships: 5
- Junction objects: 1

The ERD will be created during the data-modelling sprint, showing master-detail relationships using solid lines and lookup relationships using dashed lines.
