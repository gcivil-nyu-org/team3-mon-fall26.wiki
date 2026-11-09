# Context Analysis & Product Backlog

This document outlines the product scope, target personas, and Agile requirements for the NYC Active platform.

## 1. High-Level Context Diagram
<img width="700" alt="High Level Context Diagram - Team 3" src="https://github.com/user-attachments/assets/eafbb273-540e-4f5a-adf8-fabe99cef5b4" />

## 2. User Personas
1. **Recreational Participants:** NYC residents, students, or visitors who want to find games and places to play nearby. They explore one map of parks labeled with live and upcoming events, search parks and events by keyword, filter by borough, zip code, sport, facilities, date, skill level, and game phase, check park conditions and ratings, and track the games they're attending.
2. **Event Organizers:** Users who create and manage recreational events. They need to find a suitable park quickly (or start from one), title their events, specify exact in-park meeting spots, configure participant limits, declare whether they are playing, and post pinned updates to attendees.
3. **Administrators:** Platform staff responsible for data integrity and community safety. They correct NYC Parks data with sync-overwrite protection, review user reports, moderate inappropriate content, and suspend abusive accounts via Django's administrative back-office.

## 3. Product Scope (Planned MVP)
The Minimum Viable Product delivers a reliable, end-to-end loop for discovering parks, organizing games, and coordinating with community members through one **Events** hub with a main toggle between **Explore Events** and **Create Event**:
* **Explore Events (Parks & Events Discovery):** One map of NYC parks (seeded with NYC Parks Open Data) where each pin shows how many events in the selected phases match the user's search, with muted pins for parks where they could host; a map/list sub-toggle with Events and Parks list tabs; one persistent, shareable filter bar (keyword search across park names, addresses, and event text; borough; zip code and sport lookaheads; facilities; date; skill level; phase); and a park panel with facilities, ratings, live / upcoming / ended counts, matching events, and "Organize an event here".
* **Accounts & Profiles:** Secure authentication with email sign-in and unique public usernames, athletic profiles (bio, home borough, favorite sports, skill level, photo), public profile pages, and guided first-time profile setup.
* **Event Creation & Management:** Create, update, and soft-cancel public meetups with titles, start and end times, a searchable or pre-filled park picker, precise in-park meeting spots, host participation, standard sports, and a locked venue.
* **Event Participation & Scheduling:** Upcoming, live and recently ended game phases; date ("Today" or custom range), skill-level and phase filters; concurrency-safe atomic capacity limits; and a **"My Events"** scope (map and list) for attended and hosted games, including history.
* **In-App Discussions:** One flat, chronological discussion thread per event for logistics, open to pre-join questions until the game ends, with pinned host announcements.
* **Park Reviews & Ratings:** 1–5 star ratings and condition reviews (one per user per park) with live aggregate ratings on park pages, cards, and panels.
* **Administration & Safety:** Django admin-powered tools for park data corrections, report triage, event removal, account suspension, banners, metrics, and an audit trail.

---

## 4. Epics & User Stories

