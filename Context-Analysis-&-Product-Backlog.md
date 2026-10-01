# Context Analysis & Product Backlog

This document outlines the product scope, target personas, and Agile requirements for the NYC Active platform.

## 1. High-Level Context Diagram
*(Insert your drawn context diagram here showing the Personas, the NYC Open Data source, and the 7 Epics)*  
![High-Level Context Diagram](https://canva.link/kj6xcd2db1yriul)

## 2. User Personas
1. **Recreational Participants:** NYC residents, students, or visitors who want to discover parks, sports facilities, and recreational activities nearby. They need a way to filter parks by amenity and RSVP to local meetups.
2. **Event Organizers:** Users who want to create and manage recreational events. They need tools to set capacity limits, verify park amenities, and broadcast updates to attendees.
3. **Administrators:** Platform administrators responsible for maintaining content quality. They manually correct missing NYC Park data, handle user reports, and remove inappropriate content or abusive accounts.

## 3. Product Scope (Planned MVP)
The Minimum Viable Product focuses on delivering a functional end-to-end loop for finding a park and organizing a meetup. 
* **Park & Facility Discovery:** Interactive map/list seeded with NYC Parks Open Data, filterable by borough and athletic amenity.
* **Accounts & Profiles:** Secure authentication with athletic tags (favorite sports, competitive/casual skill level).
* **Event Management:** Create, browse, update, and cancel public meetups.
* **Capped RSVPs:** Strict participant limits with visible attendee rosters.
* **In-App Discussions:** Dedicated threads on event pages for logistical coordination.
* **Park Reviews:** 1–5 star ratings and text reviews for facility conditions.
* **Administration:** Maintain park information, handle user reports, moderate content, and manage user statuses.

## 4. Epics & User Stories
*The following Epics define the high-level architecture of the MVP. To maintain a Single Source of Truth, all granular Success Criteria, Implementation Tasks, and progress tracking are strictly maintained on GitHub issues which are also directly linked to our **[ZenHub Agile Board](link-to-your-zenhub)**.*

* **[Epic 1: Register and Manage an Account — #1](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/1)**
  * **Summary:** Covers the foundational user identity and profile system. It enables users to securely register, log in, and maintain a personal profile with athletic tags to give the community context when organizing or joining meetups.
  * **User Stories:**
    * **[User Registration — #8](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/8):** As a recreational participant, I want to create an account using my username, email, and password so that I have a registered identity on the platform.
    * **[Registration Validation Errors — #9](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/9):** As a recreational participant, I want to see clear validation errors during sign-up so that I understand why registration failed without creating a partial account.
    * **[User Login — #10](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/10):** As a registered user, I want to log into my account using my credentials so that I can establish an authenticated session.
    * **[Invalid Login Error Handling — #11](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/11):** As an unauthenticated user, I want invalid login attempts to display a generic error so that malicious actors cannot guess if my account exists.
    * **[User Logout — #12](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/12):** As an authenticated user, I want to securely log out of my account so that my session ends on shared browsers.
    * **[View User Profile — #13](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/13):** As a recreational participant, I want to view a user's profile and athletic tags so that I can see their sports background and home borough.
    * **[Edit User Profile — #14](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/14):** As a registered user, I want to edit my bio, home borough, and athletic tags so that my profile accurately reflects my current preferences.
    * **[Profile Edit Authorization — #15](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/15):** As a registered user, I want to ensure only I can edit my profile so that other members cannot modify my personal information.

* **[Epic 2: Discover Parks and Facilities — #2](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/2)**
  * **Summary:** Provides the core spatial directory for the platform, seeded by NYC Parks Open Data. Allows users to browse an interactive map and list view to find parks and filter by specific athletic amenities.
  * **User Stories:**
    * **[Interactive Park Map — #16](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/16):** As a recreational participant, I want to view an interactive map seeded with NYC parks so that I can explore nearby recreational spaces visually.
    * **[Map/List View Toggle — #17](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/17):** As a recreational participant, I want to switch between a map and list view so that I can browse parks in my preferred format.
    * **[Filter by Location — #18](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/18):** As a recreational participant, I want to filter parks by borough or neighborhood so that I can narrow down spaces in my area.
    * **[Filter by Amenities — #19](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/19):** As a recreational participant, I want to filter parks by specific athletic amenities so that I can find parks suitable for my sport.
    * **[Empty State Feedback — #20](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/20):** As a recreational participant, I want clear feedback when no parks match my filters or data is unavailable so that I understand why the directory is empty.
    * **[Park Detail Page — #21](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/21):** As a recreational participant, I want to view a park's detail page so that I can see its verified amenities, address, and facility information.

* **[Epic 3: Create and Manage Recreational Events — #3](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/3)**
  * **Summary:** Enables authenticated event organizers to generate public meetups tied to specific NYC park locations. Encompasses the entire lifecycle of an event including setting details, updating times, or canceling.
  * **User Stories:**
    * **[Create Event Form — #22](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/22):** As an event organizer, I want to create a public meetup tied to a park so that other players can discover and join my activity.
    * **[View Upcoming Events — #23](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/23):** As a recreational participant, I want to view upcoming events on park pages and the central feed so that I can see what activities are happening.
    * **[Set Event Capacity — #24](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/24):** As an event organizer, I want to set an optional participant limit so that my meetup does not become overcrowded.
    * **[Edit Event Details — #25](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/25):** As an event organizer, I want to edit my event details and skill requirements so that attendees have up-to-date logistical information.
    * **[Capacity Reduction Validation — #26](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/26):** As an event organizer, I want the system to prevent reducing capacity below active RSVPs so that registered attendees are never automatically removed.
    * **[Event Modification Authorization — #27](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/27):** As an event organizer, I want only myself or an administrator to modify or cancel my event so that unauthorized users cannot alter my meetup.
    * **[Cancel Event — #28](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/28):** As an event organizer, I want to cancel my event and freeze new RSVPs so that participants know the meetup is called off.

* **[Epic 4: Join and Manage Event Participation — #4](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/4)**
  * **Summary:** Handles the attendee side of recreational events. Allows users to browse upcoming events, signal attendance via RSVPs, enforce strict capacity limits, and display attendee rosters.
  * **User Stories:** *(User stories will be populated soon)*

* **[Epic 5: Coordinate Through Event Discussions — #5](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/5)**
  * **Summary:** Introduces the social communication layer necessary for organizing sports. Provides a dedicated in-app discussion thread on each event page for logistical coordination.
  * **User Stories:** *(User stories will be populated soon)*

* **[Epic 6: Rate and Review Parks — #6](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6)**
  * **Summary:** Builds the community feedback loop for public infrastructure. Allows users to submit and read text reviews and 1-5 star ratings regarding facility conditions (e.g., lighting, court surfaces).
  * **User Stories:** *(User stories will be populated soon)*

* **[Epic 7: Administer Parks and Moderate the Community — #7](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/7)**
  * **Summary:** Provides platform administrators with the tools necessary to maintain a safe and accurate environment, including manual data entry, content moderation, and user management.
  * **User Stories:** *(User stories will be populated soon)*

---

## 5. Future Roadmap (Out of Scope for MVP)
To ensure timely delivery of the core platform, the following features have been slated for future development (MLP and Nice-to-Haves):
* **Live Status:** Expiring court check-ins and crowdsourced "busy meters."
* **Event Waitlists:** Ordered waitlists with automatic promotion when spots open.
* **Impromptu Broadcasts:** Live borough broadcasts for games looking for immediate players.
* **Accountability:** Attendee reliability scores and sportsmanship badges.
* **Live Condition Reporting:** Crowdsourced real-time updates on facility conditions (e.g., "field lights are broken").
* **Matchmaking:** Algorithms to suggest relevant events based on user tags and preferences.
* **External Integrations:** Live weather API integration and syncing events to Google/Apple calendars.

---

## 6. Project Resources
* [Project Definition Document](https://docs.google.com/document/d/1BfHBYla-dU-amxt7BIrivknS1vZK7fEeEvyuJq8Ab9w/edit?usp=sharing)
* [Figma Designs](https://www.figma.com/design/1rCSW2Rnvh0Ekj73DpcbAA/NYC-Active?node-id=0-1)
* [Canva Presentation](https://canva.link/6xh3vlnsb41yfqd)
* [Daily Scrum Notes](https://docs.google.com/spreadsheets/d/1EWnOF7RVhVBmi0xAE64vevdme6Sshxwj_G8zyDA-rKM/edit?usp=sharing)