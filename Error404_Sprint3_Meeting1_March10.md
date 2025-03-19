# SPRINT 3 MEETING 1
* Type: Regular
* Date: Monday, March 10, 2025
* Scheduled meeting time: 9:30 pm
* Format & Location: Online on Discord

## Attendees
| Present| Absent |
| ------------------- | ---------- | 
| Adam Purcell (Secretary)        | | 
| Amanda Yuen  (Development)       | | 
| Annie Nguyen Ly (Development)     | | 
| Asley Kate Antonio (Development)  | | 
| Tonny Zhao (Development)          | | 
| Ysa Francesca Sison (Scrum master) | | 

## Call to Order
The regular meeting on March 10, 2025, was called to order at 9:32 pm.

## Agenda Items

### 1. Sprint 3 tasks that are due for March 14 (request / invite to channel feature)
* The request to join feature was discussed. The interpretation is that channels should be locked to users who are not part of the channel.
* It was noted that an invite system should be set up.
* User stories were set up to reflect these notions.
* It was mentioned that any bugs should be reported in "Issues".


### 2. How should user presence indicators should be implemented?
* It was discussed whether all users and their status should show up on some dashboard, or whether it should be accessed via the team list.
* The team decided to ask the TA which way it should be done.
* Preliminary user stories were also set up for this feature.


### 3. Quoting and emoji feature
* Quoting was interpreted to be a "reply" to a previous message. 
* The team decided to ask the TA for more detail about this subject, as well.
* Emoji feature is yet to be discussed, and user stories are yet to be set up.


### 4. Branches in the repo
* It was mentioned that Adam and Annie made a large merge into 'main'.
* Other members were advised to branch out from this new 'main', rather than attempt to merge this new 'main' into their existing branch (due to large number of likely conflicts).


### 5. Deeper discussion of tasks due March 14
* It was noted that the "add user to private channel" feature is already almost implemented from Sprint 2.
* Channels for which a user is not included will appear "locked" to that user.
* Furthermore, a default "all-general" channel that includes all members of the team is also already implemented.
* It was mentioned that a "leave channel" feature needs to be implemented, however this was seen to be quite simple.
* The team decided to set up an "inbox" feature for the user to see their invites.
* For the "request to join" feature, the "creator" who must accept the request is the creator of the channel.
* The "request to join" will show up in the channel creator's inbox.
* The API endpoints for the "request to join", "invite to channel" and "leave channel" features were discussed, and details were placed in the Burndown chart.


### 6. Tasks due by the end of Sprint 3
* It was decided that detailed planning of the other Sprint 3 tasks will be discussed in a future meeting.


### 7. Keeping the database clean
* Team was asked to keep the number of test users to 2 per person.
* Channel creation was also limited to help debugging.
* A channel in discord was created to keep tabs on all test users created.


### 8. Division of frontend tasks due March 14
* Tonny will handle creating the inbox.
* Amanda will handle visibility of channels to users based on their permissions.


### 9. How will the emoji feature be implemented?
* An emoji popup tab will be set up, similar to Discord.
* The text will be parsed into emojis on render.


### 10. Style guide
* Annie requested that all code be written using the camelCase convention.


## Votes
None.

## Reports
None.

## Open Forum or General Discussion
None.

## Next Meeting
March 18th at 9:30 pm

## Adjournment
This meeting was adjourned at 10:33 pm.

## Signature
Adam Purcell (backend) <br />
Finalized on March 10, 2025.

**Scrum master:** Ysa Francesca Sison <br />
**Secretary:** Adam Purcell
