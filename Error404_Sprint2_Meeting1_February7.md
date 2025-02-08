# SPRINT 2 MEETING 1
* Type: Regular
* Date: Friday, Feb 7th, 2025
* Scheduled meeting time: 2:45 PM
* Format & Location: In-person, Hall 811 (Lab)

## Attendees
| Present| Absent |
| ------------------- | ---------- | 
| Adam Purcell (Product Owner)        | | 
| Amanda Yuen (Development)         | | 
| Annie Nguyen Ly (Development)     | | 
| Asley Kate Antonio (Scrum Master)  | | 
| Tonny Zhao (Development)         | | 
| Ysa Francesca Sison (Secretary) | | 

## Call to Order
The regular meeting on February 7th, 2025, was called to order at 2:45 pm.

## Approval of Previous Minutes
Previous minutes were approved.

## Agenda Items

### Subject 1: Final Demo Prep
* Organizing who will use their laptop to demo (Annie)
* Assigning speaker (Annie)

### Subject 2: Testing
* Presenting Sprint 1 deliverables to customer (TA)
* Finalize 1st Sprint
* Cleaning up branches (Adam, Tonny)
* Notes from TA:
* > Add ATs for Sprint 1
* > Set up github projects
* > Add column in detailed logs for issue nb

### Subject 3: Discuss User Stories
* Scrum master (Asley) writing user stories directly to burndown charts.
* Sprint 2 centered around member interactions. 
* Requires implementation of member list in chat page. (Frontend)
* 1st User Story: Implement functionality to send messages visible to all users in a channel.
> “As a user, I want to be able to send messages to all users
in a channel.”
* 2nd User Story: Enable Admins to moderate messages (delete inappropriate ones)
> “As an admin, I want to be able to delete inappropriate
messages within my channel.”
* 3rd User Story: Enable users to message each other.
> “As a user, I want to be able to directly message other users.”
* 4th User Story: Ensure conversations are private and only visible to participants.
> “As a user, I want to ensure that my direct messages to another user are private and not visible to other users.”

### Subject 4: Issues/Task Breakdown
* Annie started writing issues directly to GitHub.
* Broad Idea: Direct Messages are created with unique conversation IDs containing the message IDs of that conversation.
* Rough draft (Adam, Annie, Tonny) of message object logic on Discord

### Subject 5: Guidelines for Code Clarification
* Comment on the functionality of every function.
* Ex. // Creates message between two users, takes in user, message parameters createDM(x,y) {...}

### Subject 6: Specification verification with customer for sprint 2
* Users can see other users from the same team.
* User who creates the channel is the only one who can delete messages in that channel. 
* Admin cannot delete messages (their role is ‘member’).
* Creator (Admin) of the team can delete a channel and a team (server).

## Votes
None.

## Reports
None.

## Open Forum or General Discussion
None.

## Next Meeting
* Date: February 11th, 2025 
* Time: 8 pm
* Format: Online via Discord

## Adjournment
This meeting was adjourned at 4:35 pm.

## Signature
Francesca Sison (Frontend)
Finalized on February 7, 2025.

**Scrum master:** Asley Kate Antonio <br />
**Secretary:** Francesca Sison <br />
**Product Owner:** Adam Purcell


