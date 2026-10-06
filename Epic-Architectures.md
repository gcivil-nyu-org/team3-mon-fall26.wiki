Architecture descriptions for NYC Active's seven epics.

Use the [Epic Architecture Template](Epic-Architecture-Template) when adding or updating an epic's description.

## Epic 1 Register and Manage an Account

Architecture description pending.

[View epic requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/1).

## Epic 2 Discover Parks and Facilities

Architecture description pending.

[View epic requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/2).

## Epic 3 Create and Manage Recreational Events

Architecture description pending.

[View epic requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/3).

## Epic 4 Join and Manage Event Participation

Architecture description pending.

[View epic requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/4).

## Epic 5 Coordinate Through Event Discussions

Architecture description pending.

[View epic requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/5).

## Epic 6 Rate and Review Parks

Architecture description pending.

[View epic requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6).

## Epic 7 Administer Parks and Moderate the Community

### Purpose and scope

This epic gives NYC Active administrators the tools to maintain accurate park information, review reports, moderate inappropriate content, and manage abusive accounts. Participants and event organizers can report concerns, while administrators decide how to address them.

This design reuses the accounts, parks, events, discussions, and reviews managed by the other epics.

### System components

The interface will include a report form for users and an administration area for authorized administrators. Backend components will validate requests, check permissions, and coordinate changes. Data models will read and update the application database.

A shared administration interface can support basic park and account management. A dedicated moderation view will bring reported content, report details, and resolution actions together. Authentication and permission checks will control access to both interfaces. Administrative permission will be distinct from the ability to organize an event, and every administrative request will be checked on the server.

### Maintain parks and facilities

An administrator will open the park management interface, select an existing park or facility, and submit corrections to its information or amenities. Administrators will also be able to add facilities or amenities missing from the imported NYC Parks data.

The server will validate the submitted fields and relationships before saving the change. Invalid entries will display an error without changing the existing record. Successful changes will update the shared directory records used by Epic 2, so the revised information appears in park details and relevant searches. Administrative changes will also create an audit entry.

### Submit and review reports

An authenticated participant or organizer will be able to report an event, discussion comment, park review, or user account. The report form will identify the reported item and collect a reason. The server will verify that the target exists and that the reporter is allowed to access it before creating the report.

A Report record will contain the reporter, the target type and identifier, the reason, submission time, status, and resolution details. The administration area will display open reports with the relevant content or account information. Administrators can inspect a report and either take action or dismiss it. A report will not automatically remove content or suspend an account.

### Moderate events comments and reviews

An administrator reviewing a report will be able to correct a reported event description or remove inappropriate events, comments, and reviews from public view. The server will check the administrator's permissions, validate the action, and update the affected record.

Removed content will be excluded from public listings, direct detail views, and review-rating calculations. A removed event will no longer accept new RSVPs. Report and audit records will retain enough information to explain the decision. The content change, report resolution, and audit entry should be saved together so a partially completed action does not leave inconsistent records.

### Manage user accounts

Administrators will be able to inspect accounts and change authorized roles or active status. This will reuse the account records from Epic 1 and the application's access controls.

Suspending an account will prevent login and authenticated actions, including requests from an existing session.

### Announcements metrics and audit history

Administrators will be able to create administrative announcements. An Announcement record will store its author, content, publication status, and timestamps.

An administrative summary will display platform metrics calculated from the relevant account, event, and report records.

An AuditEntry record will capture the administrator, action, affected record, timestamp, and reason for each successful administrative change. Audit history will be restricted to authorized administrators and will not be editable through routine management screens.

### Dependencies

Epic 7 depends on Epic 1 for authentication and account records, Epic 2 for park and facility data, Epic 3 for events, Epic 4 for participation restrictions, Epic 5 for discussion comments, and Epic 6 for reviews and ratings. It will reuse their records rather than create separate copies.

### Validation

Implementation will be checked against Epic 7's acceptance criteria: participants and organizers cannot perform administrative actions; invalid park updates do not overwrite valid data; reports reach the moderation queue; moderation decisions update public content and report status; suspended accounts cannot perform authenticated actions; and successful administrative changes appear in audit history. Relevant permission, validation, and workflow tests will pass before code review is completed.

### For team review

The following choices need team alignment. Once agreed, incorporate the final decisions into the relevant sections and remove this section.

- **Content removal:** The proposed approach is to mark content as hidden or removed rather than immediately erase it. Confirm whether this is the right policy for events, comments, and reviews.
- **Account removal:** The proposed approach is to deactivate abusive accounts and retain necessary references. Confirm how permanent removal should affect events, comments, reviews, and RSVP records owned by the user.
- **Announcement placement:** Decide where administrative announcements should appear in the user interface.
- **Platform metrics:** Proposed starting metrics are counts of active accounts, upcoming visible events, and unresolved reports. Confirm the final metrics and their definitions.
- **Shared components:** Confirm the shared administration interface for basic management and the dedicated moderation view. Align the Report, Announcement, and AuditEntry record names and relationships with the team's shared design.

### References

- [Epic 7 requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/7)
- [NYC Active Project Definition Document](https://docs.google.com/document/d/1BfHBYla-dU-amxt7BIrivknS1vZK7fEeEvyuJq8Ab9w/edit)
- [Brightspace 4.5 Design Document assignment](https://brightspace.nyu.edu/d2l/le/lessons/625956/topics/13588785)
- [Professor's linked High Level Design example](https://github.com/gcivil-nyu-org/nycCivilServiceJobs/wiki/High-Level-Design)
