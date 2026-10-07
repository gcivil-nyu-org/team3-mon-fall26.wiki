# Epic Architectures (Technical Specifications)

*The following sections are preliminary, forward-looking architectural drafts for future sprints. They serve as our Design Backlog for early team review, avoiding BDUF on our main architecture page.*

## Epic 1: Register and Manage an Account
*Architecture description pending Sprint grooming.*

---

## Epic 2: Discover Parks and Facilities

### Purpose and scope
This epic provides the core spatial directory for the platform, seeded by NYC Parks Open Data. It allows recreational participants to browse an interactive map and list view to find parks and filter by specific athletic amenities (e.g., basketball courts, soccer fields). It establishes the foundational park dataset that all other features (events, reviews) will build upon.

### System components
The directory interface will include a Map/List toggle view, filter dropdowns for location and amenities, and a dedicated Park Detail template. The map will utilize a frontend mapping library (e.g., Leaflet.js or Mapbox) to render geospatial pins.
Backend Django views will handle search queries and filtering. The database will include `Park` and `Facility` models, populated via an ingestion script from the NYC Open Data APIs/CSVs. The Django ORM will join these models using the official `GISPROPNUM` identifier to map athletic facilities to their parent parks.

### View interactive map and list
A recreational participant navigates to the park directory. The server queries the Django ORM for park locations and passes the geospatial data (lat/long derived from Open Data multipolygons) to the frontend. The user can seamlessly toggle between the interactive map view and a paginated list view. Map panning and zooming will dynamically update the visible pins.

### Filter parks by location and amenities
The user selects filter criteria such as Borough (e.g., "Brooklyn") or specific amenities (e.g., "Basketball = True"). The Django backend receives these query parameters, filters the joined `Park` and `Facility` tables, and returns the matching subset. If no parks match the criteria, the server returns a clean empty state UI explaining that no data is available.

### View park details
The user clicks on a specific park pin or list item. The Django server routes them to the park's detail page, querying the database for all associated facilities. The UI displays the park's name, verified amenities, surface types (e.g., Asphalt, Turf), and accessibility status sourced directly from the ingested city data.

### Dependencies
Epic 2 relies strictly on external data from NYC Parks Open Data (specifically the "Parks Properties" and "Athletic Facilities" datasets). It acts as a dependency for Epic 3 (Events), Epic 6 (Reviews), and Epic 7 (Admin Moderation), as those epics require valid park records to function.

### Validation
Implementation will be checked against stories #16–#21: the map successfully renders coordinates; toggle and filters accurately subset the data; invalid or empty queries return a user-friendly empty state; and park detail pages display correct, joined facility data. Automated tests will verify the Django ORM filtering logic and the data ingestion script.

### For team review
- **Map Provider:** Decide between Leaflet.js + OpenStreetMap (free/open-source) vs. Mapbox/Google Maps API (requires API keys and potential AWS Secrets management).
- **Data Ingestion Strategy:** Decide whether we will run a one-time Python seed script to load the CSVs into our Postgres database, or if we will write a scheduled cron job/Celery task to periodically fetch updates from the NYC Open Data API.
- **Geospatial Database:** Confirm if standard latitude/longitude columns in PostgreSQL are sufficient, or if we need to implement PostGIS for complex spatial queries (like "Find parks within 2 miles").

