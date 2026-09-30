This document outlines the product scope, target personas, and Agile requirements for the NYC Active platform.

## 1. High-Level Context Diagram
*(Insert your drawn context diagram here showing the Personas, the NYC Open Data source, and the 7 Epics)*  
![High-Level Context Diagram](link-to-your-image.png)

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
*The following Epics define the high-level architecture of the MVP. To maintain a Single Source of Truth, all granular Success Criteria, Definitions of Done, and progress tracking are strictly maintained on Github issues which are also directly linked to the **[ZenHub Agile Board](link-to-your-zenhub)**.*

Each Epic includes developer-ready User Stories written using Behavior-Driven Development format. Once finalized below, these will be converted into live tickets in our ZenHub.

* **[Epic 1: Register and Manage an Account — #1](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/1)**
  * **Summary:** Covers the foundational user identity and profile system. It enables users to securely register, log in, and maintain a personal profile with athletic tags to give the community context when organizing or joining meetups.
  * **User Stories**
* **[Epic 2: Discover Parks and Facilities — #2](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/2)**
  * **Summary:** Provides the core spatial directory for the platform, seeded by NYC Parks Open Data. Allows users to browse an interactive map and list view to find parks and filter by specific athletic amenities.
  * **User Stories**
* **[Epic 3: Create and Manage Recreational Events — #3](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/3)**
  * **Summary:** Enables authenticated event organizers to generate public meetups tied to specific NYC park locations. Encompasses the entire lifecycle of an event including setting details, updating times, or canceling.
  * **User Stories**
* **[Epic 4: Join and Manage Event Participation — #4](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/4)**
  * **Summary:** Handles the attendee side of recreational events. Allows users to browse upcoming events, signal attendance via RSVPs, enforce strict capacity limits, and display attendee rosters.
  * **User Stories**
* **[Epic 5: Coordinate Through Event Discussions — #5](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/5)**
  * **Summary:** Introduces the social communication layer necessary for organizing sports. Provides a dedicated in-app discussion thread on each event page for logistical coordination.
  * **User Stories**
* **[Epic 6: Rate and Review Parks — #6](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/6)**
  * **Summary:** Builds the community feedback loop for public infrastructure. Allows users to submit and read text reviews and 1-5 star ratings regarding facility conditions (e.g., lighting, court surfaces).
  * **User Stories**
* **[Epic 7: Administer Parks and Moderate the Community — #7](https://github.com/gcivil-nyu-org/team3-mon-fall26/issues/7)**
  * **Summary:** Provides platform administrators with the tools necessary to maintain a safe and accurate environment, including manual data entry, content moderation, and user management.
  * **User Stories**

*(As per Sprint 2 deliverables, Epic X is actively being decomposed into developer-ready User Stories using Behavior-Driven Development format. Once finalized below, these will be converted into live tickets in our ZenHub).*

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