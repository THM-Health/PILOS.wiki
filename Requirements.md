Results of a brainstorming session in May 2020

# MUST
- [x] Create, edit, delete, deactivate, activate BBB server
- [x] User login with LDAP
- [x] User login with email after invitation via email
- [x] Create, edit, delete room
- [x] Room settings name, welcome message, max. participants, duration, access code, security level (public, internal, closed), permissions (like Greenlight), restrictions for BBB (camera, microphone, etc.)
- [x] Open room via button -> start meeting
- [x] Join room via button -> join meeting, if not yet open wait or open (depending on permission settings)
- [x] Callback BBB API, if room was closed
- [x] Brute force protection
- [x] Role Based Access Control
- [x] User management

# SHOULD
- [x] Personalized guest invitation links with optional defined name and expiration date for each room can be created, changed and deleted, ignores security level
- [x] List all rooms with search function
- [x] Join room permanently optional with access code, if permission allows it
- [x] Add permanent participants of a room (like share room in Greenlight) remove & change status (participant, moderator)
- [x] Statistical evaluation of meetings
- [x] Upload of lecture slides (PDF, PPT, etc.)
- [x] Authorization for download of lecture slides
- [x] Selection of lecture slides to be loaded into the BBB meeting before opening the room

# MAY
- [ ] Two-factor authentication
- [ ] Restart BBB server, change config and deployment
- [x] Upload profile photo
- [ ] Feedback after each meeting for instructor and technician
- [ ] Display of expected load for BBB servers (calculated by participants and rooms at the same time)
- [ ] Scheduling (time and weekday) for meetings
- [ ] Calendar as overview when events take place in the rooms