### References
- [Epic 2 requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/2)
- Stories: [Interactive Park Map #16](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/16), [Map/List View Toggle #17](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/17), [Filter by Location #18](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/18), [Filter by Amenities #19](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/19), [Empty State Feedback #20](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/20), [Park Detail Page #21](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/21)

---

## Epic 4: Join and Manage Event Participation
*Architecture description pending Sprint grooming.*

## Epic 5: Coordinate Through Event Discussions
*Architecture description pending Sprint grooming.*

---

## Epic 6: Rate and Review Parks

### Purpose and scope
This epic lets recreational participants evaluate parks through community reviews and 1–5 star ratings. Reviews can describe conditions such as court surfaces, lighting, water fountains, and bathroom availability. Authenticated participants can submit feedback and edit or delete their own reviews. Administrators can remove inappropriate reviews.

### System components
The park detail page will display its review list and rating summary, a review form for authenticated users, and edit and delete controls for review owners. Administrative removal will use the moderation tools described in Epic 7.
Backend components will load park-specific reviews, validate submissions, check ownership and administrative permissions, and calculate the rating summary. A shared Review record will contain the park, author, review text, rating, timestamps, and removal status if the team adopts the proposed retention policy.

### View park reviews and ratings
Opening a park detail page will load valid, visible reviews linked to that park's identifier. The page will show each review's text and rating, including any amenity feedback. Reviews belonging to other parks will be excluded. The rating summary will use the same eligible review set.

### Submit a park review
An authenticated participant will submit review text and a rating from 1 to 5 for the selected park. The server will verify the account, confirm that the park exists, and validate the required text and rating range before saving the review.

### Edit and delete an owned review
A review owner will be able to edit its text or rating, or delete the review. The server will verify ownership using the authenticated account and stored author before changing the record.

### Update the park rating summary
The server will calculate the displayed summary from the park's current valid, visible reviews. Removed reviews will not contribute to the summary. When the last valid review is removed, the page will return to the unrated state.

### Moderate park reviews
An authenticated administrator will be able to remove an inappropriate review through Epic 7's moderation interface. The server will check the administrator's role before applying the removal.

### Dependencies
Epic 6 depends on Epic 1 for authenticated accounts and permissions, Epic 2 for park records and the park detail page, and Epic 7 for administrative moderation, reports, and audit history. These workflows will share account, park, and review records.

### Validation
Implementation will be checked against stories #39–#43: reviews stay scoped to the selected park; valid submissions appear; invalid or unauthenticated submissions create no record; owners can edit and delete their reviews; unauthorized changes leave records unchanged; and administrator removal updates both the list and summary. Tests will cover summary refresh after each change and the empty state when no valid reviews remain. Relevant tests will pass before code review is completed.

### For team review
- **Review limit:** Decide whether a participant can have one review per park or multiple reviews.
- **Rating summary:** The proposed display is the arithmetic mean of eligible ratings plus the review count. Agree on rounding and display precision.
- **Review removal:** Align owner deletion and administrator removal with Epic 7's proposed hidden or removed status.

### References
- [Epic 6 requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6)
- Stories: [View reviews #39](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/39), [Submit review #40](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/40), [Edit and delete #41](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/41), [Rating summary #42](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/42), [Moderate reviews #43](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/43)

---

## Epic 7: Administer Parks and Moderate the Community

### Purpose and scope
This epic gives NYC Active administrators the tools to maintain accurate park information, review reports, moderate inappropriate content, and manage abusive accounts. Participants and event organizers can report concerns, while administrators decide how to address them.

### System components
The interface will include a report form for users and an administration area for authorized administrators. Backend components will validate requests, check permissions, and coordinate changes. Data models will read and update the application database.

### Maintain parks and facilities
An administrator will open the park management interface, select an existing park or facility, and submit corrections. Administrators will also be able to add facilities or amenities missing from the imported NYC Parks data.

### Submit and review reports
An authenticated participant or organizer will be able to report an event, discussion comment, park review, or user account. A Report record will contain the reporter, the target type and identifier, the reason, submission time, status, and resolution details.

### Moderate events, comments, and reviews
An administrator reviewing a report will be able to correct a reported event description or remove inappropriate events, comments, and reviews from public view. Removed content will be excluded from public listings, direct detail views, and review-rating calculations.

### Manage user accounts
Administrators will be able to inspect accounts and change authorized roles or active status. Suspending an account will prevent login and authenticated actions.

### Announcements, metrics and audit history
Administrators will be able to create administrative announcements. An administrative summary will display platform metrics. An AuditEntry record will capture the administrator, action, affected record, timestamp, and reason for each successful administrative change.

### Dependencies
Epic 7 depends on Epic 1 for authentication and account records, Epic 2 for park and facility data, Epic 3 for events, Epic 4 for participation restrictions, Epic 5 for discussion comments, and Epic 6 for reviews and ratings. It will reuse their records rather than create separate copies.

### Validation
Implementation will be checked against Epic 7's acceptance criteria: participants and organizers cannot perform administrative actions; invalid park updates do not overwrite valid data; reports reach the moderation queue; moderation decisions update public content and report status; suspended accounts cannot perform authenticated actions; and successful administrative changes appear in audit history.

### For team review
- **Content removal:** The proposed approach is to mark content as hidden or removed rather than immediately erase it. 
- **Account removal:** Confirm how permanent removal should affect events, comments, reviews, and RSVP records.
- **Announcement placement:** Decide where administrative announcements should appear.
- **Platform metrics:** Confirm the final metrics and their definitions.
- **Shared components:** Align the Report, Announcement, and AuditEntry record names with the team's shared design.

### References
- [Epic 7 requirements](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/7)
- Stories: [Admin-Only Access #44](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/44), [Maintain Park Info #45](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/45), [Report Content/Users #46](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/46), [Review Reports #47](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/47), [Moderate Events #48](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/48), [Manage Roles #49](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/49), [Announcements #50](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/50), [Platform Metrics #51](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/51), [Audit Trail #52](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/52)