*The following Epics define the high-level architecture of the MVP. Every story utilizes an **Agile Story Identifier (`US-<Epic>.<Story>`)** mapped directly to its underlying GitHub tracking issue. Granular Acceptance Criteria, Implementation Tasks, and progress tracking are maintained on GitHub and synchronized with our **[ZenHub Agile Board](https://github.com/gcivil-nyu-org/team3-mon-fall26#workspaces)**.*

### [Epic 1: Register and Manage an Account — #1](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/1)
* **Summary:** Covers user identity, session lifecycle, and athletic profiles. Members register with a unique public username, sign in with their email, are guided through first-time profile setup, configure an athletic profile (bio, home borough, favorite sports, skill level, photo), and view other members' public profiles.
* **User Stories:**
  * **[US-1.1] [User Registration — #8](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/8):** As a recreational participant, I want to create an account using my username, email, and password so that I have a registered identity on the platform.
  * **[US-1.2] [Registration Validation Errors — #9](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/9):** As a recreational participant, I want to see clear validation errors during sign-up so that I understand why registration failed without creating a partial account.
  * **[US-1.3] [User Login — #10](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/10):** As a registered user, I want to log into my account using my credentials so that I can establish an authenticated session.
  * **[US-1.4] [Invalid Login Error Handling — #11](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/11):** As an unauthenticated user, I want invalid login attempts to display a generic error so that malicious actors cannot guess if an account exists.
  * **[US-1.5] [User Logout — #12](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/12):** As an authenticated user, I want to securely log out of my account so that my session ends on shared browsers.
  * **[US-1.6] [View Public User Profile — #13](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/13):** As a recreational participant, I want to view another member's public profile page so that I can see their bio, home borough, sports tags, and skill level before playing with them.
  * **[US-1.7] [Edit User Profile — #14](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/14):** As a registered user, I want to edit my bio, home borough, sports tags, skill level, and photo so that my profile accurately reflects my athletic preferences.
  * **[US-1.8] [Profile Edit Access Control — #15](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/15):** As a registered user, I want view-level authorization controls so that only I can modify my profile settings and other users cannot alter my account.
  * **[US-1.9] [First-Time Profile Setup — #69](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/69):** As a newly registered user, I want to be guided to set up my profile immediately after account creation so that my sports preferences are configured before exploring games.
  * **[US-1.10] [Unified Profile with View/Edit Toggle — #91](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/91):** As a registered user, I want one Profile page with a View / Edit toggle so that seeing and changing my profile are always one click apart.


---

### [Epic 2: Explore Parks and Events — #2](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/2)
* **Summary:** Provides the Events hub and its Explore Events surface, seeded by NYC Parks Open Data. A main toggle switches between Explore Events and Create Event. Explore Events shows parks as clustered map pins labeled with their matching events in the selected phases (muted pins mark parks where users could host), a map/list sub-toggle with Events and Parks tabs, one persistent filter bar (keyword, borough, zip code, sport, facilities), a park panel for quick decisions, and full park detail pages.
* **User Stories:**
  * **[US-2.1] [Explore Events Map — #16](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/16):** As a recreational participant, I want a map of NYC parks where each pin shows how many upcoming events match my search so that I can see where to join an event and where I could host one.
  * **[US-2.2] [Map/List Sub-Toggle, List Tabs, and Persistent Filters — #17](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/17):** As a recreational participant, I want to switch between map and list views, and between Events and Parks tabs, without losing my search or filters so that I can compare results in my preferred format.
  * **[US-2.3] [Filter by Borough and Zip Code — #18](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/18):** As a recreational participant, I want to filter parks and events by borough and by zip codes from a lookahead dropdown so that I only see the areas where I want to play.
  * **[US-2.4] [Filter by Sport and Facilities — #19](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/19):** As a recreational participant, I want to filter by sport and by the exact facilities a park must have so that I see events for my sports and parks equipped to host them.
  * **[US-2.5] [Empty and Error States — #20](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/20):** As a recreational participant, I want clear feedback when nothing matches my filters or data can't load so that I understand why results are empty and what to do next.
  * **[US-2.6] [Park Detail Page — #21](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/21):** As a recreational participant, I want a full park page with facilities, upcoming events, reviews, and an "Organize an event here" action so that I can judge a park and host there.
  * **[US-2.7] [Search Parks and Events by Keyword — #70](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/70):** As a recreational participant, I want one search bar that finds parks by name or address and events by title, description, or meeting spot so that I can jump straight to what I'm looking for.
  * **[US-2.8] [Events Hub: Explore Events / Create Event — #78](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/78):** As a recreational participant, I want one "Events" section with a main toggle between Explore Events and Create Event so that finding and hosting events are always one click apart.
  * **[US-2.9] [Park Panel on Explore Events — #79](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/79):** As a recreational participant, I want a quick panel for any park on the map or list showing its facilities, rating, and matching events so that I can join or organize an event without leaving Explore Events.

---

### [Epic 3: Create and Manage Recreational Events — #3](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/3)
* **Summary:** Enables authenticated organizers to publish and manage public meetups tied to specific NYC parks from the Create Event tab of the Events hub. Encompasses the event lifecycle: naming, start and end times, searchable or pre-filled park selection, in-park meeting spots, standard sports, host participation, editing with a locked venue, and soft-cancelling.
* **User Stories:**
  * **[US-3.1] [Create Event Form — #22](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/22):** As an event organizer, I want the Create Event tab of Events to give me a form for the title, park, meeting spot, activity, date, time, description, and skill level so that a public meetup is published with me designated as the owner.
  * **[US-3.2] [Upcoming Events on the Park Page and Park Panel — #23](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/23):** As a recreational participant, I want to see a park's upcoming events on its page and in its map panel so that I can join activity at a place I like or see what's planned before hosting.
  * **[US-3.3] [Set Event Capacity — #24](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/24):** As an event organizer, I want to specify an optional maximum participant limit (including myself if playing) so that games have defined roster sizes.
  * **[US-3.4] [Update My Event — #25](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/25):** As an event organizer, I want to update my event's title, activity, schedule, description, meeting spot, capacity, or playing status while keeping the park venue locked so that attendees see current logistics.
  * **[US-3.5] [Block Capacity Below Confirmed Players — #26](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/26):** As an event organizer, I want capacity updates below the confirmed player count to be rejected so that registered participants are not dropped unintentionally.
  * **[US-3.6] [Event Management Access Control — #27](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/27):** As an event organizer, I want only myself or an administrator to edit, cancel, or manage my event so that unauthorized users cannot tamper with my meetup.
  * **[US-3.7] [Cancel My Event (Soft Cancel) — #28](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/28):** As an event organizer, I want to cancel my event with a confirmation prompt so that the meetup is soft-cancelled, the attendee roster is preserved, and new RSVPs are disabled.
  * **[US-3.8] [In-Park Meeting Spot — #80](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/80):** As an event organizer, I want to specify an exact meeting location or court number inside a park so that attendees know precisely where to assemble.
  * **[US-3.9] [Searchable Park Picker on Event Form — #81](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/81):** As an event organizer, I want the park pre-filled when I start from a park panel or page, or a type-ahead picker otherwise, so that I do not have to scroll through 2,000 parks.
  * **[US-3.10] [Host Participation Option — #82](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/82):** As an event organizer, I want to choose whether I am playing in my own event during creation and editing so that capacity calculations and roster displays accurately reflect active players.
  * **[US-3.11] [Event End Time — #116](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/116):** As an event organizer, I want to set when my game ends so that players know how long it runs and the site can tell whether it's upcoming, live or ended.

---

### [Epic 4: Join and Manage Event Participation — #4](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/4)
* **Summary:** Handles the participant side of recreational games inside Explore Events: browsing upcoming, live and recently ended events in the Events tab, date, skill-level and phase filters over standardized sports, a "My Events" scope on the map and list for personal schedules and history, joining events with concurrency-safe capacity enforcement, cancelling RSVPs, and managing attendee rosters.
* **User Stories:**
  * **[US-4.1] [Browse Upcoming Events — #29](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/29):** As a user, I want to browse upcoming public events in the Events tab and inspect their title, activity, park, schedule, meeting spot, and open spots so that I can find games that match my availability.
  * **[US-4.2] [RSVP to an Event — #30](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/30):** As an authenticated recreational participant, I want to RSVP to an upcoming event with open spots so that my attendance is reserved and I appear on the roster.
  * **[US-4.3] [Enforce Capacity, Including Simultaneous Joins — #31](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/31):** As an event organizer, I want participant limits strictly enforced under concurrent join attempts so that games never exceed capacity.
  * **[US-4.4] [Cancel My RSVP — #32](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/32):** As an authenticated participant, I want to cancel my own RSVP to an upcoming event so that my spot opens up for another player.
  * **[US-4.5] [View Roster and Remove Participants — #33](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/33):** As an event organizer, I want to view the attendee roster with profile links and remove disruptive participants if necessary so that attendance and sportsmanship are managed.
  * **[US-4.6] [Event Filters: Date, Skill Level, and Standardized Activities — #75](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/75):** As a recreational participant, I want to narrow Explore Events by date ("Today" or a custom range) and skill level, with every event using a standard sport, so that I see events that fit my schedule and ability.
  * **[US-4.7] ["My Events" Scope — #76](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/76):** As an authenticated user, I want a "My Events" scope (Attending and Hosting) on Explore Events' map and list, with a shortcut in the account menu, so that I can see my personal schedule and where it is.
  * **[US-4.8] [Live and Ended Events — #117](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/117):** As a recreational participant, I want to see which games are upcoming, live or recently ended so that I can tell what I can still join and what's been happening.
  * **[US-4.9] [Phase Filter — #118](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/118):** As a recreational participant, I want to choose which phases to show so that I see only the games I care about.
  * **[US-4.10] [Phase Counts on Map Pins and Park Panels — #119](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/119):** As a recreational participant, I want map pins and park panels to show what's live, upcoming and recently ended so that I can see at a glance how active a park is and whether a game is on now.

---

### [Epic 5: Coordinate Through Event Discussions — #5](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/5)
* **Summary:** Provides the communication layer for games: one flat, chronological discussion thread on each event page, readable by everyone, open to pre-join questions from logged-in users until the game ends, with pinned organizer announcements and author, host, and administrator moderation.
* **User Stories:**
  * **[US-5.1] [Read the Event Discussion — #34](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/34):** As any visitor, I want to view the dedicated flat discussion feed on the event page so that I can read logistical questions, updates, and community chatter before joining.
  * **[US-5.2] [Post to the Event Discussion — #35](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/35):** As an authenticated user, I want to post questions or comments into an event discussion even before RSVPing so that I can clarify details before deciding to attend.
  * **[US-5.3] [Organizer Announcements — #36](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/36):** As an event organizer, I want to post prioritized announcements pinned to the top of the thread so that critical updates (e.g., weather delays, court shifts) are immediately visible.
  * **[US-5.4] [Edit or Delete My Messages — #37](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/37):** As an authenticated author, I want to edit or delete messages I previously posted so that I can correct errors and remove outdated comments.
  * **[US-5.5] [Moderate Discussion Messages — #38](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/38):** As an event organizer or administrator, I want to delete inappropriate messages posted within an event thread so that communication remains respectful and safe.

---

### [Epic 6: Rate and Review Parks — #6](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6)
* **Summary:** Introduces community ratings and condition reviews for public parks. Users can submit one review per park (editable or deletable) and see live aggregate star ratings on park pages, Parks-tab cards, and park panels.
* **User Stories:**
  * **[US-6.1] [Read Park Reviews and Ratings — #39](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/39):** As a recreational participant, I want to read park-specific reviews and star ratings on a park's page so that I can assess facility conditions before visiting.
  * **[US-6.2] [Submit a Park Review (One per User) — #40](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/40):** As an authenticated participant, I want to submit a 1–5 star rating and text review for a park with duplicate prevention so that community feedback is accurate and cannot be spammed.
  * **[US-6.3] [Edit or Delete My Review — #41](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/41):** As an authenticated participant, I want to edit or delete my existing review so that I can update my feedback as park conditions change.
  * **[US-6.4] [Park Rating Summary — #42](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/42):** As a recreational participant, I want each park's average rating and review count displayed on its page, card, and panel so that I can evaluate park quality at a glance.
  * **[US-6.5] [Administrator Removes Park Reviews — #43](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/43):** As an administrator, I want to remove inappropriate park reviews inline or via Django admin so that park feedback remains constructive and compliant.

---

### [Epic 7: Administer Parks and Moderate the Community — #7](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/7)
* **Summary:** Equips platform administrators with governance and moderation tools built into Django's administrative back-office (`/admin/`). Enables park data maintenance with sync-overwrite protection, report triage, event removal, account suspension, site announcements, metrics, and action auditing.
* **User Stories:**
  * **[US-7.1] [Administrator Role and Access — #44](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/44):** As an administrator, I want administrative tools restricted to users with staff privileges so that general users cannot access protected management controls.
  * **[US-7.2] [Administrator Maintains Park and Facility Data — #45](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/45):** As an administrator, I want to add missing facilities and edit park details in Django admin with automated sync protection so that manual corrections are not overwritten by automated data syncs.
  * **[US-7.3] [Report Content or Accounts — #46](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/46):** As an authenticated user, I want to report problematic events, messages, reviews, or profiles so that administrators can investigate violations.
  * **[US-7.4] [Administrator Report Queue — #47](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/47):** As an administrator, I want a triage queue in Django admin to inspect reports and log resolutions so that harmful content is handled systematically.
  * **[US-7.5] [Administrator Corrects or Removes Events — #48](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/48):** As an administrator, I want to correct or remove invalid events so that harmful meetup information is replaced with a moderation tombstone.
  * **[US-7.6] [Administrator Manages Account Access — #49](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/49):** As an administrator, I want to suspend abusive accounts without hard-deleting records so that account access is revoked while preserving database relational integrity.
  * **[US-7.7] [Site Banner Announcements — #50](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/50):** As an administrator, I want to publish a site-wide banner announcement so that all visitors see critical platform updates.
  * **[US-7.8] [Administrator Metrics — #51](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/51):** As an administrator, I want a metrics dashboard in Django admin so that I can monitor platform activity, user growth, and moderation workload.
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