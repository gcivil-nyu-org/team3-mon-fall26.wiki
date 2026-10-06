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

### Purpose and scope

This epic lets recreational participants evaluate parks through community reviews and 1–5 star ratings. Reviews can describe conditions such as court surfaces, lighting, water fountains, and bathroom availability. Authenticated participants can submit feedback and edit or delete their own reviews. Administrators can remove inappropriate reviews.

This design covers park reviews and ratings. Live condition reporting, expiring check-ins, and busy meters are outside this epic's scope.

### System components

The park detail page will display its review list and rating summary, a review form for authenticated users, and edit and delete controls for review owners. Administrative removal will use the moderation tools described in Epic 7.

Backend components will load park-specific reviews, validate submissions, check ownership and administrative permissions, and calculate the rating summary. A shared Review record will contain the park, author, review text, rating, timestamps, and removal status if the team adopts the proposed retention policy. The server will derive the author from the authenticated account and enforce permissions on every write request.

### View park reviews and ratings

Opening a park detail page will load valid, visible reviews linked to that park's identifier. The page will show each review's text and rating, including any amenity feedback provided by its author. Reviews belonging to other parks will be excluded.

The rating summary will use the same eligible review set as the list. A park with no valid reviews will display an unrated or empty state. A missing park will return a clear error instead of displaying another park's reviews.

### Submit a park review

An authenticated participant will submit review text and a rating from 1 to 5 for the selected park. The server will verify the account, confirm that the park exists, and validate the required text and rating range before saving the review.

An unauthenticated request, missing text, or out-of-range rating will be rejected with a clear message, without saving a partial review. After a successful submission, the park page will refresh its review list and rating summary.

### Edit and delete an owned review

A review owner will be able to edit its text or rating, or delete the review. The server will verify ownership using the authenticated account and stored author before changing the record. Edits will follow the same validation rules as new submissions.

Invalid edits and attempts by another participant will be rejected without changing the existing review. Successful edits will appear on the park page; deleted reviews will leave the visible list. Both actions will refresh the rating summary.

### Update the park rating summary

The server will calculate the displayed summary from the park's current valid, visible reviews. Creating, editing, deleting, or administratively removing a review will refresh both the list and summary from the current records.

Removed reviews will not contribute to the summary. When the last valid review is removed, the page will return to the unrated state rather than retaining the previous rating or displaying a zero-star rating.

### Moderate park reviews

An authenticated administrator will be able to remove an inappropriate review through Epic 7's moderation interface. The server will check the administrator's role before applying the removal. Ordinary participants cannot use this action to remove another user's review.

Moderation will update the same Review record used by this epic. Removed reviews will be excluded from public views and rating calculations. Any associated report resolution and administrative audit entry will follow Epic 7's workflow.

### Dependencies

Epic 6 depends on Epic 1 for authenticated accounts and permissions, Epic 2 for park records and the park detail page, and Epic 7 for administrative moderation, reports, and audit history. These workflows will share account, park, and review records.

### Validation

Implementation will be checked against stories #39–#43: reviews stay scoped to the selected park; valid submissions appear; invalid or unauthenticated submissions create no record; owners can edit and delete their reviews; unauthorized changes leave records unchanged; and administrator removal updates both the list and summary. Tests will cover summary refresh after each change and the empty state when no valid reviews remain. Relevant tests will pass before code review is completed.

### For team review

The following choices need team alignment. Once agreed, incorporate the final decisions into the relevant sections and remove this section.

- **Review limit:** Decide whether a participant can have one review per park or multiple reviews. The proposed approach is one review per participant per park, with edits for updated feedback.
- **Rating summary:** The proposed display is the arithmetic mean of eligible ratings plus the review count. Agree on rounding and display precision.
- **Review removal:** Align owner deletion and administrator removal with Epic 7's proposed hidden or removed status. Confirm which records should be retained and how removed reviews are prevented from reappearing through edits.

### References

- [Epic 6 requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6)
- Stories: [View reviews #39](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/39), [Submit review #40](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/40), [Edit and delete #41](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/41), [Rating summary #42](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/42), [Moderate reviews #43](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/43)
- [NYC Active Project Definition Document](https://docs.google.com/document/d/1BfHBYla-dU-amxt7BIrivknS1vZK7fEeEvyuJq8Ab9w/edit)
- [Brightspace 4.5 Design Document assignment](https://brightspace.nyu.edu/d2l/le/lessons/625956/topics/13588785)
- [Professor's linked High Level Design example](https://github.com/gcivil-nyu-org/nycCivilServiceJobs/wiki/High-Level-Design)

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
