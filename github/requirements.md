# ReliefConnect Software Requirements Specification

## Document information

| Item | Value |
|---|---|
| Project | ReliefConnect |
| Document | Software Requirements Specification (SRS) |
| Version | 1.0 |
| Status | Project requirements baseline |

## 1. Introduction

### 1.1 Purpose

This document defines the requirements for ReliefConnect, a volunteer skill and location matching platform for coordinating disaster-relief tasks. It is intended for the project team, reviewers, and stakeholders planning or evaluating the application.

### 1.2 Scope

ReliefConnect consists of a Flutter mobile application for volunteers and organizers, and a React/TypeScript web dashboard for administrators. Firebase services provide authentication, data storage, backend operations, and notifications. The MVP supports volunteer profiles and verification, task creation and management, recommendations, assignment responses, and basic activity tracking.

ReliefConnect is a portfolio project and coordination aid. It is not a replacement for official emergency services, emergency dispatch, or established disaster-response procedures. It must not be represented as production-ready for real disaster response.

### 1.3 Intended audience

This specification is for developers, testers, project evaluators, and stakeholders who need a shared understanding of the planned MVP and future scope.

## 2. Project overview

Disaster-relief organizers may need to find people with suitable skills, availability, and proximity to a task under time pressure. Volunteers need a clear way to present relevant skills and receive suitable opportunities. ReliefConnect provides a shared platform for publishing tasks and finding potential volunteer matches.

The mobile app is the primary interface for volunteers and organizers. The web dashboard is the administrative interface for account oversight, volunteer verification, and task monitoring. Firebase Authentication identifies users; Cloud Firestore stores application data; Cloud Functions perform trusted backend operations; Firebase Cloud Messaging (FCM) can notify users about relevant task or assignment updates.

## 3. Problem statement

When relief work is coordinated through disconnected channels, organizers may have difficulty identifying available, suitably skilled volunteers, while volunteers may have difficulty finding relevant tasks. Manual coordination can make task status and assignment communication harder to track. A single platform can make this information easier to organize, while still requiring human judgment and established emergency procedures.

## 4. Proposed solution

ReliefConnect will let volunteers maintain a skills and availability profile, and let organizers publish tasks with required skills, urgency, location, and duration. The platform will identify eligible candidates and present task recommendations or matching volunteers. Volunteers can respond to task invitations, and organizers can manage assignments and task status. Administrators can manage platform accounts and verify volunteers.

Matching is advisory: organizers make assignment decisions, and the platform does not automatically dispatch volunteers or guarantee that a match is safe, available, or operationally appropriate.

## 5. Project objectives

- Provide a clear way for volunteers to maintain relevant skills and availability.
- Help organizers discover candidate volunteers using skills, availability, verification status, location, and task urgency.
- Support a traceable task lifecycle, including volunteer responses and assignment status.
- Give administrators controls for account oversight and volunteer verification.
- Protect volunteer personal information and location by limiting collection, visibility, and retention to what the project requires.
- Deliver a demonstrable MVP without implying suitability for live emergency operations.

## 6. User roles and permissions

Every authenticated account has one platform role: **Volunteer**, **Organizer**, or **Admin**. The assigned role and volunteer verification status are controlled by trusted administrative or backend processes. A user must not be able to change their own role or verification status through the mobile app, dashboard, or direct client requests. Role changes, where permitted, are restricted to an authorized administrator and must be recorded.

| Capability | Volunteer | Organizer | Admin |
|---|---|---|---|
| View and edit own profile, skills, availability, and notification preferences | Yes | Yes, for own volunteer profile if one exists | Yes, for own profile |
| View task listings and recommendations | Yes | Yes | Yes |
| Create, edit, close, and manage own tasks | No | Yes | Oversight; management only where authorized |
| Respond to an invitation or assignment offer | Yes | No, except as a volunteer if separately supported | No, except as a volunteer if separately supported |
| View candidate matches for own tasks | No | Yes | Yes, for oversight |
| Manage assignment and task status | No | Yes, for own tasks | Oversight; intervention only where authorized |
| Submit identity or eligibility information for verification | Yes | N/A | Review submitted information |
| Set a user's role or verification status | No | No | Yes, through authorized administrative controls |
| Manage accounts and monitor platform activity | No | No | Yes, subject to privacy and access controls |

The MVP should use one role per account. A volunteer who also organizes tasks should use a separately authorized Organizer account unless multi-role accounts are deliberately added in a later scope.

## 7. Functional requirements

