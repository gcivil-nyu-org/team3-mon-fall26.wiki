# Context Analysis & Product Backlog

This document outlines the product scope, target personas, and Agile requirements for the NYC Active platform.

## 1. High-Level Context Diagram
<img width="700" alt="High Level Context Diagram - Team 3" src="https://github.com/user-attachments/assets/eafbb273-540e-4f5a-adf8-fabe99cef5b4" />

## 2. User Personas
1. **Recreational Participants:** NYC residents, students, or visitors who want to discover parks, sports facilities, and recreational activities nearby. They need to search parks by name/address, filter via lookahead dropdowns (zip codes, amenities, boroughs), inspect court conditions, and browse or filter local meetups with live schedule tracking.
2. **Event Organizers:** Users who want to create and manage recreational events. They need tools to title their events, specify exact in-park meeting spots, configure participant limits, declare whether they are playing, and broadcast pinned updates to attendees.
3. **Administrators:** Platform staff responsible for maintaining data integrity and community safety. They correct NYC Park data with sync-overwrite protection, review user reports, moderate inappropriate content, and suspend abusive accounts via Django's administrative back-office.

## 3. Product Scope (Planned MVP)
The Minimum Viable Product focuses on delivering a reliable, end-to-end loop for discovering parks, organizing games, and coordinating with community members across two primary discovery views (**Park Explorer Map/List** and **Event Discovery Feed**):
* **Park & Facility Discovery:** Clustered interactive map and list view seeded with NYC Parks Open Data; native keyword search (park name, street address, cross-streets); borough filter; and lookahead multi-select dropdowns for zip codes and athletic amenities.
* **Accounts & Profiles:** Secure authentication with athletic tags (favorite sports, competitive/casual skill level, bio, and home borough) and guided first-time profile onboarding.
* **Event Creation & Management:** Create, update, and soft-cancel public meetups with custom event titles, searchable park selectors, precise in-park meeting spots, and location lock-in.
* **Event Discovery, Capped RSVPs & Scheduling:** Searchable event feed with keyword search, lookahead filters (sport/activity, zip code, borough, skill level), date/occurrence filters ("Today" preset and custom date ranges), concurrency-safe atomic capacity limits, and an integrated **"My Events"** filter toggle for tracking attended and hosted games.
* **In-App Discussions:** Flat, chronological discussion threads on event pages for logistical coordination, featuring open pre-join inquiries and pinned host announcements.
* **Park Reviews & Ratings:** 1–5 star ratings and facility condition reviews with duplicate submission prevention (one review per user per park) and live aggregate ratings.
* **Administration & Safety:** Django admin-powered moderation tools for updating park data, actioning community reports, removing events, suspending abusive accounts, and logging an automated audit trail.

---

## 4. Epics & User Stories

