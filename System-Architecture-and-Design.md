# High Level Design

In accordance with Agile methodology, we avoid Big Design Up Front (BDUF). Our formal High-Level Design (HLD) and UML modeling for this sprint are strictly focused on our core, central feature: **Epic 3 (Create and Manage Recreational Events).** 

*(Note: Preliminary architectural drafts for future epics are preserved in the Appendix at the bottom of this page for early team review).*

---

## 1. System Deployment Architecture
This diagram outlines the physical tech stack and data flow for the NYC Active platform.

*(Insert your Deployment Diagram image here: showing User Phone -> Web Host (Vercel) -> Node.js Server -> PostgreSQL DB & NYC Parks Open Data API)*  
`![Deployment Diagram](link-to-your-image.png)`

---

## 2. Sprint 3 Focus: Epic 3 (Create and Manage Recreational Events)

### UML Sequence Diagram: Event Creation Flow
This sequence diagram illustrates the chronological data flow and authorization checks between the Client, Server, and Database when an Event Organizer creates a new meetup.

*(Insert your UML Sequence Diagram image here)*  
`![Epic 3 Sequence Diagram](link-to-your-image.png)`

### Purpose and scope
This epic enables authenticated organizers to generate public meetups tied to specific NYC park locations. It encompasses the entire lifecycle of an event including setting details, setting capacity limits, updating times, and canceling. 

### System components
The event creation interface will include a form with a park location dropdown (populated from Epic 2's dataset), date/time selectors, and an optional capacity limit. 
Backend components will validate the submitted payload, verify the user's authentication token, and execute database writes. A shared `Event` record will contain the organizer ID, park ID, activity type, schedule, and capacity limits.

### Submit and create event logic
An authenticated organizer submits the creation form. The server will first verify the user's session token. It will then validate that the `park_id` exists in the NYC Parks directory and that the scheduled time is in the future. 
If validation passes, the server writes the `Event` record to the database, automatically assigning the requesting user as the `owner_id`. If required fields are missing, the server rejects the request with a `400 Bad Request` and no partial data is saved.

### Edit and cancel event authorization
Only the `owner_id` or an authorized `admin` can mutate the event record. When an edit or cancel request hits the server, a middleware function checks the user's ID against the event's owner ID. Unauthorized attempts return a `403 Forbidden`.
Canceling an event triggers a soft-delete or status change (e.g., `status: cancelled`), freezing the database from accepting any new RSVPs from Epic 4.

### Validation & Dependencies
Epic 3 depends on Epic 1 for authenticated accounts and Epic 2 for verified park locations. Implementation will be validated against stories #22–#28, ensuring capacity limits cannot be reduced below active RSVPs and unauthorized edits are strictly blocked.

---

## 3. Appendix: Forward-Looking Architecture Drafts
*The following sections are preliminary, forward-looking architectural drafts for future sprints. They are stored here for early team review and are subject to change as the product backlog evolves.*

### Epic 1: Register and Manage an Account
*Architecture description pending Sprint grooming.*

### Epic 2: Discover Parks and Facilities
*Architecture description pending Sprint grooming.*

### Epic 4: Join and Manage Event Participation
*Architecture description pending Sprint grooming.*

### Epic 5: Coordinate Through Event Discussions
*Architecture description pending Sprint grooming.*

---

### Epic 6: Rate and Review Parks

#### Purpose and scope
This epic lets recreational participants evaluate parks through community reviews and 1–5 star ratings. Reviews can describe conditions such as court surfaces, lighting, water fountains, and bathroom availability. Authenticated participants can submit feedback and edit or delete their own reviews. Administrators can remove inappropriate reviews.

#### System components
The park detail page will display its review list and rating summary, a review form for authenticated users, and edit and delete controls for review owners. Administrative removal will use the moderation tools described in Epic 7.
Backend components will load park-specific reviews, validate submissions, check ownership and administrative permissions, and calculate the rating summary. A shared `Review` record will contain the park, author, review text, rating, timestamps, and removal status.

#### Submit a park review
An authenticated participant will submit review text and a rating from 1 to 5 for the selected park. The server will verify the account, confirm that the park exists, and validate the required text and rating range before saving the review. Unauthenticated requests or out-of-range ratings will be rejected.

#### Update the park rating summary
The server will calculate the displayed summary from the park's current valid, visible reviews. Removed reviews will not contribute to the summary. When the last valid review is removed, the page will return to the unrated state rather than retaining the previous rating.

#### For team review
- **Review limit:** Decide whether a participant can have one review per park or multiple reviews.
- **Rating summary:** The proposed display is the arithmetic mean of eligible ratings plus the review count.
- **Review removal:** Align owner deletion and administrator removal with Epic 7's proposed hidden or removed status.

---

### Epic 7: Administer Parks and Moderate the Community

#### Purpose and scope
This epic gives NYC Active administrators the tools to maintain accurate park information, review reports, moderate inappropriate content, and manage abusive accounts. Participants and event organizers can report concerns, while administrators decide how to address them.

#### System components
The interface will include a report form for users and an administration area for authorized administrators. A dedicated moderation view will bring reported content, report details, and resolution actions together. Authentication and permission checks will control access to both interfaces. Every administrative request will be checked on the server.

#### Submit and review reports
An authenticated participant or organizer will be able to report an event, discussion comment, park review, or user account. A `Report` record will contain the reporter, the target type and identifier, the reason, submission time, status, and resolution details. 

#### Moderate events, comments, and reviews
An administrator reviewing a report will be able to correct a reported event description or remove inappropriate events, comments, and reviews from public view. Removed content will be excluded from public listings, direct detail views, and review-rating calculations. A removed event will no longer accept new RSVPs. 

#### Manage user accounts
Administrators will be able to inspect accounts and change authorized roles or active status. Suspending an account will prevent login and authenticated actions, including requests from an existing session.

#### For team review
- **Content removal:** The proposed approach is to mark content as hidden or removed rather than immediately erase it (Soft Delete).
- **Account removal:** Confirm how permanent removal should affect events, comments, reviews, and RSVP records owned by the user.
- **Platform metrics:** Proposed starting metrics are counts of active accounts, upcoming visible events, and unresolved reports.