### 7.1 Authentication and account access

- **FR-01:** The system shall allow a user to register and sign in using Firebase Authentication.
- **FR-02:** The system shall restrict authenticated features to signed-in users and provide a sign-out function.
- **FR-03:** The system shall associate each account with a role assigned by a trusted process. A user shall not be able to set or change their own role.
- **FR-04:** The system shall provide an account recovery flow supported by Firebase Authentication.
- **FR-05:** The system shall deny access to role-restricted operations when the signed-in user's role does not authorize the operation.

### 7.2 Volunteer profile and verification

- **FR-06:** A volunteer shall be able to create and update their own profile with the minimum contact and profile information defined for the MVP.
- **FR-07:** A volunteer shall be able to add, remove, and update skills from the platform's supported skill list.
- **FR-08:** A volunteer shall be able to set and update their availability.
- **FR-09:** A volunteer shall be able to submit required verification information through an access-controlled flow.
- **FR-10:** The system shall display a volunteer's verification state to that volunteer and authorized administrators. The volunteer shall not be able to set or change that state.
- **FR-11:** An authorized administrator shall be able to review a volunteer's verification submission and set the verification outcome. The system shall record who made the decision and when.

### 7.3 Relief tasks

- **FR-12:** An organizer shall be able to create a task with a title, description, required skills, urgency, location, expected duration, and task status.
- **FR-13:** An organizer shall be able to update or close a task they own, subject to its current status and any active assignments.
- **FR-14:** The system shall show volunteers active tasks and task details that they are authorized to see.
- **FR-15:** The system shall allow an organizer to view tasks they created and their current status.
- **FR-16:** The system shall allow an authorized administrator to view task records for platform oversight.

### 7.4 Matching and recommendations

- **FR-17:** The system shall identify potential volunteer matches using required skills, availability, verification status, and location, and shall consider task urgency when ordering or prioritizing results.
- **FR-18:** The system shall show task recommendations to volunteers and matching candidate lists to organizers, subject to each user's permissions.
- **FR-19:** The system shall not treat a recommendation as an assignment or guarantee of suitability. An organizer shall make the assignment decision.
- **FR-20:** The system shall avoid exposing a volunteer's precise location in match results unless the volunteer has explicitly shared it for a relevant task and the viewer is authorized.

### 7.5 Responses and assignment management

- **FR-21:** A volunteer shall be able to accept or decline an invitation or offer for a task.
- **FR-22:** The system shall record the volunteer's response and update the relevant assignment state.
- **FR-23:** An organizer shall be able to manage assignments for tasks they own, including confirming or ending an assignment and updating its status.
- **FR-24:** The system shall prevent conflicting assignment updates from silently overwriting one another and shall present the current state when an update cannot be applied.
- **FR-25:** The system shall allow a volunteer to view their current and completed task history.
- **FR-26:** The system shall allow an organizer to view assignment and completion status for tasks they own.

### 7.6 Notifications and administration

- **FR-27:** The system shall notify a user about relevant task recommendations, invitations, responses, and assignment status changes when notifications are enabled and available.
- **FR-28:** A user shall be able to manage notification preferences.
- **FR-29:** An administrator shall be able to view and manage user accounts within the administrator's authorized scope.
- **FR-30:** The system shall record important administrative actions and task/assignment state changes with actor and timestamp information.

## 8. Non-functional requirements

### 8.1 Usability and accessibility

- **NFR-01:** The mobile app and dashboard shall use consistent terminology for roles, task states, urgency, and verification.
- **NFR-02:** The primary flows—profile setup, task creation, responding to an offer, and reviewing a verification submission—shall provide clear validation and confirmation feedback.
- **NFR-03:** User-facing interfaces shall support readable text, clear labels, and accessible interaction patterns appropriate to Flutter and web platforms.
- **NFR-04:** The interface shall communicate that recommendations are advisory and that the platform is not an emergency service.

### 8.2 Security and privacy

- **NFR-05:** All access to private data and privileged operations shall be enforced by trusted backend logic and Firestore Security Rules, not only by hiding client interface elements.
- **NFR-06:** Authentication tokens and sensitive data shall be transmitted using platform-supported secure transport.
- **NFR-07:** Access to verification submissions, contact details, and location information shall be limited to the user and authorized personnel with a documented need.
- **NFR-08:** The system shall not store or expose a volunteer's continuous background location in the MVP.
- **NFR-09:** Administrative access and changes to role, verification status, and sensitive records shall be auditable.