*The following Epics define the high-level architecture of the MVP. Every story utilizes an **Agile Story Identifier (`US-<Epic>.<Story>`)** mapped directly to its underlying GitHub tracking issue. Granular Acceptance Criteria, Implementation Tasks, and progress tracking are maintained on GitHub and synchronized with our **[ZenHub Agile Board](https://github.com/gcivil-nyu-org/team3-mon-fall26#workspaces)**.*

### [Epic 1: Register and Manage an Account — #1](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/1)
* **Summary:** Covers user identity, session lifecycle, and athletic profile preferences. It enables members to securely register, log in, configure an athletic profile (bio, home borough, favorite sports, and skill level), and inspect other members' profiles.
* **User Stories:**
  * **[US-1.1] [User Registration — #8](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/8):** As a recreational participant, I want to create an account using my username, email, and password so that I have a registered identity on the platform.
  * **[US-1.2] [Registration Validation Errors — #9](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/9):** As a recreational participant, I want to see clear validation errors during sign-up so that I understand why registration failed without creating a partial account.
  * **[US-1.3] [User Login — #10](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/10):** As a registered user, I want to log into my account using my credentials so that I can establish an authenticated session.
  * **[US-1.4] [Invalid Login Error Handling — #11](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/11):** As an unauthenticated user, I want invalid login attempts to display a generic error so that malicious actors cannot guess if an account exists.
  * **[US-1.5] [User Logout — #12](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/12):** As an authenticated user, I want to securely log out of my account so that my session ends on shared browsers.
  * **[US-1.6] [View Public User Profile — #13](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/13):** As a recreational participant, I want to view another member's public profile page so that I can see their bio, home borough, sports tags, and skill level before playing with them.
  * **[US-1.7] [Edit User Profile — #14](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/14):** As a registered user, I want to edit my bio, home borough, sports tags, and skill level so that my profile accurately reflects my athletic preferences.
  * **[US-1.8] [Profile Edit Access Control — #15](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/15):** As a registered user, I want view-level authorization controls so that only I can modify my profile settings and other users cannot alter my account.
  * **[US-1.9] [First-Time Profile Setup — #69](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/69):** As a newly registered user, I want to be guided to set up my profile immediately after account creation so that my sports preferences are configured before exploring games.

---

### [Epic 2: Discover Parks and Facilities — #2](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/2)
* **Summary:** Provides the spatial directory for the platform, seeded by NYC Parks Open Data. Allows users to browse an interactive clustered map and list view, search by park name or street address, and narrow results via borough selectors and lookahead multi-select dropdowns for zip codes and athletic amenities.
* **User Stories:**
  * **[US-2.1] [Interactive Park Map — #16](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/16):** As a recreational participant, I want to browse an interactive map populated with clustered pins of NYC parks (and optional indicators for parks hosting upcoming events) so that I can visually explore recreation spaces.
  * **[US-2.2] [Map/List View Toggle with Persistent Filters — #17](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/17):** As a recreational participant, I want to toggle between map and list views while preserving all active keyword, borough, zip code, and amenity filters so that I can compare parks in my preferred format.
  * **[US-2.3] [Filter Parks by Borough and Zip Code Lookahead — #18](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/18):** As a recreational participant, I want to filter parks by borough and a searchable zip code lookahead dropdown with selectable zip code pills so that the directory narrows to my target geographic areas.
  * **[US-2.4] [Filter Parks by Amenity Lookahead Dropdown — #19](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/19):** As a recreational participant, I want to search and select multiple facility types via an amenity lookahead dropdown using strict AND logic so that I only see parks equipped with every facility I need.
  * **[US-2.5] [Empty State Feedback — #20](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/20):** As a recreational participant, I want clear feedback when no parks match my filters or data is unavailable so that I understand why the directory is empty.
  * **[US-2.6] [Park Detail Page — #21](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/21):** As a recreational participant, I want to view a park's complete detail page displaying verified amenities, operating information, and a direct "Organize a Game Here" action.
  * **[US-2.7] [Search Parks by Name and Address Keyword — #70](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/70):** As a recreational participant, I want a general search bar to search parks natively by park name, street address, or cross-streets alongside my active dropdown filters so that I can locate specific parks immediately.

---

### [Epic 3: Create and Manage Recreational Events — #3](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/3)
* **Summary:** Enables authenticated event organizers to publish and manage public meetups tied to specific NYC parks. Encompasses the entire event lifecycle: event naming, searchable park selection, setting specific in-park meeting spots, configuring host participation, editing details, locking venues, and soft-canceling.
* **User Stories:**
  * **[US-3.1] [Create Event Form — #22](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/22):** As an event organizer, I want to submit an event form with an event title, park, activity, date, time, description, and skill level so that a public meetup is published with me designated as the owner.
  * **[US-3.2] [View Upcoming Events on Park Pages — #23](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/23):** As a recreational participant, I want to view scheduled upcoming games directly on a park's detail page so that I can discover activities happening at that specific location.
  * **[US-3.3] [Set Event Capacity — #24](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/24):** As an event organizer, I want to specify an optional maximum participant limit (including myself if playing) so that games have defined roster sizes.
  * **[US-3.4] [Update My Event Details — #25](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/25):** As an event organizer, I want to update my event's title, schedule, description, meeting spot, or playing status while keeping the park venue locked so that attendees see current logistics.
  * **[US-3.5] [Block Capacity Reduction Below Confirmed Players — #26](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/26):** As an event organizer, I want capacity updates below the active confirmed player count to be rejected so that registered participants are not dropped unintentionally.
  * **[US-3.6] [Event Management Access Control — #27](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/27):** As an event organizer, I want only myself or an administrator to edit, cancel, or manage my event so that unauthorized users cannot tamper with my meetup.
  * **[US-3.7] [Cancel My Event (Soft Cancel) — #28](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/28):** As an event organizer, I want to cancel my event with a confirmation prompt so that the meetup is soft-cancelled, the attendee roster is preserved, and new RSVPs are disabled.
  * **[US-3.8] [Specify In-Park Meeting Spot — #54](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/54):** As an event organizer, I want to specify an exact meeting location or court number inside a park during creation so that attendees know precisely where to assemble.
  * **[US-3.9] [Searchable Park Picker on Event Form — #58](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/58):** As an event organizer, I want to search and select a park via a type-ahead picker or have it pre-filled from a park detail page so that I do not have to scroll through 1,700+ parks.
  * **[US-3.10] [Host Participation Option — #59](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/59):** As an event organizer, I want to choose whether I am playing in my own event during creation and editing so that capacity calculations and roster displays accurately reflect active players.

---

### [Epic 4: Join and Manage Event Participation — #4](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/4)
* **Summary:** Handles the participant side of recreational games: discovering upcoming events via a searchable feed with lookahead dropdowns and date range filters, toggling "My Events" to track personal schedules, joining events with concurrency-safe capacity enforcement, cancelling RSVPs, and managing attendee rosters.
* **User Stories:**
  * **[US-4.1] [Browse Upcoming Events Feed — #29](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/29):** As a user, I want to browse upcoming public events in a central list view and inspect their title, activity, park, schedule, and open spots so that I can find games that match my availability.
  * **[US-4.2] [RSVP and Join Event — #30](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/30):** As an authenticated recreational participant, I want to RSVP to an upcoming event with open spots so that my attendance is reserved and I appear on the roster.
  * **[US-4.3] [Enforce Capacity Limit and Handle Concurrent Joins — #31](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/31):** As an event organizer, I want participant limits strictly enforced under concurrent join attempts so that games never exceed capacity.
  * **[US-4.4] [Cancel Personal RSVP — #32](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/32):** As an authenticated participant, I want to cancel my own RSVP to an upcoming event so that my spot opens up for another player.
  * **[US-4.5] [View Attendee Roster and Remove Participants — #33](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/33):** As an event organizer, I want to view the attendee roster with profile links and remove disruptive participants if necessary so that attendance and sportsmanship are managed.
  * **[US-4.6] [Search and Filter Upcoming Events Feed — #75](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/75):** As a recreational participant, I want to search the events feed by event name/keyword and filter via lookahead dropdowns (sport/activity, zip code), borough, skill level, and occurrence ("Today" or custom date range) so that I can quickly find relevant games.
  * **[US-4.7] ["My Events" Filter Toggle & Personal Schedule — #76](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/76):** As an authenticated user, I want to toggle "My Events" (Attending & Hosting) directly on the events discovery page (and via a navbar shortcut) so that I can view and filter my personal schedule in one place.

---

### [Epic 5: Coordinate Through Event Discussions — #5](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/5)
* **Summary:** Provides the communication layer for games. Features a flat, chronological in-app discussion feed on each event page for pre-join questions, logistics, pinned organizer announcements, and author/host moderation.
* **User Stories:**
  * **[US-5.1] [View Event Discussion Thread — #34](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/34):** As any visitor, I want to view the dedicated flat discussion feed on the event page so that I can read logistical questions, updates, and community chatter before joining.
  * **[US-5.2] [Post Message to Event Discussion — #35](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/35):** As an authenticated user, I want to post questions or comments into an event discussion even before RSVPing so that I can clarify details before deciding to attend.
  * **[US-5.3] [Post Pinned Organizer Announcements — #36](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/36):** As an event organizer, I want to post prioritized announcements pinned to the top of the thread so that critical updates (e.g., weather delays, court shifts) are immediately visible.
  * **[US-5.4] [Edit and Delete Own Discussion Message — #37](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/37):** As an authenticated author, I want to edit or delete messages I previously posted so that I can correct errors and remove outdated comments.
  * **[US-5.5] [Moderate Discussion Content — #38](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/38):** As an event organizer or administrator, I want to delete inappropriate messages posted within an event thread so that communication remains respectful and safe.

---

### [Epic 6: Rate and Review Parks — #6](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6)
* **Summary:** Introduces crowdsourced community ratings and condition reviews for public parks. Users can submit reviews (limited to one per park with edit-in-place updates) and view live aggregate star ratings across detail pages and directory cards.
* **User Stories:**
  * **[US-6.1] [Read Park Reviews and Ratings — #39](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/39):** As a recreational participant, I want to read park-specific reviews and star ratings on a park's detail page so that I can assess facility conditions before visiting.
  * **[US-6.2] [Submit Park Review (One per User) — #40](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/40):** As an authenticated participant, I want to submit a 1–5 star rating and text review for a park with duplicate prevention so that community feedback is accurate and cannot be spammed.
  * **[US-6.3] [Edit and Delete Own Park Review — #41](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/41):** As an authenticated participant, I want to edit or delete my existing review so that I can update my feedback as park conditions change.
  * **[US-6.4] [Dynamic Park Rating Summary — #42](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/42):** As a recreational participant, I want each park's average rating and review count displayed on its detail page and list cards so that I can evaluate park quality at a glance.
  * **[US-6.5] [Administrator Moderates Park Reviews — #43](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/43):** As an administrator, I want to remove inappropriate park reviews inline or via Django admin so that park feedback remains constructive and compliant.

---

### [Epic 7: Administer Parks and Moderate the Community — #7](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/7)
* **Summary:** Equips platform administrators with governance and moderation tools built directly into Django's administrative back-office (`/admin/`). Enables park data maintenance with sync-overwrite protection, report triage, event removal, account suspension, site announcements, and action auditing.
* **User Stories:**
  * **[US-7.1] [Admin-Only Access Controls — #44](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/44):** As an administrator, I want administrative tools restricted to users with staff privileges so that general users cannot access protected management controls.
  * **[US-7.2] [Maintain Park Facility Information — #45](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/45):** As an administrator, I want to add missing facilities and edit park details in Django admin with automated sync protection so that manual corrections are not overwritten by automated data syncs.
  * **[US-7.3] [Report Content or Accounts — #46](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/46):** As an authenticated user, I want to report problematic events, messages, reviews, or profiles so that administrators can investigate violations.
  * **[US-7.4] [Administrator Report Queue — #47](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/47):** As an administrator, I want a triage queue in Django admin to inspect reports and log resolutions so that harmful content is handled systematically.
  * **[US-7.5] [Administrator Corrects or Removes Events — #48](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/48):** As an administrator, I want to correct or remove invalid events so that harmful meetup information is replaced with a moderation tombstone.
  * **[US-7.6] [Administrator Manages Account Access — #49](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/49):** As an administrator, I want to suspend abusive accounts without hard-deleting records so that account access is revoked while preserving database relational integrity.
  * **[US-7.7] [Publish Site Banner Announcements — #50](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/50):** As an administrator, I want to publish a site-wide banner announcement so that all visitors see critical platform updates.
  * **[US-7.8] [View Administrator Metrics — #51](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/51):** As an administrator, I want a metrics dashboard in Django admin so that I can monitor platform activity, user growth, and moderation workload.
  * **[US-7.9] [Administrative Audit Trail — #52](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/52):** As an administrator, I want an immutable audit log tracking all administrative changes and inline moderation actions so that administrative decisions are traceable.

---

## 5. Future Roadmap (Out of Scope for MVP)
To ensure timely delivery of the core platform, the following features have been slated for future development (Post-MVP / Stretch):
* **Live Status:** Expiring court check-ins and crowdsourced "busy meters."
* **Event Waitlists:** Ordered waitlists with automatic promotion when confirmed spots open up.
* **Impromptu Broadcasts:** Live borough-wide alerts for pick-up games needing immediate players.
* **User Accountability:** Attendee reliability scores and sportsmanship badges.
* **Live Condition Reporting:** Crowdsourced real-time facility condition alerts (e.g., "broken court lights", "flooded turf").
* **Matchmaking & Recommendations:** Recommendation engine suggesting games based on user athletic tags and borough.
* **External Integrations:** Live weather forecasts on event pages and calendar export sync (Google / Apple Calendar).

---

## 6. Project Resources
* [Project Definition Document]()
* [Figma Designs](https://www.figma.com/design/1rCSW2Rnvh0Ekj73DpcbAA/NYC-Active?node-id=0-1)
* [Canva Presentation](https://canva.link/6xh3vlnsb41yfqd)
* [Daily Scrum Notes]()