### 8.3 Reliability and maintainability

- **NFR-10:** The system shall provide explicit error feedback when authentication, data loading, writes, or notifications fail; it shall not indicate success when an operation has failed.
- **NFR-11:** Task and assignment records shall preserve consistent state across concurrent updates using backend validation or Firestore transaction/batch mechanisms as appropriate.
- **NFR-12:** The implementation shall separate client presentation from trusted authorization and matching decisions so that those rules can be tested and maintained.
- **NFR-13:** The system shall handle unavailable network access by communicating that current data may be unavailable or stale and by avoiding false confirmation of unsaved changes.

### 8.4 Performance

- **NFR-14:** On a typical supported network connection, common list and detail screens should load within 3 seconds at the 95th percentile for the MVP's expected demonstration dataset.
- **NFR-15:** Matching results for a typical task should be returned within 5 seconds at the 95th percentile for the MVP's expected demonstration dataset.
- **NFR-16:** Queries shall use appropriate Firestore indexes and bounded result sets; clients shall not retrieve the full user or task collection to filter locally.

These are MVP verification targets, not service-level guarantees for real disaster response.

## 9. Detailed MVP features

The MVP includes only the features necessary to demonstrate the core coordination workflow.

1. **Account access and roles:** Firebase sign-up/sign-in, sign-out, recovery, role-aware screens, and backend-enforced permissions.
2. **Volunteer profile:** Basic profile, supported skills, availability, and a verification submission/state.
3. **Administrator verification:** Restricted review of submitted information and controlled verification decisions, with an audit record.
4. **Task management:** Organizer task creation and updates, including skills, urgency, task location, duration, and status.
5. **Recommendations and match lists:** Rule-based candidates and volunteer task recommendations based on the stated matching inputs; users can inspect relevant task information without receiving unauthorized personal details.
6. **Volunteer response and organizer assignment:** Accept/decline flow, organizer management of assignments, and visible assignment/task states.
7. **Task history:** Volunteers can see their task activity and completed tasks; organizers can see the progress of their own tasks.
8. **Notifications:** Basic FCM notifications for relevant invitations and status changes, with user preference controls and in-app state as the source of truth.
9. **Administration and audit:** Basic account/task oversight and records of important privileged or state-changing actions.
10. **Privacy-conscious location:** User-provided or foreground location for task matching, permission handling, and approximate location display as detailed in Section 14.

### 9.1 MVP acceptance criteria

| Feature | Acceptance criteria |
|---|---|
| Sign-in and role permissions | A registered user can sign in and access role-appropriate screens. Attempts by a user to change their own role or access another role's protected operation are rejected by backend rules, including when requests do not come through the normal UI. |
| Volunteer profile and verification | A volunteer can save skills and availability and submit verification information. The volunteer can see the verification outcome but cannot change it. An authorized administrator can record a decision and actor/timestamp; an unauthorized account cannot read the submission or change the outcome. |
| Task creation | An organizer can create a task with all required fields and see it in their task list. Missing required fields are clearly identified, and a volunteer cannot create or edit an organizer-owned task. |
| Matching | Given a task and profiles with differing skills, availability, verification states, and locations, the results include only candidates meeting the configured eligibility rules and order candidates according to the documented ranking. Match output does not reveal precise volunteer coordinates to an unauthorized viewer. |
| Volunteer response and assignment | An invited volunteer can accept or decline; the response and resulting assignment state are visible to the volunteer and task owner. Repeated or conflicting updates do not create duplicate active assignments or report a stale update as successful. |
| Task completion/history | An organizer can update the status of an owned assignment/task to completion according to the defined lifecycle. The completed item appears in the volunteer's history and the organizer's task view. |
| Notifications | When enabled, a relevant invitation or assignment-state change can produce a notification. When delivery fails or is unavailable, the underlying application state remains available in the app and is not reported as successfully delivered. |
| Privacy and access control | A volunteer can access their own profile and location settings but cannot retrieve another volunteer's private profile or verification data. Firestore rules/backend checks reject unauthorized reads and writes independently of the UI. |

## 10. Advanced features (future scope)

The following are explicitly outside the MVP and may be evaluated after the core workflow is validated:

- Automated or richer matching using configurable distance thresholds, weighted criteria, and improved ranking.
- Expanded maps and geographic search beyond the MVP's basic location display and matching.
- More advanced analytics for administrators and organizers.
- Broader notification controls and delivery channels beyond basic FCM notifications.
- Additional verification workflows or integrations beyond administrator review.
- Multi-role accounts, if a clear permission and user-experience model is defined.

These items are not MVP commitments. Any addition requires a separate requirements and privacy review.

## 11. Technology stack and justification

| Component | Technology | Justification |
|---|---|---|
| Volunteer/organizer mobile app | Flutter and Dart | Supports a single cross-platform mobile client and a consistent interface for volunteer and organizer workflows. |
| Authentication | Firebase Authentication | Provides managed sign-in and account recovery capabilities and integrates with Firebase authorization patterns. |
| Application database | Cloud Firestore | Provides a managed document database and client SDKs suited to task, profile, and assignment records with security rules. |
| Trusted backend | Firebase Cloud Functions | Hosts privileged operations such as role/verification changes, matching logic, and validated state transitions outside the client. |
| Push notifications | Firebase Cloud Messaging | Supports push notification delivery for relevant task and assignment events. |
| Admin dashboard | React and TypeScript | Supports a component-based web interface with static type checking for administrative workflows. |
| Location | Geolocator and a maps provider | Geolocator can obtain location with user permission; a maps provider can display task locations or geographic context. The specific provider and its data terms must be selected before implementation. |

The chosen services do not by themselves guarantee correct authorization, privacy, availability, or operational safety. Those properties depend on application design, configuration, testing, and appropriate operational procedures.

## 12. Database requirements (high-level)

Cloud Firestore shall store the minimum data needed to support accounts, tasks, matching, assignments, and administration. The following are logical data groupings, not a required physical schema:

- **Users:** Firebase Auth identifier, platform role, account state, basic profile fields, and creation/update timestamps.
- **Volunteer profiles:** User reference, skills, availability, verification state, and profile preferences.
- **Verification submissions:** Restricted identity/eligibility information, review state, reviewer reference, decision timestamp, and necessary audit metadata. Store only information required for the chosen verification process.
- **Tasks:** Organizer reference, title/description, required skills, urgency, location representation, duration, status, and timestamps.
- **Assignments/responses:** Task and volunteer references, invitation/response state, assignment state, and relevant timestamps.
- **Audit records:** Actor, action, affected record reference, timestamp, and only the minimum change details needed for oversight.
- **Notification preferences/tokens:** User reference, preference settings, and device messaging tokens, with lifecycle cleanup.

The data model shall define ownership and lifecycle rules for each record. Sensitive information should be separated or access-restricted where practical. Firestore indexes shall support bounded queries for task lists and matching. Retention and deletion rules must be defined before collecting real personal or verification data.

## 13. Security and privacy requirements

- Firebase Authentication shall provide identity; the backend and Firestore Security Rules shall enforce authorization for every protected read and write.
- Clients shall not write privileged fields such as role, verification state, reviewer identity, or audit actor. Trusted backend functions shall validate and perform privileged changes.
- A user shall not be able to change their own role or verification status, including by modifying client requests or calling database APIs directly.
- Admin accounts shall be provisioned through a controlled process. Administrative access shall follow least privilege and be limited to the tasks required for the role.
- Verification documents and personal contact data shall be accessible only to the volunteer and authorized administrators who need them. Organizer match views shall not expose verification documents or unnecessary contact details.
- Location permission shall be requested only when needed and explained to the user. The MVP shall not use continuous/background tracking. Volunteers shall be able to use manually entered or saved approximate location where feasible.
- Match results and task views shall use approximate location or distance rather than precise volunteer coordinates by default. Exact location sharing, if required for a specific assignment, shall be deliberate, limited to authorized participants, and revocable where practical.
- The project shall collect only necessary personal information, document its purpose, and avoid using verification or location data for unrelated purposes.
- Sensitive data shall not be written to application logs, analytics, or notification text unnecessarily. Push notifications should avoid including sensitive personal information.
- Account removal, data retention, and deletion behavior shall be documented and implemented consistently with the selected Firebase services and applicable project constraints.
- Test environments and demonstrations shall use synthetic or explicitly consented data, not real disaster-response records.

## 14. Location and matching requirements

### 14.1 Location handling

- Task location shall be supplied by the organizer using a supported location entry method.
- Volunteer location shall be optional and obtained only with permission or entered by the volunteer. The MVP shall not track volunteers continuously in the background.
- The system shall clearly distinguish task location from a volunteer's approximate matching location.
- The default organizer match view shall show only approximate distance or area, not precise volunteer coordinates. Precise location may be shared only when necessary for a specific task and with appropriate user awareness and authorization.
- If location permission is denied or location is unavailable, the user shall still be able to use non-location features; matching may omit distance-based eligibility or ranking and shall make this limitation clear.
- Location data shall be protected by the same access controls and retention minimization as other personal data.

### 14.2 Matching behavior

- A candidate must satisfy the MVP's configured eligibility conditions for required skills, availability, and verification status before being treated as an eligible match.
- Location shall be used to calculate geographic relevance where a usable location is available. The project must choose and document its distance measure and any radius/threshold before implementation; this SRS does not prescribe an unsupported numeric radius.
- Task urgency shall influence presentation or ordering but shall not silently override eligibility requirements or assign a volunteer.
- Match results shall be explainable at a basic level, such as indicating which required skills or availability conditions were satisfied, without exposing another volunteer's private data.
- Organizers retain responsibility for evaluating candidates and confirming assignments. A match score is not a safety assessment, credential guarantee, or emergency-response recommendation.
- The MVP shall document the actual eligibility and ranking rules and test boundary cases, including missing location, unavailable volunteers, unverified status, and incomplete skill matches.

## 15. Performance and reliability requirements

- The MVP shall be tested against the measurable response-time targets in NFR-14 and NFR-15 using a documented, representative demonstration dataset and network conditions.
- Firestore reads shall be limited to the records and fields required for the current view. Pagination or bounded queries shall be used for growing task and user lists.
- Important writes shall validate current state and ownership before applying changes. Assignment operations shall be safe against duplicate or stale requests.
- The app shall distinguish cached or stale data from confirmed current server data where that distinction affects task or assignment decisions.
- Failure to send an FCM notification shall not undo or misrepresent a successfully saved task or assignment state. Notifications supplement, rather than replace, application records.
- Backend and Firestore errors shall be surfaced to the user in understandable language while avoiding disclosure of internal details or sensitive data.

## 16. Testing requirements

- **Unit testing:** Test validation, role checks, verification transitions, task/assignment state transitions, and matching eligibility/ranking rules.
- **Integration testing:** Test Firebase Authentication, Cloud Functions, Firestore Security Rules, database writes, and notification-triggering flows in a controlled test environment.
- **Authorization testing:** Verify permitted and forbidden reads/writes for each role, including direct API/database attempts to change role or verification status.
- **Workflow testing:** Exercise volunteer registration/profile setup, verification review, organizer task creation, candidate discovery, volunteer response, assignment management, and completion/history.
- **Privacy testing:** Confirm that precise location, contact information, and verification submissions are not exposed to unauthorized roles or in notification payloads.
- **Failure testing:** Test offline/unavailable network behavior, failed writes, stale assignment updates, missing location permissions, and notification delivery failure.
- **Performance testing:** Measure NFR-14 and NFR-15 against the expected MVP demonstration dataset and record the conditions and results.
- **Cross-platform/UI testing:** Validate the mobile experience on supported target devices and the dashboard in supported browsers, including accessible labels and clear error states.
- **Release checks:** Before a portfolio demonstration, verify Firebase rules and test data configuration and ensure the interface clearly communicates that ReliefConnect is not an emergency service.

## 17. Project limitations and assumptions

- The project is a portfolio MVP, not a certified or operational emergency-response system.
- The MVP assumes users have network connectivity for current task and assignment updates; offline operation is not guaranteed.
- Verification is an administrative review workflow, not a claim of formal identity assurance, professional qualification, or background checking.
- Location accuracy depends on device permissions, device capability, user input, and the selected maps/location provider.
- Matching is a decision-support feature based on the data users provide. It cannot verify real-world availability, safety, skill proficiency, or suitability.
- The specific maps provider, supported mobile platforms, supported browsers, verification data requirements, and applicable retention periods remain implementation decisions.
- The MVP expects one role per account. Multi-role accounts and self-service role changes are not supported.
- FCM delivery depends on device and platform settings and is not guaranteed; application state remains authoritative.
- No requirement in this document authorizes collection of real emergency incident data or use in live disaster operations.

## 18. Future enhancements

Subject to separate approval, privacy review, and validation, future work may consider:

- More configurable matching and location ranking.
- Expanded maps and location visualization.
- More detailed operational reporting for administrators and organizers.
- Improved notification delivery and user controls.
- Additional verification process support.
- Multi-role account support with explicit permission boundaries.

Future enhancements must preserve the core safeguards in this SRS: users cannot change their own role or verification status, volunteer location and personal data remain access-controlled, and the platform is not presented as a substitute for official emergency response.